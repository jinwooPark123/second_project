# GitHub Portfolio Uploader - 발표 스크립트

## 프로젝트 소개 (30초)

안녕하세요. 오늘 발표할 프로젝트는 **GitHub Portfolio Uploader**입니다.

이 프로젝트는 Git 명령어를 몰라도 GitHub에 파일을 쉽게 업로드할 수 있게 해주는 웹 애플리케이션입니다. 
초급 개발자와 학부생들이 GitHub의 진입 장벽을 느끼지 않고 자신의 프로젝트를 쉽게 공유할 수 있도록 돕는 것이 목표입니다.

---

## 핵심 코드 3개 설명

### 1️⃣ 인증 시스템 (AuthContext.tsx)

**위치**: `src/contexts/AuthContext.tsx`

**역할**: GitHub 인증을 관리하고, 사용자 정보와 API 클라이언트를 전역적으로 제공합니다.

**핵심 로직**:

```26:67:src/contexts/AuthContext.tsx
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
```

**설명**:
- **React Context API**를 사용하여 전역 인증 상태 관리
- **localStorage**에 토큰을 저장하여 페이지 새로고침 후에도 로그인 상태 유지
- **Octokit** 클라이언트를 생성하여 GitHub API와 통신
- 앱 시작 시 저장된 토큰으로 자동 로그인 시도

**왜 중요한가?**
- 모든 GitHub API 호출의 기반이 되는 인증 시스템
- 사용자 경험 향상: 매번 로그인할 필요 없음
- 안전한 토큰 관리

---

### 2️⃣ 파일 업로드 핵심 로직 (github.ts - uploadFilesBatch)

**위치**: `src/utils/github.ts`

**역할**: 여러 파일을 효율적으로 GitHub에 업로드하는 배치 처리 함수입니다.

**핵심 로직**:

```150:320:src/utils/github.ts
// 배치 업로드 (Tree API 사용 - 최적화)
export const uploadFilesBatch = async (
  octokit: Octokit,
  repo: Repository,
  files: FileUpload[],
  message: string = 'Upload files via GitHub Portfolio Uploader'
): Promise<void> => {
  // 배치 업로드가 복잡하므로, 실패 시 순차 업로드로 폴백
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
      try {
        const { data: commitData } = await octokit.git.getCommit({
          owner,
          repo: repo.name,
          commit_sha: commitSha,
        });

        treeSha = commitData.tree.sha;

        // 현재 트리 가져오기 (빈 레포지토리일 수 있음)
        try {
          const { data } = await octokit.git.getTree({
            owner,
            repo: repo.name,
            tree_sha: treeSha,
            recursive: true as any,
          });
          baseTree = data;
        } catch (treeError: any) {
          // 트리가 없거나 404인 경우 빈 트리로 처리
          if (treeError.status === 404) {
            console.warn('트리를 찾을 수 없습니다. 빈 레포지토리일 수 있습니다.');
            baseTree = { tree: [] };
            treeSha = null;
          } else {
            throw treeError;
          }
        }
      } catch (commitError: any) {
        // 커밋이 없는 경우 (빈 레포지토리)
        if (commitError.status === 404) {
          console.warn('커밋을 찾을 수 없습니다. 빈 레포지토리입니다.');
          treeSha = null;
          baseTree = { tree: [] };
        } else {
          throw commitError;
        }
      }
    } else {
      // ref가 없는 경우 (완전히 빈 레포지토리)
      treeSha = null;
      baseTree = { tree: [] };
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

  const treeData = treeItems.map((item: any) => {
    if ('path' in item && item.path && 'sha' in item && item.sha) {
      return {
        path: item.path,
        mode: 'mode' in item ? item.mode : ('100644' as const),
        type: ('type' in item ? item.type : 'blob') as 'blob' | 'tree',
        sha: item.sha,
      };
    }
    return item as any;
  }).filter((item: any) => item.path && item.sha);

  const { data: newTree } = await octokit.git.createTree({
    owner,
    repo: repo.name,
    tree: treeData,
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
    try {
      await octokit.git.updateRef({
        owner,
        repo: repo.name,
        ref: `heads/${branch}`,
        sha: newCommit.sha,
      });
    } catch (refError: any) {
      // ref 업데이트 실패 시 최신 ref를 다시 가져와서 재시도
      const { data: latestRefData } = await octokit.git.getRef({
        owner,
        repo: repo.name,
        ref: `heads/${branch}`,
      });

      if (latestRefData.object.sha !== commitSha) {
        // 최신 커밋이 변경되었으므로 순차 업로드로 폴백
        throw new Error('REF_CHANGED');
      } else {
        throw refError;
      }
    }
  } catch (error: any) {
    // 배치 업로드 실패 시 순차 업로드로 폴백
    if (
      error.message?.includes('not a fast forward') ||
      error.message === 'REF_CHANGED' ||
      error.status === 422 ||
      error.message?.includes('Update is not a fast forward')
    ) {
      console.warn('배치 업로드 실패, 순차 업로드로 전환:', error.message);
      // 순차 업로드로 폴백
      for (const file of files) {
        await uploadFile(octokit, repo, file, message);
      }
    } else {
      throw error;
    }
  }
};
```

**설명**:
- **GitHub Tree API**를 사용하여 여러 파일을 한 번에 업로드
- **Blob 생성 → Tree 생성 → Commit 생성 → Ref 업데이트** 순서로 진행
- **에러 처리**: 배치 업로드 실패 시 순차 업로드로 자동 폴백
- **빈 레포지토리 처리**: 레포지토리가 비어있어도 정상 작동

**왜 중요한가?**
- **성능 최적화**: 여러 파일을 한 번의 커밋으로 업로드하여 효율적
- **안정성**: 실패 시 자동으로 대체 방법 사용
- **사용자 경험**: 빠른 업로드 속도

---

### 3️⃣ 사용자 인터페이스와 업로드 로직 연결 (Dashboard.tsx - handleFileUpload)

**위치**: `src/components/Dashboard.tsx`

**역할**: 사용자가 파일을 선택하면, 파일을 처리하고 GitHub에 업로드하는 전체 플로우를 관리합니다.

**핵심 로직**:

```124:220:src/components/Dashboard.tsx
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
          // 업로드 시작
          updateProgress(i, 'uploading', 0);
          
          // 파일 업로드
          await uploadFile(
            octokit,
            selectedRepo,
            fileUpload,
            i === 0 ? message : undefined // 첫 번째 파일에만 커밋 메시지 포함
          );

          // 업로드 완료
          updateProgress(i, 'success', 100);
          successCount++;
        } catch (error: any) {
          // 업로드 실패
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

**설명**:
- **파일 처리**: `parseFolderStructure`로 폴더 구조를 유지하며 파일 경로 파싱
- **진행률 표시**: 각 파일의 업로드 상태를 실시간으로 업데이트하여 사용자에게 피드백 제공
- **에러 처리**: 개별 파일 업로드 실패 시에도 나머지 파일은 계속 업로드
- **히스토리 저장**: 업로드 내역을 로컬 스토리지에 저장하여 나중에 확인 가능

**왜 중요한가?**
- **사용자 경험**: 실시간 진행률 표시로 사용자가 업로드 상태를 명확히 알 수 있음
- **안정성**: 일부 파일 실패해도 나머지 파일은 정상 업로드
- **기록 관리**: 업로드 히스토리를 통해 작업 내역 추적 가능

---

## 기술 스택 요약

- **React 18 + TypeScript**: 타입 안정성과 현대적인 UI 개발
- **GitHub REST API (@octokit/rest)**: GitHub와의 통신
- **Tailwind CSS**: 빠른 스타일링과 반응형 디자인
- **Vite**: 빠른 개발 서버와 빌드

---

## 프로젝트의 핵심 가치

1. **접근성**: Git 명령어 없이도 GitHub 사용 가능
2. **효율성**: 여러 파일을 한 번에 업로드
3. **사용자 경험**: 직관적인 UI와 실시간 피드백
4. **안정성**: 에러 처리와 폴백 메커니즘

---

## 마무리 (10초)

이 프로젝트를 통해 초급 개발자들이 GitHub를 더 쉽게 활용할 수 있게 되었습니다. 
명령어를 몰라도 웹 브라우저만 있으면 어디서나 자신의 프로젝트를 GitHub에 업로드할 수 있습니다.

감사합니다!

---

## 발표 팁

- **시간 배분**: 전체 3-5분 발표 기준
  - 소개: 30초
  - 코드 1 (인증): 1분
  - 코드 2 (업로드 로직): 1분 30초
  - 코드 3 (UI 연결): 1분
  - 마무리: 10초

- **강조 포인트**:
  - 인증 시스템의 자동 로그인 유지 기능
  - 배치 업로드의 효율성과 폴백 메커니즘
  - 실시간 진행률 표시로 사용자 경험 향상

- **시연 시나리오** (선택사항):
  1. 로그인 화면 → 자동 로그인 확인
  2. 파일 선택 → 드래그 앤 드롭
  3. 업로드 진행률 표시
  4. 업로드 완료 메시지

