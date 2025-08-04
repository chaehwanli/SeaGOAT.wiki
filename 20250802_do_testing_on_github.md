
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

