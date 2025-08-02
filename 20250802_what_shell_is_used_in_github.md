# what windows shell is used in github action (ask to github copilot)

[Copilot](https://docs.github.com/en/copilot/responsible-use-of-github-copilot-features/responsible-use-of-github-copilot-chat-in-githubcom) uses AI. Check for mistakes.
By default, GitHub Actions uses PowerShell on Windows runners. If you want to explicitly use CMD, you can specify it with the shell key in your workflow step.

Example for CMD:

``` bash
- run: echo "This step runs in CMD on Windows explicitly"
  shell: cmd
```
For more details, see: https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#using-a-specific-shell

<img width="1374" height="645" alt="image" src="https://github.com/user-attachments/assets/c141b1d8-924f-4619-b543-1e3b9bfb3317" />

# 문제 설명

이 오류는 PowerShell(윈도우 기본 셸)에서 `export` 명령어를 사용했기 때문에 발생합니다.  
`export`는 리눅스/유닉스 계열의 셸(bash 등)에서 환경변수를 설정할 때 사용하지만,  
PowerShell에서는 환경변수 설정 방법이 다릅니다.

---

## 해결 방법

### PowerShell에서 환경변수 설정

아래처럼 `export` 대신 사용하세요:

```powershell
$env:HNSWLIB_NO_NATIVE = "1"
```

---

### 예시: Poetry 의존성 설치 전 환경변수 설정

```powershell
$env:HNSWLIB_NO_NATIVE = "1"
poetry install --no-interaction --no-root
```

---

## GitHub Actions 워크플로우에서

- `shell: bash`인 경우:  
  ```bash
  export HNSWLIB_NO_NATIVE=1
  poetry install --no-interaction --no-root
  ```
- `shell: powershell`인 경우:  
  ```powershell
  $env:HNSWLIB_NO_NATIVE = "1"
  poetry install --no-interaction --no-root
  ```

---

## 요약

- PowerShell에서는 `export` 대신 `$env:변수명 = "값"`을 사용하세요.
- bash에서는 기존대로 `export 변수명=값`을 사용하세요.

