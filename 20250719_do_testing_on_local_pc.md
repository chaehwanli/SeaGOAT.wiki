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

---
```
choco install ripgrep
Chocolatey v0.10.15
Chocolatey detected you are not running from an elevated command shell
 (cmd/powershell).

 You may experience errors - many functions/packages
 require admin rights. Only advanced users should run choco w/out an
 elevated shell. When you open the command shell, you should ensure
 that you do so with "Run as Administrator" selected. If you are
 attempting to use Chocolatey in a non-administrator setting, you
 must select a different location other than the default install
 location. See
 https://chocolatey.org/install#non-administrative-install for details.


 Do you want to continue?([Y]es/[N]o): Y

Installing the following packages:
ripgrep
By installing you accept licenses for the packages.
Progress: Downloading ripgrep 14.1.0... 100%
ripgrep not installed. An error occurred during installation:
 'C:\ProgramData\chocolatey\lib\ripgrep\legal' 경로에 대한 액세스가 거부되었습니다.
ripgrep package files install completed. Performing other installation steps.
The install of ripgrep was NOT successful.
ripgrep not installed. An error occurred during installation:
 'C:\ProgramData\chocolatey\lib\ripgrep\legal' 경로에 대한 액세스가 거부되었습니다.
This is try 1/3. Retrying after 300 milliseconds.
 Error converted to warning:
 'C:\ProgramData\chocolatey\lib-bad' 경로에 대한 액세스가 거부되었습니다.
This is try 2/3. Retrying after 400 milliseconds.
 Error converted to warning:
 'C:\ProgramData\chocolatey\lib-bad' 경로에 대한 액세스가 거부되었습니다.
Maximum tries of 3 reached. Throwing error.
Cannot create directory "C:\ProgramData\chocolatey\lib-bad". Error was:
System.UnauthorizedAccessException: 'C:\ProgramData\chocolatey\lib-bad' 경로에 대한 액세스가 거부되었습니다.
   위치: System.IO.__Error.WinIOError(Int32 errorCode, String maybeFullPath)
   위치: System.IO.Directory.InternalCreateDirectory(String fullPath, String path, Object dirSecurityObj, Boolean checkHost)
   위치: System.IO.Directory.InternalCreateDirectoryHelper(String path, Boolean checkHost)
   위치: chocolatey.infrastructure.filesystem.DotNetFileSystem.<>c__DisplayClass64.<create_directory>b__63()
   위치: chocolatey.infrastructure.tolerance.FaultTolerance.<>c__DisplayClass1.<retry>b__0()
   위치: chocolatey.infrastructure.tolerance.FaultTolerance.retry[T](Int32 numberOfTries, Func`1 function, Int32 waitDurationMilliseconds, Int32 increaseRetryByMilliseconds, Boolean isSilent)
   위치: chocolatey.infrastructure.filesystem.DotNetFileSystem.create_directory(String directoryPath)
   위치: chocolatey.infrastructure.filesystem.DotNetFileSystem.create_directory_if_not_exists(String directoryPath, Boolean ignoreError)

Chocolatey installed 0/0 packages.
 See the log for details (C:\ProgramData\chocolatey\logs\chocolatey.log).
'C:\ProgramData\chocolatey\lib-bad' 경로에 대한 액세스가 거부되었습니다.
```
powershell (or cmd) 를 admin 권한으로 실행
```
 choco install ripgrep
Chocolatey v0.10.15
Installing the following packages:
ripgrep
By installing you accept licenses for the packages.

ripgrep v14.1.0 [Approved]
ripgrep package files install completed. Performing other installation steps.
The package ripgrep wants to run 'chocolateyinstall.ps1'.
Note: If you don't run this script, the installation will fail.
Note: To confirm automatically next time, use '-y' or consider:
choco feature enable -n allowGlobalConfirmation
Do you want to run the script?([Y]es/[A]ll - yes to all/[N]o/[P]rint): Y

Extracting 64-bit C:\ProgramData\chocolatey\lib\ripgrep\tools\ripgrep-14.1.0-x86_64-pc-windows-msvc.zip to C:\ProgramData\chocolatey\lib\ripgrep\tools...
C:\ProgramData\chocolatey\lib\ripgrep\tools
ripgrep installed to C:\ProgramData\chocolatey\lib\ripgrep\tools
 ShimGen has successfully created a shim for rg.exe
 The install of ripgrep was successful.
  Software installed to 'C:\ProgramData\chocolatey\lib\ripgrep\tools'

Chocolatey installed 1/1 packages.
 See the log for details (C:\ProgramData\chocolatey\logs\chocolatey.log).
```