포크(fork)한 저장소에서 GitHub Actions 워크플로우를 실행하려면 아래 단계를 따르면 됩니다.

---

## 1. 워크플로우 파일이 forked repo에 있는지 확인

- `.github/workflows/` 폴더에 워크플로우(yml) 파일이 있어야 합니다.
- 포크할 때 자동으로 복사됩니다.

---

## 2. Actions 탭 활성화

- 포크한 저장소의 **Actions** 탭에 들어가면 워크플로우가 보입니다.
- GitHub에서 "워크플로우를 활성화하시겠습니까?"라는 메시지가 뜨면 **Enable workflows** 버튼을 클릭하세요.

---

## 3. 워크플로우 실행 트리거

워크플로우가 자동으로 실행되는 조건은 원본과 동일합니다.  
예시:  
```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
```
- **main 브랜치에 push**하거나
- **main 브랜치로 pull request**를 만들면 실행됩니다.

포크 저장소에서 main 브랜치에 직접 push하거나,  
feature 브랜치에서 main 브랜치로 PR을 만들면 워크플로우가 실행됩니다.

---

## 4. 수동 실행 (workflow_dispatch)

워크플로우 파일에 아래와 같이 `workflow_dispatch`가 있으면,  
Actions 탭에서 직접 **Run workflow** 버튼을 눌러 수동 실행할 수 있습니다.

```yaml
on:
  workflow_dispatch:
```

---

## 5. Secrets 등 주의사항

- **Secrets**(예: CODECOV_TOKEN 등)는 포크 저장소에는 자동으로 복사되지 않습니다.
- 필요한 secret은 포크 저장소의 **Settings > Secrets and variables > Actions**에서 직접 추가해야 합니다.

---

## 6. 예시: 포크 저장소에서 워크플로우 실행 순서

1. 저장소를 fork 한다.
2. 포크 저장소의 Actions 탭에서 워크플로우 활성화(Enable workflows).
3. main 브랜치에 push, 또는 PR 생성, 또는 Actions 탭에서 수동 실행.
4. 실행 결과는 Actions 탭에서 확인.

---

<img width="1655" height="882" alt="image" src="https://github.com/user-attachments/assets/c5732214-75f8-4640-b1c4-03785fdff8d5" />
