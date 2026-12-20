# 메디타운 정식 홈페이지 (정적 사이트 패키지)

`index.html` 하나와 `images/` 폴더만으로 동작하는 정적 홈페이지입니다. 서버·데이터베이스·외부 CDN 없이 어느 웹호스팅에나 그대로 올릴 수 있습니다.

## 파일 구성

```
index.html      메인 페이지 (HTML + CSS + JS 모두 포함)
images/         최적화된 사진 22장 (최대 1200px, JPEG 품질 85) + og-image.jpg
robots.txt      검색엔진 수집 허용
sitemap.xml     사이트맵
README.md       이 안내문
```

## 업로드 방법

- **Netlify (가장 간단)**: https://app.netlify.com/drop 에 이 폴더를 통째로 끌어다 놓으면 바로 주소가 생깁니다. 무료 플랜에서 Site settings → Domain management → Add custom domain 으로 `meditown.co.kr` 연결.
- **GitHub Pages**: 새 저장소에 이 폴더 내용을 올린 뒤 Settings → Pages → Branch `main` / root 선택 → Custom domain 에 `meditown.co.kr` 입력(저장소 루트에 `CNAME` 파일이 생깁니다).
- **Cafe24 / 가비아 / 기타 호스팅(FTP)**: `index.html`, `images/`, `robots.txt`, `sitemap.xml` 을 웹 루트(보통 `www` 또는 `public_html`)에 업로드.

## 도메인 연결 후 바꿔 주실 곳

1. `index.html` `<head>` 안의 `og:image`, `twitter:image`, JSON-LD `image` → `https://실제도메인/images/og-image.jpg` (현재는 상대경로라 대부분 동작하지만, 카카오톡·페이스북 링크 미리보기는 절대주소가 가장 안전합니다). `og:url` 도 함께 추가하면 좋습니다.
2. `robots.txt` 의 `Sitemap:` 주소와 `sitemap.xml` 의 `<loc>` 주소 → 실제 도메인.
3. HTTPS(SSL)는 대부분의 호스팅에서 무료로 켤 수 있습니다. 연결 후 `https://` 로 접속되는지 꼭 확인해 주세요.

## 연락처·사업자 정보가 바뀌면

`index.html` 에서 아래 문자열을 찾아 바꾸면 됩니다.

- 전화: `0507-1321-9054` (전화 링크는 `tel:0507-1321-9054`)
- 카카오톡 1:1 오픈채팅: `https://open.kakao.com/o/sPiHof2i`
- 사업자등록번호: `126-27-40198` / 의료기기판매업 신고: `제 2010-5540016-00022 호`
- 주소: `경기도 광주시 초월읍 산이리 13-21`

## 사진을 바꿀 때

`images/` 안의 파일명을 그대로 유지하고 새 사진으로 덮어쓰면 됩니다. 사진 크기는 폭 또는 높이 기준 최대 1200px, JPEG 품질 85 정도를 권장합니다.
