# 나트랑 가족여행 (2027.2.8 – 2.12, 9명)

가족이 함께 보고 고치는 여행 일정 웹앱이에요. GitHub Pages에 올리고 Firebase에 저장해요.

- 날짜별 일정, 예약 체크, 숙소 길찾기(구글맵 도보), 관광지 소개·지도 링크
- 베트남 여행 필수 정보 (자주 쓰는 베트남어, 예절, 돈·팁, 안전, 긴급 연락처)
- 함께 쓴 비용: 일정과 연결, 날짜·분류별 합계, 1인당 금액, 정산(누가 누구에게 얼마)
- 가족 연락처·객실표, 준비물 체크(체크는 각자 휴대폰에 저장)

## 처음 한 번 설정하기

### 1. Firebase
1. [Firebase 콘솔](https://console.firebase.google.com)에서 프로젝트를 열어요.
2. **Authentication > 로그인 방법**에서 **익명(Anonymous)** 을 사용 설정해요.
3. **Firestore Database**를 만들어요(위치는 `asia-northeast3` 서울 추천, 프로덕션 모드).
4. Firestore **규칙** 탭에 이 저장소의 `firestore.rules` 내용을 붙여넣고 **게시**해요.
5. **프로젝트 설정 > 내 앱**에서 웹 앱을 추가하고, 나오는 `firebaseConfig` 값을 `firebase-config.js`에 붙여넣어요.
6. **Authentication > 설정 > 승인된 도메인**에 `ssalbboo-dotcom.github.io` 를 추가해요.

### 2. GitHub Pages
1. `index.html`, `firebase-config.js` 를 저장소에 올려요.
2. 저장소 **Settings > Pages**에서 Branch를 `main`, 폴더를 `/ (root)`로 두고 저장해요.
3. 1~2분 뒤 `https://ssalbboo-dotcom.github.io/trip-nhatrang/` 이 열려요.

### 3. 가족과 함께 쓰기
- 사이트 주소 하나로 모든 가족이 같은 일정을 보고 고쳐요. **가족에게 보낼 주소 복사**를 눌러 카톡방에 보내면 돼요.
- 주소를 아는 사람은 누구나 볼 수 있으니 민감한 정보는 넣지 마세요.
- 예전 `?trip=` 링크로 열면, 그 공간의 내용이 공용 공간이 비어 있을 때 한 번 옮겨져요.

## 알아두기
- 무료 요금제(Spark)로 충분해요.
- 한 번 연 휴대폰은 인터넷이 끊겨도 마지막 내용을 보여주고, 다시 연결되면 고친 내용을 올려요.
- 환율, 팁 금액 같은 정보는 대략적인 기준이에요. 출발 전 확인하세요.
