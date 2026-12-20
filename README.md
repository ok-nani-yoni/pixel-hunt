# 픽셀 사냥터

모바일 세로 화면용 픽셀 필터 로우폴리 3D 쿼터뷰 액션 RPG 프로토타입이에요.

- 단일 `index.html`, Three.js 0.160.0 (jsDelivr CDN)
- 저해상도(세로 폰 약 195px 폭)로 그린 뒤 NearestFilter로 확대해 도트처럼 보여요
- 조작: 화면 아무 데나 드래그(플로팅 조이스틱), PC는 WASD · 방향키
- 모델은 `MODEL_FACTORY`로 분리되어 있어 `.glb` 모델로 바꾸기 쉬워요 (`fromGLTF`)
