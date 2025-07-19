SeaGOAT의 CI에서 Windows 환경을 지원하려면 다음과 같은 단계로 진행하면 됩니다.

---

## 1. test.yml 코드 수정

### (1) OS 매트릭스에 Windows 추가
```yaml
strategy:
  matrix:
    os: [ubuntu-latest, windows-latest]   # ← windows-latest 추가
    python-version: ['3.13']
```

### (2) ripgrep 설치 단계 확인
이미 Windows용 설치 명령(choco install ripgrep)이 들어가 있으므로, 별도 추가는 필요 없습니다.

### (3) Poetry/의존성 설치 단계
Poetry 설치는 cross-platform이므로 그대로 사용 가능합니다.  
의존성 설치 단계도 runner.os로 분기되어 있으니, macOS가 아니면 동일하게 동작합니다.

### (4) Codecov 업로드
커버리지 업로드는 Ubuntu에서만 동작하도록 되어 있으니, Windows에서는 실행되지 않습니다.  
(Windows에서도 업로드하려면 if 조건을 수정하면 됩니다.)

---

## 2. 로컬 테스트 (Windows 환경)

1. **Windows에서 ripgrep, Python, Poetry 설치**
   - ripgrep: [공식 릴리즈](https://github.com/BurntSushi/ripgrep/releases) 또는 choco 사용
   - Python: [python.org](https://www.python.org/downloads/windows/)
   - Poetry: `pip install poetry` 또는 [공식 가이드](https://python-poetry.org/docs/#installation)

2. **의존성 설치**
   ```sh
   poetry install --no-interaction --no-root
   ```

3. **테스트 실행**
   ```sh
   poetry run pytest . -vvs --timeout=300 --cov seagoat --cov-report=xml
   ```

4. **테스트 통과 여부 확인**
   - 경로, 인코딩, 외부 명령어 등에서 에러가 발생하는지 확인

---

## 3. GitHub에 반영

1. **수정한 test.yml 커밋**
   ```sh
   git add .github/workflows/test.yml
   git commit -m "Add Windows support to CI"
   git push origin <브랜치명>
   ```

2. **PR 생성 또는 main 브랜치에 직접 push**
   - PR을 만들면 GitHub Actions에서 자동으로 Windows 환경 테스트가 실행됩니다.

3. **GitHub Actions 결과 확인**
   - 모든 OS에서 테스트가 통과하는지 Actions 탭에서 확인

---

## 예시 코드(diff)

```yaml
strategy:
  matrix:
-     os: [ubuntu-latest]
+     os: [ubuntu-latest, windows-latest]
    python-version: ['3.13']
```

---

## 요약 체크리스트

- [ ] test.yml에 windows-latest 추가
- [ ] 로컬 Windows에서 ripgrep, Python, Poetry, 의존성 설치 및 테스트 실행
- [ ] 문제 발생 시 코드 수정 및 재테스트
- [ ] GitHub에 커밋/푸시 후 Actions에서 결과 확인

---

추가로, Windows에서 발생하는 에러나 의존성 문제 해결이 필요하면 언제든 질문해 주세요!