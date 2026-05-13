# Perfect Manager Releases

이 저장소는 Perfect Manager의 소스코드 저장소가 아니라, 사용자 배포용 파일을 올리는 공개 릴리즈 저장소입니다.

## 용도

- 자동 업데이트용 zip 파일 배포
- 신규 설치용 zip 파일 배포
- 버전별 GitHub Release 관리

## 릴리즈 파일

각 버전의 GitHub Release에는 보통 아래 파일을 첨부합니다.

```text
perfectmanager-update-x.y.z-win.zip
perfectmanager-install-x.y.z-win.zip
```

- `perfectmanager-update-x.y.z-win.zip`: 프로그램 자동 업데이트용 파일
- `perfectmanager-install-x.y.z-win.zip`: 신규 설치자에게 전달하는 설치용 파일

## 자동 업데이트 설정

백엔드 서버의 `.env`에서 최신 버전과 다운로드 URL을 설정합니다.

```env
APP_LATEST_VERSION=2.0.9
APP_DOWNLOAD_URL=https://github.com/nexcorelabai/perfectmanager-releases/releases/download/v2.0.9/perfectmanager-update-2.0.9-win.zip
APP_DOWNLOAD_SHA256=92f82fded88de7a0d450b36571e79f2765f9871c046100b2d7bdd0b34a123aaa
APP_UPDATE_REQUIRED=false
APP_UPDATE_NOTES=2.0.9 버전 업데이트가 있습니다.
```

`.env`를 수정한 뒤에는 백엔드 서비스를 재시작해야 합니다.

```bash
sudo systemctl restart perfect-manager.service
```

## 주의사항

- 이 저장소는 public 상태여야 자동 업데이트가 정상 동작합니다.
- private 저장소에 릴리즈 파일을 올리면 사용자의 프로그램이 로그인 없이 다운로드할 수 없습니다.
- GitHub가 자동으로 생성하는 `Source code (zip)` 파일은 자동 업데이트에 사용하지 않습니다.
- 자동 업데이트에는 직접 업로드한 `perfectmanager-update-x.y.z-win.zip` 파일만 사용합니다.
