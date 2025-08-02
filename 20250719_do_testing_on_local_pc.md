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

   ``` sh
   C:\GitHubRepo\ch_seagoat\SeaGOAT>poetry install --no-interaction --no-root
   ...
     - Installing halo (0.0.31): Preparing...
     - Installing ipykernel (6.30.0)
     - Installing jupyterlab-widgets (3.0.15)
   ...
     - Installing syrupy (4.9.1)
     - Installing waitress (3.0.2)

   C:\GitHubRepo\ch_seagoat\SeaGOAT>poetry install --no-interaction --no-root
   Installing dependencies from lock file

   No dependencies to install or update
   ```

3. **테스트 실행**
   ```sh
   poetry run pytest . -vvs --timeout=300 --cov seagoat --cov-report=xml
   ```

   ``` sh
C:\GitHubRepo\ch_seagoat\SeaGOAT>poetry run pytest . -vvs --timeout=300 --cov seagoat --cov-report=xml
Test session starts (platform: win32, Python 3.13.5, pytest 8.4.1, pytest-sugar 1.0.0)
cachedir: .pytest_cache
rootdir: C:\GitHubRepo\ch_seagoat\SeaGOAT
configfile: pyproject.toml
plugins: anyio-4.8.0, asyncio-1.1.0, clarity-1.0.1, cov-6.2.1, fast-first-1.0.5, leaks-0.3.1, mock-3.14.1, profiling-1.8.1, sugar-1.0.0, testmon-2.1.3, timeout-2.4.0, syrupy-4.9.1
asyncio: mode=Mode.STRICT, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
timeout: 300.0s
timeout method: thread
timeout func_only: False
collected 200 items                                                                                                         
C:\Users\chaeh\.cache\chroma\onnx_models\all-MiniLM-L6-v2\onnx.tar.gz: 100%|██████████| 79.3M/79.3M [01:06<00:00, 1.26MiB/s]
Analyzing source code: 7it [01:13, 10.52s/it]MiniLM-L6-v2\onnx.tar.gz: 100%|█████████▉| 79.3M/79.3M [01:06<00:00, 1.38MiB/s]


―――――――――――――――――――――――――――――――――――――――――― test_gets_data_using_vector_embeddings ―――――――――――――――――――――――――――――――――――――――――― 

repo = <tests.conftest.MockRepo 'C:\\Users\\chaeh\\AppData\\Local\\Temp\\tmpmv9u162d\\.git'>
snapshot = list([
  dict({
    'blocks': list([
      dict({
        'lineTypeCount': dict({
          'result': 2,
        }),
 ...0000002,
      }),
    ]),
    'fullPath': '/path/to/repo/file1.md',
    'path': 'file1.md',
    'score': 1.8,
  }),
])

    @pytest.mark.asyncio
    async def test_gets_data_using_vector_embeddings(repo, snapshot):
        seagoat = Engine(repo.working_dir)
        seagoat.analyze_codebase()
        my_query = "lightweight markup language"
        results = await seagoat.query(my_query)

        # Tests that results are sorted according to relevance
        assert results[0].gitfile.path == "file1.md"

        # Tests that results are grouped by file
        assert len(set(result.gitfile.path for result in results)) == len(list(results))

        # Tests that file lines are included for each result
>       assert [
            normalize_full_paths(result.to_json(), repo) for result in results
        ] == snapshot
E       AssertionError: assert [+ received] == [- snapshot]
E           list([
E             ...
E               ]),
E         -     'fullPath': '/path/to/repo/file1.md',
E         +     'fullPath': '/path/to/repo\\file1.md',
E               'path': 'file1.md',
E             ...
E           ])

tests\test_chroma.py:40: AssertionError
```

4. **테스트 통과 여부 확인**
   - 경로, 인코딩, 외부 명령어 등에서 에러가 발생하는지 확인

---

## 요약 체크리스트

- [ ] 로컬 Windows에서 ripgrep, Python, Poetry, 의존성 설치 및 테스트 실행
- [ ] 문제 발생 시 코드 수정 및 재테스트

---
## install ripgrep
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
---
## install poetry
```
pip install poetry
WARNING: Ignoring invalid distribution -ip (c:\python39\lib\site-packages)
Collecting poetry
  Downloading poetry-2.1.3-py3-none-any.whl.metadata (7.1 kB)
Collecting build<2.0.0,>=1.2.1 (from poetry)
  Downloading build-1.2.2.post1-py3-none-any.whl.metadata (6.5 kB)
Collecting cachecontrol<0.15.0,>=0.14.0 (from cachecontrol[filecache]<0.15.0,>=0.14.0->poetry)
  Downloading cachecontrol-0.14.3-py3-none-any.whl.metadata (3.1 kB)
Collecting cleo<3.0.0,>=2.1.0 (from poetry)
  Downloading cleo-2.1.0-py3-none-any.whl.metadata (12 kB)
Collecting dulwich<0.23.0,>=0.22.6 (from poetry)
  Downloading dulwich-0.22.8-cp39-cp39-win_amd64.whl.metadata (5.1 kB)
Collecting fastjsonschema<3.0.0,>=2.18.0 (from poetry)
  Downloading fastjsonschema-2.21.1-py3-none-any.whl.metadata (2.2 kB)
Collecting findpython<0.7.0,>=0.6.2 (from poetry)
  Downloading findpython-0.6.3-py3-none-any.whl.metadata (5.3 kB)
Requirement already satisfied: importlib-metadata<8.7,>=4.4 in c:\users\chaeh\appdata\roaming\python\python39\site-packages (from poetry) (6.0.0)
Collecting installer<0.8.0,>=0.7.0 (from poetry)
  Downloading installer-0.7.0-py3-none-any.whl.metadata (936 bytes)
Collecting keyring<26.0.0,>=25.1.0 (from poetry)
  Downloading keyring-25.6.0-py3-none-any.whl.metadata (20 kB)
Collecting packaging>=24.0 (from poetry)
  Downloading packaging-25.0-py3-none-any.whl.metadata (3.3 kB)
Collecting pbs-installer<2026.0.0,>=2025.1.6 (from pbs-installer[download,install]<2026.0.0,>=2025.1.6->poetry)
  Downloading pbs_installer-2025.7.12-py3-none-any.whl.metadata (991 bytes)
Collecting pkginfo<2.0,>=1.12 (from poetry)
  Downloading pkginfo-1.12.1.2-py3-none-any.whl.metadata (13 kB)
Requirement already satisfied: platformdirs<5,>=3.0.0 in c:\users\chaeh\appdata\roaming\python\python39\site-packages (from poetry) (3.0.0)
Collecting poetry-core==2.1.3 (from poetry)
  Downloading poetry_core-2.1.3-py3-none-any.whl.metadata (3.5 kB)
Collecting pyproject-hooks<2.0.0,>=1.0.0 (from poetry)
  Downloading pyproject_hooks-1.2.0-py3-none-any.whl.metadata (1.3 kB)
Requirement already satisfied: requests<3.0,>=2.26 in c:\python39\lib\site-packages (from poetry) (2.31.0)
Collecting requests-toolbelt<2.0.0,>=1.0.0 (from poetry)
  Downloading requests_toolbelt-1.0.0-py2.py3-none-any.whl.metadata (14 kB)
Collecting shellingham<2.0,>=1.5 (from poetry)
  Downloading shellingham-1.5.4-py2.py3-none-any.whl.metadata (3.5 kB)
Collecting tomli<3.0.0,>=2.0.1 (from poetry)
  Downloading tomli-2.2.1-py3-none-any.whl.metadata (10 kB)
Collecting tomlkit<1.0.0,>=0.11.4 (from poetry)
  Downloading tomlkit-0.13.3-py3-none-any.whl.metadata (2.8 kB)
Collecting trove-classifiers>=2022.5.19 (from poetry)
  Downloading trove_classifiers-2025.5.9.12-py3-none-any.whl.metadata (2.3 kB)
Collecting virtualenv<21.0.0,>=20.26.6 (from poetry)
  Downloading virtualenv-20.31.2-py3-none-any.whl.metadata (4.5 kB)
Requirement already satisfied: colorama in c:\users\chaeh\appdata\roaming\python\python39\site-packages (from build<2.0.0,>=1.2.1->poetry) (0.4.6)
Collecting msgpack<2.0.0,>=0.5.2 (from cachecontrol<0.15.0,>=0.14.0->cachecontrol[filecache]<0.15.0,>=0.14.0->poetry)
  Downloading msgpack-1.1.1-cp39-cp39-win_amd64.whl.metadata (8.6 kB)
Collecting filelock>=3.8.0 (from cachecontrol[filecache]<0.15.0,>=0.14.0->poetry)
  Downloading filelock-3.18.0-py3-none-any.whl.metadata (2.9 kB)
Collecting crashtest<0.5.0,>=0.4.1 (from cleo<3.0.0,>=2.1.0->poetry)
  Downloading crashtest-0.4.1-py3-none-any.whl.metadata (1.1 kB)
Collecting rapidfuzz<4.0.0,>=3.0.0 (from cleo<3.0.0,>=2.1.0->poetry)
  Downloading rapidfuzz-3.13.0-cp39-cp39-win_amd64.whl.metadata (12 kB)
Requirement already satisfied: urllib3>=1.25 in c:\python39\lib\site-packages (from dulwich<0.23.0,>=0.22.6->poetry) (1.26.14)
Requirement already satisfied: zipp>=0.5 in c:\users\chaeh\appdata\roaming\python\python39\site-packages (from importlib-metadata<8.7,>=4.4->poetry) (3.15.0)
Collecting pywin32-ctypes>=0.2.0 (from keyring<26.0.0,>=25.1.0->poetry)
  Downloading pywin32_ctypes-0.2.3-py3-none-any.whl.metadata (3.9 kB)
Collecting jaraco.classes (from keyring<26.0.0,>=25.1.0->poetry)
  Downloading jaraco.classes-3.4.0-py3-none-any.whl.metadata (2.6 kB)
Collecting jaraco.functools (from keyring<26.0.0,>=25.1.0->poetry)
  Downloading jaraco_functools-4.2.1-py3-none-any.whl.metadata (2.9 kB)
Collecting jaraco.context (from keyring<26.0.0,>=25.1.0->poetry)
  Downloading jaraco.context-6.0.1-py3-none-any.whl.metadata (4.1 kB)
Collecting httpx<1,>=0.27.0 (from pbs-installer[download,install]<2026.0.0,>=2025.1.6->poetry)
  Downloading httpx-0.28.1-py3-none-any.whl.metadata (7.1 kB)
Collecting zstandard>=0.21.0 (from pbs-installer[download,install]<2026.0.0,>=2025.1.6->poetry)
  Downloading zstandard-0.23.0-cp39-cp39-win_amd64.whl.metadata (3.0 kB)
Requirement already satisfied: charset-normalizer<4,>=2 in c:\python39\lib\site-packages (from requests<3.0,>=2.26->poetry) (3.2.0)
Requirement already satisfied: idna<4,>=2.5 in c:\python39\lib\site-packages (from requests<3.0,>=2.26->poetry) (3.4)
Requirement already satisfied: certifi>=2017.4.17 in c:\python39\lib\site-packages (from requests<3.0,>=2.26->poetry) (2022.12.7)
Collecting distlib<1,>=0.3.7 (from virtualenv<21.0.0,>=20.26.6->poetry)
  Downloading distlib-0.4.0-py2.py3-none-any.whl.metadata (5.2 kB)
Collecting platformdirs<5,>=3.0.0 (from poetry)
  Downloading platformdirs-4.3.8-py3-none-any.whl.metadata (12 kB)
Requirement already satisfied: anyio in c:\users\chaeh\appdata\roaming\python\python39\site-packages (from httpx<1,>=0.27.0->pbs-installer[download,install]<2026.0.0,>=2025.1.6->poetry) (3.6.2)
Collecting httpcore==1.* (from httpx<1,>=0.27.0->pbs-installer[download,install]<2026.0.0,>=2025.1.6->poetry)
  Downloading httpcore-1.0.9-py3-none-any.whl.metadata (21 kB)
Collecting h11>=0.16 (from httpcore==1.*->httpx<1,>=0.27.0->pbs-installer[download,install]<2026.0.0,>=2025.1.6->poetry)
  Downloading h11-0.16.0-py3-none-any.whl.metadata (8.3 kB)
Collecting more-itertools (from jaraco.classes->keyring<26.0.0,>=25.1.0->poetry)
  Downloading more_itertools-10.7.0-py3-none-any.whl.metadata (37 kB)
Collecting backports.tarfile (from jaraco.context->keyring<26.0.0,>=25.1.0->poetry)
  Downloading backports.tarfile-1.2.0-py3-none-any.whl.metadata (2.0 kB)
Requirement already satisfied: sniffio>=1.1 in c:\python39\lib\site-packages (from anyio->httpx<1,>=0.27.0->pbs-installer[download,install]<2026.0.0,>=2025.1.6->poetry) (1.3.0)
Downloading poetry-2.1.3-py3-none-any.whl (278 kB)
Downloading poetry_core-2.1.3-py3-none-any.whl (332 kB)
Downloading build-1.2.2.post1-py3-none-any.whl (22 kB)
Downloading cachecontrol-0.14.3-py3-none-any.whl (21 kB)
Downloading cleo-2.1.0-py3-none-any.whl (78 kB)
Downloading dulwich-0.22.8-cp39-cp39-win_amd64.whl (610 kB)
   ---------------------------------------- 610.3/610.3 kB 21.8 MB/s eta 0:00:00
Downloading fastjsonschema-2.21.1-py3-none-any.whl (23 kB)
Downloading findpython-0.6.3-py3-none-any.whl (20 kB)
Downloading installer-0.7.0-py3-none-any.whl (453 kB)
Downloading keyring-25.6.0-py3-none-any.whl (39 kB)
Downloading packaging-25.0-py3-none-any.whl (66 kB)
Downloading pbs_installer-2025.7.12-py3-none-any.whl (59 kB)
Downloading pkginfo-1.12.1.2-py3-none-any.whl (32 kB)
Downloading pyproject_hooks-1.2.0-py3-none-any.whl (10 kB)
Downloading requests_toolbelt-1.0.0-py2.py3-none-any.whl (54 kB)
Downloading shellingham-1.5.4-py2.py3-none-any.whl (9.8 kB)
Downloading tomli-2.2.1-py3-none-any.whl (14 kB)
Downloading tomlkit-0.13.3-py3-none-any.whl (38 kB)
Downloading trove_classifiers-2025.5.9.12-py3-none-any.whl (14 kB)
Downloading virtualenv-20.31.2-py3-none-any.whl (6.1 MB)
   ---------------------------------------- 6.1/6.1 MB 14.2 MB/s eta 0:00:00
Downloading platformdirs-4.3.8-py3-none-any.whl (18 kB)
Downloading crashtest-0.4.1-py3-none-any.whl (7.6 kB)
Downloading distlib-0.4.0-py2.py3-none-any.whl (469 kB)
Downloading filelock-3.18.0-py3-none-any.whl (16 kB)
Downloading httpx-0.28.1-py3-none-any.whl (73 kB)
Downloading httpcore-1.0.9-py3-none-any.whl (78 kB)
Downloading msgpack-1.1.1-cp39-cp39-win_amd64.whl (71 kB)
Downloading pywin32_ctypes-0.2.3-py3-none-any.whl (30 kB)
Downloading rapidfuzz-3.13.0-cp39-cp39-win_amd64.whl (1.6 MB)
   ---------------------------------------- 1.6/1.6 MB 14.7 MB/s eta 0:00:00
Downloading zstandard-0.23.0-cp39-cp39-win_amd64.whl (495 kB)
Downloading jaraco.classes-3.4.0-py3-none-any.whl (6.8 kB)
Downloading jaraco.context-6.0.1-py3-none-any.whl (6.8 kB)
Downloading jaraco_functools-4.2.1-py3-none-any.whl (10 kB)
Downloading backports.tarfile-1.2.0-py3-none-any.whl (30 kB)
Downloading more_itertools-10.7.0-py3-none-any.whl (65 kB)
Downloading h11-0.16.0-py3-none-any.whl (37 kB)
WARNING: Ignoring invalid distribution -ip (c:\python39\lib\site-packages)
Installing collected packages: trove-classifiers, fastjsonschema, distlib, zstandard, tomlkit, tomli, shellingham, rapidfuzz, pywin32-ctypes, pyproject-hooks, poetry-core, platformdirs, pkginfo, pbs-installer, packaging, msgpack, more-itertools, installer, h11, filelock, dulwich, crashtest, backports.tarfile, virtualenv, requests-toolbelt, jaraco.functools, jaraco.context, jaraco.classes, httpcore, findpython, cleo, cachecontrol, build, keyring, httpx, poetry
  Attempting uninstall: fastjsonschema
    Found existing installation: fastjsonschema 2.16.3
    Uninstalling fastjsonschema-2.16.3:
      Successfully uninstalled fastjsonschema-2.16.3
  Attempting uninstall: platformdirs
    Found existing installation: platformdirs 3.0.0
    Uninstalling platformdirs-3.0.0:
      Successfully uninstalled platformdirs-3.0.0
  Attempting uninstall: packaging
    Found existing installation: packaging 23.0
    Uninstalling packaging-23.0:
      Successfully uninstalled packaging-23.0
  Attempting uninstall: h11
    Found existing installation: h11 0.14.0
    Uninstalling h11-0.14.0:
      Successfully uninstalled h11-0.14.0
WARNING: Ignoring invalid distribution -ip (c:\python39\lib\site-packages)
Successfully installed backports.tarfile-1.2.0 build-1.2.2.post1 cachecontrol-0.14.3 cleo-2.1.0 crashtest-0.4.1 distlib-0.4.0 dulwich-0.22.8 fastjsonschema-2.21.1 filelock-3.18.0 findpython-0.6.3 h11-0.16.0 httpcore-1.0.9 httpx-0.28.1 installer-0.7.0 jaraco.classes-3.4.0 jaraco.context-6.0.1 jaraco.functools-4.2.1 keyring-25.6.0 more-itertools-10.7.0 msgpack-1.1.1 packaging-25.0 pbs-installer-2025.7.12 pkginfo-1.12.1.2 platformdirs-4.3.8 poetry-2.1.3 poetry-core-2.1.3 pyproject-hooks-1.2.0 pywin32-ctypes-0.2.3 rapidfuzz-3.13.0 requests-toolbelt-1.0.0 shellingham-1.5.4 tomli-2.2.1 tomlkit-0.13.3 trove-classifiers-2025.5.9.12 virtualenv-20.31.2 zstandard-0.23.0

[notice] A new release of pip is available: 24.3.1 -> 25.1.1
[notice] To update, run: python.exe -m pip install --upgrade pip
```
---
## poetry 의존성 설치
```
 poetry install --no-interaction --no-root

Poetry could not find a pyproject.toml file in C:\WINDOWS\system32 or its parents
```
[poetry could not find a pyproject.toml file 에러 설명](20250719_explain_poetry_could_not_find_a_pyproject_toml_file)

```
C:\GitHubRepo\ch_seagoat\SeaGOAT>poetry install --no-interaction --no-root

Current Python version (3.9.6) is not allowed by the project (^3.10, < 3.14).
Please change python executable via the "env use" command.
```