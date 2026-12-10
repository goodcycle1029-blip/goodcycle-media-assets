# goodcycle-media-assets

굳사이클 쇼핑몰에 새로 올리는 **상품 상세 이미지 · 홍보 에셋 전용** GitHub Pages 저장소.

- 공개 주소: `https://goodcycle1029-blip.github.io/goodcycle-media-assets/`
- 파일 주소 예: `https://goodcycle1029-blip.github.io/goodcycle-media-assets/detail/{상품코드}/01.jpg`

## 지킬 것

- **기존 이미지 URL 은 건드리지 않는다.** 이미 등록된 1,821건 등 기존 상세 이미지는 `goodcycle1029-blip.github.io` 에 그대로 두고, 앞으로 새로 만드는 에셋만 이 저장소에 올린다. (기존 URL 이 바뀌면 판매 중인 상품 상세가 깨진다.)
- 용량을 지킨다. GitHub 저장소는 1GB 를 넘기면 경고·제한이 걸리고, Pages 대역폭은 월 100GB 가 무료 한도다. 이미지는 올리기 전에 압축한다(긴 변 1200px 이하, JPEG 품질 80~85 또는 WebP).
- 경로를 규칙대로 둔다. `detail/{상품코드}/`, `promo/{캠페인}/`, `logo/` 처럼 폴더로 나누고 파일명은 영문·숫자로만 쓴다.
- 개인정보·내부 주소·API 키를 넣지 않는다. 이 저장소는 누구나 볼 수 있다.

## 지금 쓰는 경로 (2026-12-10 이전 완료)
```
detail/<상품코드>.jpg   ← 쿠팡 상세 이미지 자동 공개(publish_bridge.py). 지금은 평면 경로를 쓴다.
```
- 공개 주소: `https://goodcycle1029-blip.github.io/goodcycle-media-assets/detail/<상품코드>.jpg`
- 옛 저장소(`goodcycle1029-blip.github.io/detail/<상품코드>.jpg`)의 이미지는 **그대로 둔다**(기존 상세 URL 유지).

## 폴더 (예정)

```
detail/    새 상품 상세 이미지
promo/     홍보용 배너 · 릴스 커버 · 쇼츠 이미지
logo/      브랜드 로고 · 아이콘
```
