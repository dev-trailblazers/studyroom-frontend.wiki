## Commit Convention
- feat : 기능 구현, 수정, 
- fix : 오류 해결
- docs : README 파일, 기본 세팅, 설치 등
- styles : CSS 스타일 수정 및 추가 등등
- refactor : 리팩토링 
<br>

## Naming Convention
 - Camel case : 변수명, 함수명
 - Snake case : 클래스명
<br>

## Code Convention
- 함수 관련 코드 <br>
  1. 이벤트 관련 함수는 handle ~ / 버튼 이벤트에 대한 함수는 on ~
  2. 일반 함수 : 동사 + ~ EX) CreateEmail
  3. 함수 작성시 기능에 대한 간단한 소개 주석 달기
  4. 화살표 함수 사용
  5. 이벤트 함수 inline 작성 금지 밖으로 빼서 작성

- 코드 스타일
  1. useNavigate와 useParams와 같은 것들은 첫 번째, useState는 두 번째, useEffect는 세 번째
  2. 초기값 전역으로 선언하여 상태 관리 하기 (state 선언할때 초기값 선언 X)
  3. 템플릿 문자열 사용시 -> ` ` 백 쿼트 사용
  4. 조건문 사용시 NULL 값 비교 시 ! 연산자 사용 및 else 는 지양하도록
  5. 콜백함수에서 반환시 return은 1개만
  6. 반복문: forEach, Map 사용
  7. 객체 순환: Object.keys(object).forEach(...) 형식으로 사용
  8. 삼항 연산자 사용시 참 값만 필요한 경우 && 연산자 사용
  9. ?? : nullish 병합 연산자 -> const a = b ?? '';
  10. 옵셔널 체이닝 필수 ! 
  11. 숫자 변환시 Number() 혹은 + 연산자 사용
  12. 변수명, 함수명 등 명칭 네이밍 할때 동사가 제일 앞에 오도록 EX) isCheckEmail
  13. 디버깅시 남겨놨던 콘솔은 커밋 전에 모두 지우기!
  14. 네이밍시 최대한 full name으로 작성
  15. css 클래스명 최대한 쉽게 알아서 작성
  16. 상수는 SNAKE_CASE 사용 (무조건 대문자) EX) PI = 3.14;