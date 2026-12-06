# Bo-dock 기본 배경화면 (`wallpapers/`)

여기에 `default.jpg` (또는 `default.png`) 파일을 올리면 모든 Bo-dock 런처의 초기 배경화면으로 자동 적용됩니다!

## 적용 우선순위
1. `default.jpg` (기본값 — `manifest.json`의 `defaultWallpaper`)
2. `default.png` (1차 폴백)
3. `default.webp` (2차 폴백)

배경 목록이나 메타데이터(`name`, `dark` 등)를 추가·변경할 때는 같은 폴더의 `manifest.json`을 함께 수정해 주세요.
