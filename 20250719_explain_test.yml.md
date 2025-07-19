아래는 `.github/workflows/test.yml` 파일의 주요 내용과 동작 방식에 대한 설명입니다.

---

## 전체 목적
이 파일은 **GitHub Actions**를 이용해 SeaGOAT 프로젝트의 자동 테스트(CI)를 수행하는 워크플로우를 정의합니다.  
즉, 코드가 main 브랜치에 push되거나 pull request가 생성될 때, 자동으로 테스트가 실행됩니다.

---

## 주요 구성

### 1. 트리거(Trigger)
```yaml
on:
    push:
        branches: [main]
    pull_request:
        branches: [main]
```
- main 브랜치에 push되거나, main 브랜치 대상으로 pull request가 생성될 때 워크플로우가 실행됩니다.

---

### 2. jobs: build
#### 2-1. OS 및 Python 버전 매트릭스
```yaml
strategy:
    matrix:
        os: [ubuntu-latest]
        python-version: ['3.13']
```
- 현재는 **ubuntu-latest**에서만, Python 3.13 버전으로 테스트합니다.
- (Windows, macOS 등 다른 OS를 추가하려면 os 배열에 추가하면 됩니다.)

#### 2-2. steps (실행 단계)
1. **코드 체크아웃**
   - `actions/checkout`을 사용해 저장소 코드를 받아옵니다.

2. **Python 설치**
   - `actions/setup-python`으로 지정된 Python 버전을 설치합니다.

3. **ripgrep 설치**
   - OS별로 ripgrep 설치 방법이 다릅니다.
     - Ubuntu: `curl`로 deb 파일을 받아 설치
     - Windows: `choco install ripgrep`
     - macOS: `brew install ripgrep`

4. **Poetry 설치**
   - Python 패키지 관리 툴인 Poetry를 설치합니다.

5. **의존성 설치**
   - macOS와 그 외 OS(리눅스, 윈도우)에서 명령어가 다르게 실행됩니다.
   - `HNSWLIB_NO_NATIVE=1` 환경변수를 설정하고, Poetry로 의존성을 설치합니다.

6. **테스트 실행**
   - `poetry run pytest`로 전체 테스트를 실행합니다.
   - 커버리지 리포트도 생성합니다.

7. **커버리지 업로드**
   - Ubuntu에서만 Codecov에 커버리지 리포트를 업로드합니다.

---

## 요약
- **CI 자동화**: main 브랜치에 코드가 push되거나 PR이 생성될 때 자동으로 테스트가 실행됩니다.
- **OS/파이썬 버전 매트릭스**: 현재는 Ubuntu + Python 3.13만 사용 중이지만, 확장 가능.
- **외부 툴 설치**: ripgrep, Poetry 등 필수 툴을 OS별로 설치합니다.
- **테스트 및 커버리지**: pytest로 테스트하고, 커버리지 리포트를 Codecov에 업로드합니다.

---

### 추가 설명이 필요하거나, Windows/WSL 지원을 위한 수정 방법이 궁금하다면 말씀해 주세요!