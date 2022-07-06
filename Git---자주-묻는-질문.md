# 1. .gitignore 수정했는데 커밋 제외가 안되요.
커밋 제외를 희망하는 파일이 .gitignore에 삽입되기 전에 로컬 저장소에 존재했다면 .gitignore 수정 후에도 적용 되지 않습니다.
이럴때는 하기 명령어를 순서대로 입력 후 commit 해주세요.

    1. `git rm -rf --cached .`
    2. `git add .`