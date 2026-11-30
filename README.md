# 안면 대칭 비교 (Vercel 정적 사이트)

정면 사진을 넣으면 얼굴 정중선 기준으로 **왼쪽 얼굴 대칭(L–L)**, **오른쪽 얼굴 대칭(R–R)** 사진을 만들어 비교합니다.

- 얼굴 인식: MediaPipe Face Landmarker (브라우저에서 실행, 사진은 서버로 전송되지 않음)
- 정중선: 이마~코끝 정중 랜드마크 + 내·외안각 중점으로 최소제곱 직선 추정 (입은 마비 시 편위되므로 제외)
- 정중선 위치/각도 수동 미세조정, 거울모드(좌우반전) 사진 보정
- 눈썹·동공·외안각·입꼬리 높이차, 안검열 높이, 정중선–입꼬리 거리 추정치 (동공간 거리 63 mm 가정)
- 결과 PNG 저장 (날짜 표기)

## Vercel 배포

빌드 과정이 없는 정적 파일이라 설정 없이 바로 올라갑니다.

**방법 1 – GitHub 연동 (추천)**
1. 이 폴더(`index.html`, `README.md`)를 GitHub 저장소에 올립니다.
2. vercel.com → Add New → Project → 저장소 선택
3. Framework Preset: **Other**, Build Command 비움 → Deploy

**방법 2 – CLI**
```bash
npm i -g vercel
cd face-symmetry
vercel        # 미리보기 배포
vercel --prod # 운영 배포
```

## 로컬 테스트
```bash
npx serve .
```
(카메라 촬영 버튼은 https 또는 localhost에서만 동작합니다. Vercel은 기본 https입니다.)
