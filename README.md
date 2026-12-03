# ADSMAP GitHub Pages 홈페이지

## 구성
- `index.html` : 메인 페이지 구조와 문구
- `assets/css/style.css` : 반응형 디자인
- `assets/js/main.js` : 모바일 메뉴 및 연도 표시

## GitHub Pages 배포
1. GitHub에서 새 저장소(repository)를 만듭니다.
2. 이 폴더 안의 파일과 `assets` 폴더를 저장소 최상위(root)에 업로드합니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Build and deployment**에서 `Deploy from a branch`를 선택합니다.
5. Branch는 `main`, 폴더는 `/ (root)`로 지정하고 Save를 누릅니다.
6. 잠시 후 `https://깃허브아이디.github.io/저장소이름/` 주소로 접속합니다.

## 실제 홈페이지에 맞게 수정할 부분
현재 참고 사이트를 자동으로 불러오지 못해, 회사 정보나 서비스 내용을 임의로 만들어 넣지 않은 기본 시안입니다.
- `index.html`의 회사 소개, 사업 분야, 주요 활동 문구
- 문의 이메일 `contact@example.com`
- 로고와 실제 사진/배너 이미지
- 메뉴 이름과 섹션 구성

이미지 파일은 `assets/images/` 폴더를 만들어 넣고, HTML의 이미지 경로를 연결하면 됩니다.
Google Fonts를 불러오지 못하는 환경에서도 기본 글꼴로 표시됩니다.
