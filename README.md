# 진주 한바퀴 - 정적 웹 버전

Node.js나 별도 서버 없이 GitHub Pages로 공개할 수 있는 간단한 웹 프로토타입입니다.

## 포함 기능
- 진주시 관광지 168개 목록
- 관광지 이름/주소 검색
- 분류 필터
- OpenStreetMap 지도
- 선택한 관광지 주소를 지도 좌표로 검색
- 외부 지도 길찾기 링크

## GitHub Pages 배포
1. 이 폴더 안의 `index.html`, `data` 폴더, `README.md`를 GitHub 저장소 최상위에 업로드합니다.
2. 저장소의 Settings → Pages로 이동합니다.
3. Build and deployment에서 Deploy from a branch를 선택합니다.
4. Branch는 `main`, 폴더는 `/ (root)`로 설정하고 Save를 누릅니다.
5. 잠시 기다리면 GitHub Pages 주소가 생성됩니다.

## 주의
- 관광지 데이터는 2021년 수집 자료이므로 방문 전 운영정보를 확인해야 합니다.
- 지도 타일과 주소 검색은 인터넷 연결이 필요합니다.
- 이 정적 버전에는 공공데이터 API 인증키를 넣지 않았습니다. 브라우저 코드에 비밀키를 공개하지 않기 위해 버스 실시간 정보와 교통 API는 아직 연결하지 않았습니다.
GitHub Pages 배포 갱신
