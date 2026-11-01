<div align="center">

# github-actions-study

push할 때마다 파일을 만들어 Google Drive에 올려 보는 GitHub Actions 연습

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-124532?logo=githubactions&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google%20Drive-555555?logo=googledrive&logoColor=white)

</div>

## 소개

GitHub Actions의 기본 구조(트리거, job, step)와 저장소 Secrets 사용법을 익히려고 만든 저장소입니다. 워크플로 하나만 있습니다.

## 워크플로

`.github/workflows/test.yml`

```text
push
→ 저장소 체크아웃 (actions/checkout@v4)
→ success.txt 생성
→ Google Drive 폴더에 업로드 (adityak74/google-drive-upload-git-action, 같은 이름이면 덮어쓰기)
```

## 직접 해 보려면

1. Google Cloud에서 서비스 계정을 만들고 Drive API를 켭니다.
2. 업로드할 Drive 폴더를 서비스 계정 이메일과 공유합니다.
3. 저장소 **Settings > Secrets and variables > Actions**에 두 값을 넣습니다.

| Secret | 값 |
| --- | --- |
| `GDRIVE_CREDENTIALS` | 서비스 계정 키(JSON) |
| `FOLDER_ID` | Drive 폴더 주소의 마지막 부분 |

4. 아무 커밋이나 push하고 **Actions** 탭에서 실행 결과를 확인합니다.

## 기록

- 체크아웃 뒤 메시지만 출력하던 첫 워크플로는 성공했습니다.
- Drive 업로드 단계를 넣은 뒤 세 번 실행했는데 모두 실패로 끝났습니다. 마지막 커밋에서 YAML을 정리했지만 그 실행도 실패했고, 실행 로그는 보관 기간이 지나 원인을 다시 확인할 수 없습니다.
- 다시 해 본다면 Secrets 값이 제대로 들어갔는지, Drive 폴더를 서비스 계정과 공유했는지부터 확인할 생각입니다.
