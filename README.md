[README.md](https://github.com/user-attachments/files/35538032/README.md)
# 예비교사 유보통합 준비 허브

업로드해 주신 HTML 플랫폼을 `index.html`로 그대로 보존하고, GitHub Pages 자동 배포 설정을 추가한 폴더입니다.

## GitHub Pages 배포 방법

1. GitHub에 로그인하고 **New repository**를 선택합니다.
2. 저장소 이름을 예: `yubo-integration-hub`로 정합니다.
3. 저장소를 **Public**으로 만들고 생성합니다.
4. 이 폴더 안의 모든 파일과 폴더(`index.html`, `.github`)를 저장소 최상위에 업로드합니다.
   - `index.html`이 저장소 최상위에 있어야 합니다.
   - `.github/workflows/pages.yml` 경로도 그대로 유지합니다.
5. 저장소의 **Settings → Pages → Build and deployment**에서 **Source**를 `GitHub Actions`로 선택합니다.
6. **Actions** 탭에서 `Deploy static site to GitHub Pages` 작업이 완료될 때까지 기다립니다.
7. 저장소의 **Settings → Pages**에 표시되는 공개 주소를 열면 됩니다.

## 기능 관련 참고

- 체크리스트, 포트폴리오, 달력은 브라우저의 `localStorage`를 사용하므로 방문한 브라우저에 로컬 저장됩니다. 다른 기기·브라우저와 자동 동기화되지는 않습니다.
- 원본 HTML의 Q&A 및 커뮤니티는 `claude.use(...)` 연결 기능에 의존합니다. GitHub Pages는 정적 호스팅이므로 해당 연결이 별도로 구성되어 있지 않으면 Q&A/커뮤니티가 작동하지 않을 수 있습니다.
- 이 패키지는 원본 화면과 코드를 임의로 바꾸지 않고, GitHub Pages 배포 파일과 자동 배포 워크플로만 추가했습니다.
