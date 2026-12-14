# 파트 일정표 (앱 형식 / GitHub Pages)

휴가·점당·회의 일정표입니다. 폰 홈 화면에 추가해서 앱처럼 쓸 수 있어요.

## GitHub에 올리는 방법 (웹 화면에서)
1. github.com에 가입하고 로그인해요.
2. 오른쪽 위 **+ → New repository**를 눌러요.
3. 이름은 `part-schedule`처럼 영문으로 짓고 **Public**을 선택한 뒤 **Create repository**를 눌러요.
4. **uploading an existing file**을 눌러, 압축을 푼 파일 전부를 끌어다 놓아요
   (`index.html`, `manifest.webmanifest`, `sw.js`, 아이콘 3개). **Commit changes**를 눌러요.
5. **Settings → Pages**에서 Source를 **Deploy from a branch**로 두고, Branch를 `main` / `(root)`로 고른 뒤 **Save**해요.
6. 1~2분 뒤 `https://내아이디.github.io/part-schedule/` 주소로 열려요.

## 폰에서 앱처럼 쓰기
- **아이폰 (Safari)**: 공유 버튼 → **홈 화면에 추가**
- **안드로이드 (Chrome)**: ⋮ 메뉴 → **앱 설치** 또는 **홈 화면에 추가**

## 꼭 알아두세요
- 일정은 **그 폰의 브라우저(앱)에만 저장**돼요. GitHub에는 올라가지 않고, 팀원끼리 자동으로 공유되지도 않아요.
- 아이폰은 Safari에서 입력한 일정과 홈 화면 앱의 일정이 따로 저장될 수 있어요. 홈 화면에 추가한 뒤에는 그 아이콘으로만 쓰세요.
- 설정의 **백업 텍스트 만들기**로 가끔 백업해 두세요.
- Public 저장소는 누구나 코드를 볼 수 있어요. 기본 팀원 이름은 `팀원1~4`로 되어 있고, 실제 이름은 앱의 **설정**에서 입력하면 그 폰에만 저장돼요.
- 휴일은 2026~2028년까지 들어 있어요. 이후 연도는 `index.html`의 `KR_HOL`에 추가하세요.
