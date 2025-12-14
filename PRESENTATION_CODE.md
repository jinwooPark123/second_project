# 발표용 핵심 코드 3개

## 코드 1: 인증 시스템 (AuthContext.tsx)

```typescript
// src/contexts/AuthContext.tsx
export const AuthProvider: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  const [token, setToken] = useState<string | null>(() => {
    if (typeof window !== 'undefined') {
      return localStorage.getItem('github_token');
    }
    return null;
  });
  const [user, setUser] = useState<GitHubUser | null>(null);
  const [octokit, setOctokit] = useState<Octokit | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const initAuth = async () => {
      if (typeof window === 'undefined') {
        setLoading(false);
        return;
      }
      
      const savedToken = localStorage.getItem('github_token');
      if (savedToken) {
        try {
          const client = createOctokit(savedToken);
          const { data } = await client.users.getAuthenticated();
          setUser({
            login: data.login,
            name: data.name,
            avatar_url: data.avatar_url,
            html_url: data.html_url,
          });
          setOctokit(client);
          setToken(savedToken);
        } catch (error) {
          console.error('인증 실패:', error);
          localStorage.removeItem('github_token');
          setToken(null);
        }
      }
      setLoading(false);
    };

    initAuth();
  }, []);

  const login = async (newToken: string) => {
    try {
      const client = createOctokit(newToken);
      const { data } = await client.users.getAuthenticated();
      
      setToken(newToken);
      setUser({
        login: data.login,
        name: data.name,
        avatar_url: data.avatar_url,
        html_url: data.html_url,
      });
      setOctokit(client);
      localStorage.setItem('github_token', newToken);
    } catch (error) {
      console.error('로그인 실패:', error);
      throw error;
    }
  };

  const logout = () => {
    setToken(null);
    setUser(null);
    setOctokit(null);
    localStorage.removeItem('github_token');
  };

  return (
    <AuthContext.Provider
      value={{
        isAuthenticated: !!token && !!user,
        token,
        user,
        octokit,
        login,
        logout,
        loading,
      }}
    >
      {children}
    </AuthContext.Provider>
  );
};
```

**핵심 포인트**:
- React Context API로 전역 인증 상태 관리
- localStorage에 토큰 저장하여 자동 로그인
- Octokit 클라이언트 생성 및 관리

---

## 코드 2: 파일 배치 업로드 (github.ts - uploadFilesBatch)

```typescript
// src/utils/github.ts
export const uploadFilesBatch = async (
  octokit: Octokit,
  repo: Repository,
  files: FileUpload[],
  message: string = 'Upload files via GitHub Portfolio Uploader'
): Promise<void> => {
  try {
    const [owner] = repo.full_name.split('/');
    const branch = repo.default_branch;

    // 현재 브랜치의 최신 커밋 가져오기
    const { data: refData } = await octokit.git.getRef({
      owner,
      repo: repo.name,
      ref: `heads/${branch}`,
    });

    const commitSha = refData.object.sha;

    // 커밋에서 트리 SHA 가져오기
    let treeSha: string | null = null;
    let baseTree: any = { tree: [] };

    if (commitSha) {
      const { data: commitData } = await octokit.git.getCommit({
        owner,
        repo: repo.name,
        commit_sha: commitSha,
      });
      treeSha = commitData.tree.sha;

      const { data } = await octokit.git.getTree({
        owner,
        repo: repo.name,
        tree_sha: treeSha,
        recursive: true as any,
      });
      baseTree = data;
    }

    // 기존 파일의 SHA 맵 생성
    const existingFiles = new Map<string, string>();
    if (baseTree.tree) {
      for (const item of baseTree.tree) {
        if (item.type === 'blob' && item.path && item.sha) {
          existingFiles.set(item.path, item.sha);
        }
      }
    }

    // 새 파일들을 Blob으로 생성
    const blobs = await Promise.all(
      files.map(async (file) => {
        const { data: blob } = await octokit.git.createBlob({
          owner,
          repo: repo.name,
          content: file.content,
          encoding: 'base64',
        });
        return { path: file.path, sha: blob.sha, mode: '100644' as const, type: 'blob' as const };
      })
    );

    // 트리 생성 (기존 파일 + 새 파일)
    const treeItems = [
      ...(baseTree.tree?.filter((item: any) => {
        if (item.type !== 'blob' || !item.path) return true;
        return !files.some((f) => f.path === item.path);
      }) || []),
      ...blobs,
    ];

    const { data: newTree } = await octokit.git.createTree({
      owner,
      repo: repo.name,
      tree: treeItems,
      ...(treeSha ? { base_tree: treeSha } : {}),
    });

    // 새 커밋 생성
    const { data: newCommit } = await octokit.git.createCommit({
      owner,
      repo: repo.name,
      message,
      tree: newTree.sha,
      parents: commitSha ? [commitSha] : [],
    });

    // 브랜치 업데이트
    await octokit.git.updateRef({
      owner,
      repo: repo.name,
      ref: `heads/${branch}`,
      sha: newCommit.sha,
    });
  } catch (error: any) {
    // 배치 업로드 실패 시 순차 업로드로 폴백
    if (
      error.message?.includes('not a fast forward') ||
      error.status === 422
    ) {
      console.warn('배치 업로드 실패, 순차 업로드로 전환');
      for (const file of files) {
        await uploadFile(octokit, repo, file, message);
      }
    } else {
      throw error;
    }
  }
};
```

**핵심 포인트**:
- GitHub Tree API로 여러 파일을 한 번에 업로드
- Blob 생성 → Tree 생성 → Commit 생성 → Ref 업데이트 순서
- 실패 시 순차 업로드로 자동 폴백

---

## 코드 3: 파일 업로드 UI 연결 (Dashboard.tsx - handleFileUpload)

```typescript
// src/components/Dashboard.tsx
const handleFileUpload = async (files: File[], commitMessage?: string) => {
  if (!octokit || !selectedRepo || files.length === 0) return;

  try {
    setUploading(true);
    setUploadStatus(null);
    setActiveTab('upload');

    // 폴더 구조 파싱
    const fileUploads: FileUpload[] = await parseFolderStructure(files as any);

    // 진행률 초기화
    const progress: UploadProgress[] = fileUploads.map((file) => ({
      fileName: file.path || file.name,
      progress: 0,
      status: 'pending',
    }));
    setUploadProgress(progress);

    // 진행률 업데이트 함수
    const updateProgress = (index: number, status: UploadProgress['status'], progressValue?: number, error?: string) => {
      setUploadProgress((prev) => {
        const newProgress = [...prev];
        newProgress[index] = {
          ...newProgress[index],
          status,
          progress: progressValue !== undefined ? progressValue : (status === 'uploading' ? 50 : status === 'success' ? 100 : 0),
          error,
        };
        return newProgress;
      });
    };

    // 순차적으로 파일 업로드
    const message = commitMessage || `Upload ${fileUploads.length} file(s) via GitHub Portfolio Uploader`;
    let successCount = 0;
    let errorCount = 0;

    for (let i = 0; i < fileUploads.length; i++) {
      const fileUpload = fileUploads[i];
      try {
        updateProgress(i, 'uploading', 0);
        
        await uploadFile(
          octokit,
          selectedRepo,
          fileUpload,
          i === 0 ? message : undefined
        );

        updateProgress(i, 'success', 100);
        successCount++;
      } catch (error: any) {
        updateProgress(i, 'error', 0, error.message || '업로드 실패');
        errorCount++;
      }
    }

    // 히스토리 추가
    const historyItem: UploadHistory = {
      id: Date.now().toString(),
      repoName: selectedRepo.name,
      repoFullName: selectedRepo.full_name,
      files: fileUploads.map((f) => f.name),
      commitMessage: message,
      timestamp: Date.now(),
      success: errorCount === 0,
    };
    addUploadHistory(historyItem);
    setHistory([historyItem, ...history]);

    if (errorCount === 0) {
      setUploadStatus({
        success: true,
        message: `${successCount}개의 파일이 성공적으로 업로드되었습니다!`,
      });
    } else {
      setUploadStatus({
        success: false,
        message: `${successCount}개 성공, ${errorCount}개 실패`,
      });
    }

    setTimeout(() => setUploadStatus(null), 3000);
  } catch (error: any) {
    setUploadStatus({
      success: false,
      message: `업로드 실패: ${error.message}`,
    });
  } finally {
    setUploading(false);
  }
};
```

**핵심 포인트**:
- 폴더 구조를 유지하며 파일 경로 파싱
- 실시간 진행률 업데이트로 사용자 피드백 제공
- 개별 파일 실패해도 나머지 파일 계속 업로드
- 업로드 히스토리 자동 저장

---

## 코드 흐름도

```
사용자 파일 선택
    ↓
handleFileUpload (Dashboard.tsx)
    ↓
parseFolderStructure (파일 경로 파싱)
    ↓
uploadFile (github.ts) 또는 uploadFilesBatch
    ↓
GitHub API 호출 (Octokit)
    ↓
진행률 업데이트 및 결과 표시
```

---

## 각 코드의 역할 요약

1. **AuthContext.tsx**: 인증 기반 구축
   - 토큰 관리 및 자동 로그인
   - Octokit 클라이언트 제공

2. **uploadFilesBatch (github.ts)**: 효율적인 업로드
   - 배치 처리로 성능 최적화
   - 에러 처리 및 폴백 메커니즘

3. **handleFileUpload (Dashboard.tsx)**: 사용자 경험
   - UI와 로직 연결
   - 실시간 피드백 제공

