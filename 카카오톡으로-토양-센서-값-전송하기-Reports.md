# 1. OAuth란? 📖
* OAuth는 인터넷 사용자들이 비밀번호를 제공하지 않고도 다른 웹사이트나 애플리케이션에 자신들의 정보에 접근하도록 허용할 수 있게 해주는 인증 프로토콜이다.
## 1.1. OAuth 주요 개념 📖
* Resource Owner: 리소스의 주인
* Client: 리소스에 접근하려는 앱
* Resource Server: 보호된 리소스를 가지고 있는 서버
* Authorization Server: 인증을 처리하고 토큰을 발급하는 서버
## 1.2. OAuth 작동 흐름 📚
* 1. 사용자가 "Google 계정으로 로그인" 클릭
* 2. 사용자 -> Google 로그인 -> 권한 부여
* 3. Google -> Client에게 Access Token 제공
* 4. Client는 이 토큰을 가지고 Google API 서버에 사용자 정보를 요청
* 5. Google는 토큰이 유효하면 정보를 제공
## 1.3. 장점 👍 
* 비밀번호 공유 필요 없음
* 세분화된 접근 권한 (scope 설정 가능)
* 토큰 만료/갱신 가능
# 2. 카카오톡으로 토양 센서 값 보내는 실습 🔧
## 2.1. 회로 연결 ⚙️
![image](https://github.com/user-attachments/assets/262ec9ab-fad5-481c-adbe-b62f1d69aae7)
## 2.2. 준비 과정 📝
* 1. 카카오톡 개발자 사이트 가입하기  [카카오톡 개발자 사이트](https://developers.kakao.com/)
  * 로그인을 한 뒤 내 애플리케이션 -> 애플리케이션 추가하기
* 2. 추가를 성공하면 앱 설정에 들어갈 수 있다. 설정에서 앱 키 항목을 누르면 Rest API를 확인할 수 있다.
![image](https://github.com/user-attachments/assets/5a281684-6536-47cd-8148-ee38ee1708c3)
* 3. 플랫폼을 클릭하여 Web 플랫폼을 http://localhost 로 등록을 한다.
* 4. 카카오 로그인을 항목을 누르고 활성화 설정을 ON으로 바꿔준다
![image](https://github.com/user-attachments/assets/611fe647-685b-43f3-9942-629fefaf9e84)
* 5. 그 바로 아래로 내리면 Redirect URI 등록하는게 있다. https://example.com/oauth로 등록을 해준다.
* 6. 동의 항목으로 넘어가서 아래로 내려 접근 권한에서 카카오톡 메시지 전송을 동의해준다.
![image](https://github.com/user-attachments/assets/96398766-5842-4c8a-8e39-f9522717e6db)
* 7. 이제 AUTHORIZE CODE를 받아야 하기 때문에 "https://kauth.kakao.com/oauth/authorize?response_type=code&client_id=RESI+API키값&redirect_uri=Redirect URI"
를 접속하면 CODE를 받을 수 있을 것 이다.
* 8. 받았으면 cmd 창으로 들어가서  curl -v -X POST "https://kauth.kakao.com/oauth/token" -H "Content-Type: 
application/x-www-form-urlencoded" -d "grant_type=authorization_code" -d 
"client_id=${REST_API_KEY}" --data-urlencode "redirect_uri=${REDIRECT_URI}" -d 
"code=${AUTHORIZE_CODE}"를 입력하고 실행하면 Access 토큰과 Refresh 토큰 둘 다 받을 수 있을 것이다.
## 2.3. 실행 코드 📜
![image](https://github.com/user-attachments/assets/0fca2e78-76cd-47e3-bf99-46b2938ca91c)
![image](https://github.com/user-attachments/assets/0b93f468-b916-4d9d-8e45-bb01624e04e8)
![image](https://github.com/user-attachments/assets/a2a20e95-df45-4ae8-befc-d61cc52f5e25)
![image](https://github.com/user-attachments/assets/9c284315-051c-4f4a-814f-43f252a0cba8)
## 2.4. 실행 결과 🎥
![image](https://github.com/user-attachments/assets/c4c4dc45-03b7-46e6-8e4d-91737a43726f)



