
* forked repository 에서 branch 구조

"support_windows" 라는 branch 에서 작업함. (다음번에는 feature/xxx 로 해야지)
<img width="1323" height="628" alt="image" src="https://github.com/user-attachments/assets/da784e73-cea8-48de-ba71-2ae527080540" />

* github action 에 추가된 "windows-latest" 테스트는 [github에서 테스트](20250802_how_to_do_github_action) 필요하다.

* action workflow 를 동작시키기 위해서는 [main branch에 PR](20250802_how_to_PR_into_main)을 해야 한다.

* windows-latest testing trigger 성공

<img width="904" height="575" alt="image" src="https://github.com/user-attachments/assets/bb65daad-4d4f-4f2c-8f98-b0c3a0328b5e" />

<img width="1682" height="827" alt="image" src="https://github.com/user-attachments/assets/900f67d5-fd7c-445b-be27-1a9a2c8e2694" />

* error를 수정하자.

  - mistyping error
<img width="1464" height="571" alt="image" src="https://github.com/user-attachments/assets/04198a2c-7ea0-4c82-bab0-8618a6ce313b" />

  - 환경 변수 지정(bash 와 powershell 차이점 - [powershell vs cmd - 어떤 shell을 사용할까](20250802_what_shell_is_used_in_github)
<img width="893" height="262" alt="image" src="https://github.com/user-attachments/assets/0ea8dc4d-c385-4fa7-8c9c-fa03f18f5bf6" />

  - process kill 방법(linux 와 windows 차이점)
<img width="726" height="391" alt="image" src="https://github.com/user-attachments/assets/a6d2cac3-ccf5-407f-b898-7b96a673c016" />

  - code 오류

``` sh
================================== FAILURES ===================================
___________________ test_gets_data_using_vector_embeddings ____________________

repo = <tests.conftest.MockRepo 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpz2shwev3\\.git'>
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
1. 현재 코드는 리포지토리의 실제 경로(real_repo_path)를 가짜 경로(fake_repo_path)로 변경하는 기능을 수행합니다.
2. Windows 파일 시스템을 고려해야 하는 부분은:
   - Windows는 경로 구분자로 백슬래시()를 사용하지만, 코드에서는 슬래시(/)를 사용하고 있음
   - 경로 비교 시 대소문자를 구분하지 않아야 함 (Windows는 대소문자 구분 없음)
   - UNC 경로(\server\share 형식) 지원 고려
3. 필요한 수정 사항:
   - 경로 정규화를 위해 os.path.normpath 사용
   - 경로 비교 시 대소문자 무시
   - 백슬래시와 슬래시 모두 처리 가능하도록 수정
4. 추가로 고려할 사항:
   - os.path 모듈을 사용하여 플랫폼 독립적인 경로 처리
   - raw string 사용 (r"path")으로 백슬래시 이스케이프 문제 방지

Windows 파일 시스템을 고려한 코드 수정이 필요합니다. 다음 사항들을 반영해야 합니다:

1. 경로 구분자 처리:
   - Windows는 ``를 사용하지만 Unix는 `/`를 사용
   - `os.path` 모듈을 사용해 플랫폼 독립적인 경로 처리 필요
2. 대소문자 구분:
   - Windows는 경로 대소문자를 구분하지 않음
   - 비교 시 `lower()` 또는 `casefold()` 사용 필요
3. UNC 경로 지원:
   - 네트워크 경로(\server\share) 지원 고려
4. raw string 사용:
   - 백슬래시 이스케이프 문제 방지를 위해 raw string 사용

```
def normalize_full_paths(data, repo):
    real_repo_path = repo.working_dir
    fake_repo_path = "/path/to/repo"
    deep_copy_of_data = copy.deepcopy(data)
    
    if os.name == "nt":  # Windows 시스템인 경우
        # Windows 전용 처리
        normalized_full_path = os.path.normpath(deep_copy_of_data["fullPath"])
        normalized_real_path = os.path.normpath(real_repo_path)
        
        if normalized_full_path.lower().startswith(normalized_real_path.lower()):
            deep_copy_of_data["fullPath"] = normalized_full_path.replace(
                normalized_real_path, fake_repo_path
            ).replace(os.sep, '/')
    else:  # 그 외 시스템 (Linux, Mac 등)
        # 기존 코드 유지
        deep_copy_of_data["fullPath"] = deep_copy_of_data["fullPath"].replace(
            real_repo_path, fake_repo_path
        )

    return deep_copy_of_data
```

