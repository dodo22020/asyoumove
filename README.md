# 자리짓기 (ZARI-JITGI / As You Move)

몸의 동작으로 파일의 자리를 만들고, 그 경험을 다시 찾는 단서로 삼는 인터랙션 실험 프로젝트.

- `index.html` — 자리짓기 입구. 맥북프로 16 기본 화면(1728×1117) 크기로 고정해 `app.html`을 띄움 (주소 뒤에 `?full`을 붙이면 화면 전체 사용)
- `app.html` — 자리짓기 본체
- `prototype.html` — 물리적 인터랙션 프로토타입 모음 (아이패드 12.9인치 터치)
- `demos/` — 도구상자 시연 영상

## 깃허브에 올리기 (웹 드래그 방식)
1. github.com → New repository → 이름 `asyoumove` → Public → Create
2. "uploading an existing file" 클릭 → 이 폴더 안의 **파일과 demos 폴더 전체**를 드래그 (파일당 25MB 이하, 모두 충족)
3. Commit changes
4. Settings → Pages → Branch `main` / `/ (root)` → Save
5. 1~2분 뒤 `https://<아이디>.github.io/asyoumove/` 로 접속 (https라 카메라·마이크 사용 가능)

## 전시장 아이맥에서 실행
- 크롬으로 위 주소를 연 뒤 `Cmd+Ctrl+F`(전체 화면), 또는 터미널:
  `open -a "Google Chrome" --args --kiosk "https://<아이디>.github.io/asyoumove/"`
- 큰 화면(아이맥 27인치)에서도 맥북프로 16과 같은 크기·레이아웃으로 가운데에 표시됩니다.
- 카메라·마이크는 처음 한 번 허용 필요. 인터넷 연결 필요(MediaPipe CDN).
- 프로토타입 모음: `.../prototype.html` (아이패드 Safari → 공유 → 홈 화면에 추가)
