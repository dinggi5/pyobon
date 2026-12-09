<p align="center">
  <img src=".github/readme/icon.svg" width="92" alt="표본 앱 아이콘" />
</p>

<h1 align="center">표본 Pyobon</h1>

<p align="center">사진을 자르지 않고 여백과 매트를 두르는 액자 앱</p>

<p align="center">
  <a href="https://apps.apple.com/kr/app/id6804689048"><img src="https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/ko-kr" alt="App Store에서 다운로드" height="44" /></a>&nbsp;
  <a href="SUPPORT.md"><img src=".github/readme/btn-web.svg" height="44" alt="도움말 · 지원" /></a>&nbsp;
  <img src=".github/readme/btn-android.svg" height="44" alt="Android 준비 중" />
</p>

<br />

### 한눈에 보기

**표본**은 사진작가가 SNS에 올릴 사진 한 장에 **여백 · 매트 · 테두리**를 3탭 안에 입히고 저장하는 오프라인 액자 앱입니다. 들어온 사진은 **원래 비율 그대로 통째로** 나가며, 고른 캔버스 비율과의 차이는 여백이 채웁니다. 계정·광고·인터넷 연결이 전혀 없고, 모든 디코드와 합성은 기기 안에서 끝납니다.

| 항목 | 내용 |
| :--- | :--- |
| **App Store** | [**표본 — iPhone · iPad · Apple Silicon Mac**](https://apps.apple.com/kr/app/id6804689048) 정식 출시 |
| **Google Play** | Android (`minSdk 28` · `targetSdk 36`) 비공개 테스트 준비 중 |
| **핵심 원칙** | **크롭 0** · 출력물 항상 사진 1장 · 3탭 완료 · 마지막 세팅 자동 기억 |
| **렌더 · 색 관리** | 단일 `SkPicture` 경로 · 네이티브 다운샘플(48MP 대응) · 정수 픽셀 스냅 · Display P3 → sRGB 변환 |
| **개인정보** | 네트워크 통신 0 · 수집 데이터 없음 · 시스템 피커 무권한 선택 · 저장 시 추가 전용 권한만 요청 |

<br />

### 화면 미리보기

<p align="center">
  <img src="screenshots/01-main.jpg" width="19%" alt="기본 편집 화면" />
  <img src="screenshots/02-square.jpg" width="19%" alt="정방형 사진 매트" />
  <img src="screenshots/03-mat-detail.jpg" width="19%" alt="가로 사진과 매트 단면" />
  <img src="screenshots/04-advanced.jpg" width="19%" alt="고급 조절 시트" />
  <img src="screenshots/05-viewer.jpg" width="19%" alt="크게 보기 화이트 큐브" />
</p>

<br />

### 왜 만들었는가

> "크롭 확대는 이 사진앱에 없어. 사진가는 항상 그 전에 모든 크롭과 확대를 끝내고 저장하는 거야. 이건 그 위에 프레임만 씌우는 액자 앱인 거야. 현실에서도 액자 끼우기만 할 뿐이지 프린트된 사진을 갑자기 찢거나 그러진 않잖아."

기존 액자 앱들은 수백 개의 프레임 옵션으로 결정 피로를 만들고, 비율을 맞추기 위해 사진을 자릅니다. 표본은 **옵션 수가 아니라 출력 품질과 결정 속도**에 집중합니다.

- **사진을 자르지 않는다** — 크롭·팬·줌 경로 자체가 없습니다. 비율 선택(`4:5`, `1:1`, `3:4`, `9:16`, `원본`)은 사진을 자르라는 뜻이 아니라 어디에 올릴지 정하는 것이며, 남는 자리는 실제 액자처럼 여백이 채웁니다.
- **3탭 안에 결과가 나온다** — 사진 선택 → `없음 │ 여백 │ 매트` → 저장.
- **절제된 인터페이스** — 화면에는 비율 · 액자 · 여백 · 배경만 두고 나머지는 고급 시트에 접습니다. 마지막에 쓴 설정은 항상 그대로 기억합니다.

<br />

### 표본이 하는 일

**1. 전시 액자 그대로 — 여백 · 매트 · 테두리**<br />
실제 액자집처럼 사진 상자를 먼저 정한 뒤 매트를 안쪽으로 두릅니다. 순백 매트도 45° 베벨 컷의 그늘과 창 안(사진 위) 그림자만으로 입체감이 읽히며, 눈높이 맞춤은 사진 크기를 줄이지 않고 세로 여백만 황금비(`1 : 1.6`)로 나누어 시각 중심으로 올립니다.<br />
`4:5 · 1:1 · 3:4 · 9:16 · 원본` `없음 · 여백 · 매트` `눈높이 맞춤 1:1.6` `상하좌우 개별` `바깥 테두리 1~15`

**2. 48MP도 가볍게 — 네이티브 다운샘플 & 단일 렌더**<br />
원본을 통째로 메모리에 풀지 않고 iOS `ImageIO` · Android `ImageDecoder`가 필요한 픽셀 크기까지만 타일·DCT 단위로 디코드하며 EXIF 방향 정립, Display P3 → sRGB 색역 변환, 투명 알파 흰 바탕 평탄화를 한 번에 끝냅니다. 미리보기(GPU)와 저장(CPU)이 동일한 `SkPicture`를 소비하며, 정수 픽셀 스냅과 `Catmull-Rom` 리샘플링으로 번짐 없이 선명하게 출력합니다.<br />
`네이티브 디코더` `Display P3 → sRGB` `SkPicture 단일 경로` `정수 픽셀 스냅` `Catmull-Rom` `1440px · 원본`

**3. 사진작가의 연속 작업 흐름**<br />
한 번에 최대 20장을 필름스트립 트레이에 올려두고 좌우 쓸기로 넘기며 작업합니다. 선택 모드로 여러 장을 한꺼번에 저장하고, 되돌리기(`⌘Z` · `⇧⌘Z`)는 슬라이더 끌기 한 번을 한 단계로 묶습니다. 아이패드 가로 화면에서는 2단으로 나뉘고, 애플 실리콘 맥에서는 창에 끌어다 놓고 지정한 폴더에 파일로 바로 저장합니다.<br />
`필름스트립 20장` `선택 일괄 저장` `되돌리기 ⌘Z` `화이트 큐브 크게 보기` `iPad 2단 · Mac 끌어놓기`

<br />

### 출력 · 색 관리 스펙

| 구분 | 사양 |
| :--- | :--- |
| **출력 화질** | `1080px` (`q95`) · **`1440px`(기본, `q100`)** · **`원본`(`q100` · 최대 24MP 안전 상한)** |
| **출력 포맷** | JPEG (메타데이터 · GPS · EXIF 방향 태그 미포함, 픽셀 정립 상태) |
| **선명도 · 리샘플링** | 정수 픽셀 스냅으로 서브픽셀 번짐 제거 · `Catmull-Rom` 리샘플링 · 저배율 구간 밉맵 보간 |
| **중간 파일 분리** | 미리보기 = `2048px` JPEG(속도) · 저장/공유 = 필요 해상도 중간 파일(이중 손실 방지) |
| **색공간 계약** | 입력 Display P3 등 임베디드 프로파일 → **sRGB · 8비트 · 불투명**(알파는 흰 바탕 평탄화) |
| **메모리 전략** | 트레이 20장 중 `SkImage`는 현재 1장만 유지 · 인코딩 전 조기 `dispose()` · 시작 시 잔여 캐시 정리 |

<br />

### 아키텍처

<p align="center">
  <img src=".github/readme/architecture.svg" width="100%" alt="표본 단일 렌더 아키텍처" />
</p>

<br />

### 기술 스택

| 구분 | 기술 |
| :--- | :--- |
| **앱 프레임워크** | Expo · React Native · React 19 · TypeScript |
| **렌더링 엔진** | `@shopify/react-native-skia` (`PictureRecorder` · GPU `<Picture>` · CPU `Surface.Make`) |
| **네이티브 디코더** | Swift `ImageIO` (`CGImageSourceCreateThumbnailAtIndex`) · Kotlin `ImageDecoder` |
| **멀티 플랫폼** | iPhone · iPad (네 방향 · 가로 2단) · Apple Silicon Mac (Designed for iPad 브리지) · Android |

<br />

### 지원 및 정책

- **도움말 · 지원**: [SUPPORT.md](SUPPORT.md) · [GitHub Issues](https://github.com/dinggi5/pyobon/issues)
- **개인정보처리방침**: [PRIVACY.md](PRIVACY.md)
- **직접 문의**: [jeufilm2470@gmail.com](mailto:jeufilm2470@gmail.com) · 인스타그램 [@jeu_film](https://www.instagram.com/jeu_film/)

<sub>소스 코드는 비공개입니다.</sub>

<br />

<p align="center">
  <a href="https://apps.apple.com/kr/app/id6804689048"><img src="https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/ko-kr" alt="App Store에서 다운로드" height="44" /></a>&nbsp;
  <a href="SUPPORT.md"><img src=".github/readme/btn-web.svg" height="44" alt="도움말 · 지원" /></a>&nbsp;
  <img src=".github/readme/btn-android.svg" height="44" alt="Android 준비 중" />
</p>
