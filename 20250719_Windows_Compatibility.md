
## [SeaGOAT의 요구사항](https://github.com/kantord/SeaGOAT/issues/179)

- [ ] Enable CI checks for Windows
- [ ] Enable tests for WSL if it's possible and necessary with GitHub actions
- [ ] Make sure that all CI tests pass for Windows
- [ ] Manually test SeaGOAT on Windows
- [ ] Document installation steps on Windows
- [ ] Make sure that any required Windows-specific features are implemented
- [ ] Ensure it's easy to install on Windows using common tools
- [ ] Currently, the main problem is that I have not been able to try and run SeaGOAT manually on Windows.

---
## 사전 조사
SeaGOAT을 Windows에서 제대로 동작하게 하려면 아래와 같은 작업이 필요합니다:

1. **WSL(Windows Subsystem for Linux)에서 테스트 활성화 (가능하고 필요하다면)**
   - WSL 환경에서 SeaGOAT이 정상적으로 동작하는지 확인해야 합니다.
   - GitHub Actions에서 WSL 환경을 사용하는 워크플로우를 추가할 수 있습니다.
   - 예시: Windows runner에서 WSL을 설치하고, WSL 내에서 테스트를 실행하도록 스크립트를 작성합니다.
   - 필요성 판단:  
     - 만약 SeaGOAT이 리눅스 환경에서만 동작하는 부분이 있거나, WSL 사용자가 많다면 필요합니다.
     - [SeaGOAT이 pure Python이고 OS 의존성](20250719_analyze_os_dependency_for_seagoat)이 적다면 생략할 수도 있습니다.

2. **Windows용 CI 테스트 통과 확인**
   - [SeaGOAT\.github\workflows\test.yml 설명](20250719_explain_test.yml)
   - [test.yml에 windows 지원 추가 방법](20250719_describe_how_to_support_windows_in_test.yml)
   - GitHub Actions에서 Windows 환경(예: windows-latest runner)에서 테스트가 모두 통과하는지 확인해야 합니다.
   - 만약 실패하는 테스트가 있다면, Windows 특이점(경로 구분자, 권한, 인코딩 등)을 수정해야 합니다.
   - pyproject.toml, requirements.txt 등 의존성 파일이 Windows에서도 문제없이 동작하는지 확인합니다.

3. **Windows에서 SeaGOAT 수동 테스트**
   - 실제 Windows 환경(로컬 PC, 가상머신, 혹은 WSL이 아닌 순수 Windows)에서 SeaGOAT을 설치하고, 주요 기능(예: CLI, 서버 실행, 파일 읽기 등)을 직접 실행해 봅니다.
   - 예상치 못한 오류(예: 경로 문제, 권한 문제, 외부 툴(ripgrep 등) 설치 문제 등)가 발생하는지 확인합니다.
   - 문서화: Windows에서의 설치 및 사용법, 발생할 수 있는 문제와 해결법을 README 등에 추가합니다.

---

### 요약 체크리스트

- [ ] GitHub Actions에 WSL 테스트 워크플로우 추가 (필요시)
- [ ] [GitHub Actions에 Windows 테스트 워크플로우 추가](20250719_modity_test_yml)
- [ ] [Windows 환경에서 직접 설치 및 주요 기능 수동 테스트](20250719_do_testing_on_local_pc)
- [ ] [GitHub Actions에 Windows 테스트 워크플로우 동작 확인](20250802_do_testing_on_github_pc)
- [ ] Windows 관련 설치/사용법 문서화
