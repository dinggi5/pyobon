<p align="center">
  <img src=".github/readme/icon.svg" width="88" alt="표본 앱 아이콘" />
</p>

<h1 align="center">표본 Pyobon</h1>

<p align="center">여백과 매트로 완성하는 사진 액자</p>

<p align="center">
  <a href="https://apps.apple.com/kr/app/id6804689048"><img src="https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/ko-kr" alt="App Store에서 다운로드" height="44" /></a>&nbsp;
  <a href="SUPPORT.md"><img src=".github/readme/btn-web.svg" height="44" alt="도움말 · 지원" /></a>&nbsp;
  <img src=".github/readme/btn-android.svg" height="44" alt="Android 준비 중" />
</p>

<br />

<p align="center">
  <img src="screenshots/01-main.jpg" width="23.5%" alt="기본 편집 화면" />
  <img src="screenshots/02-mat-detail.jpg" width="23.5%" alt="가로 사진과 매트 단면" />
  <img src="screenshots/03-advanced.jpg" width="23.5%" alt="고급 조절 시트" />
  <img src="screenshots/04-save-sheet.jpg" width="23.5%" alt="저장 화질과 색공간 선택" />
</p>

<br />

**표본**은 사진 한 장에 여백·매트·테두리를 입히는 오프라인 액자 앱입니다. 사진을 자르지 않고, 고른 비율과의 차이를 여백으로 채웁니다. 계정, 광고, 네트워크 연결 없이 모든 처리를 기기 안에서 끝냅니다.

- **전시 액자 그대로** — `4:5 · 1:1 · 3:4 · 9:16 · 원본`, `없음 · 여백 · 매트`, 편심(`약 · 중 · 강`), 상하좌우 개별 여백, 바깥 테두리, 내 프리셋 `1·2·3`.
- **원본 그대로, 선명하게** — 48MP 네이티브 다운샘플링, `SkPicture` 단일 렌더 경로, 정수 픽셀 스냅, `Catmull-Rom` 리샘플링, `1080px · 1440px · 원본(24MP)`, `sRGB · Adobe RGB · Display P3`, 300 DPI JPEG.
- **빠른 연속 작업** — 최대 20장 필름스트립, 일괄 저장, 되돌리기(`⌘Z`), 크게 보기. iPhone · iPad(가로 2단) · Apple Silicon Mac(끌어놓기 · 폴더 저장) 지원.
- **완전 오프라인** — 네트워크 통신 · 수집 데이터 0. 시스템 사진 선택기로 보관함 전체 권한을 요구하지 않습니다.

<br />

### 아키텍처

<p align="center">
  <img src=".github/readme/architecture.svg" width="100%" alt="표본 단일 렌더 아키텍처" />
</p>

<br />

### 기술 스택

| 구분 | 기술 |
| :--- | :--- |
| **앱** | Expo · React Native · React 19 · TypeScript |
| **렌더링** | `@shopify/react-native-skia` (`PictureRecorder` · GPU 미리보기 · CPU 저장) |
| **디코더** | Swift `ImageIO` · Kotlin `ImageDecoder` |
| **플랫폼** | iPhone · iPad · Apple Silicon Mac · Android |

<br />

[도움말 · 지원](SUPPORT.md) · [개인정보처리방침](PRIVACY.md) · [GitHub Issues](https://github.com/dinggi5/pyobon/issues) · [문의](mailto:jeufilm2470@gmail.com) · [@jeu_film](https://www.instagram.com/jeu_film/)

<sub>소스 코드는 비공개입니다.</sub>
