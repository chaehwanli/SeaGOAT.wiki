## 로컬 테스트 (Windows 환경)

1. **Windows에서 ripgrep, Python, Poetry 설치**
   - ripgrep: [공식 릴리즈](https://github.com/BurntSushi/ripgrep/releases) 또는 choco 사용
   ``` bash
   choco install ripgrep
   ```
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

## 요약 체크리스트

- [ ] 로컬 Windows에서 ripgrep, Python, Poetry, 의존성 설치 및 테스트 실행
- [ ] 문제 발생 시 코드 수정 및 재테스트
