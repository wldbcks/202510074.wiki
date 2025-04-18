# 1. IP란? 📖
* IP(Internet Protocol) 주소는 네트워크 상에서 장치를 식별하기 위한 고유한 주소이다.
* 인터넷 및 내부 네트워크 통신에서 필수적인 요소이다.
* IPv4, IPv6 두 가지 형태로 존재한다.
## 1.1. IP 주소의 종류 📚
* 공인 IP 주소
  * 인터넷 서비스 제공업체(ISP)가 부여하는 주소로, 전 세계적으로 고유합니다.
  * 인터넷 상에서 데이터를 주고받기 위해 사용됩니다.
* 사설 IP 주소
  * 가정이나 회사 등 특정 네트워크 내부에서 사용하는 주소로, 외부에서는 접근할 수 없습니다.
## 1.2. IP 주소의 용도 📚
* 사용자 또는 장비 식별
* 보안 및 접근 제어 (방화벽, 접근 제어 목록 등)
* 데이터 패킷 전송 시 출발지 및 목적지 정보 제공
* 위치 기반 서비스 (GeoIP 정보 등)
## 1.3. 보안 이슈 ⚙️
* IP 스푸핑 (IP변조)
* DDoS 공격 시 IP를 기반으로 공격 대상 선정
* 프라이버시 침해 가능성 (IP 추적을 통한 위치 파악)
## 1.4. 결론 📃
* IP 주소는 현대 인터넷 환경의 핵심 인프라로, 정확한 이해와 관리가 필요하다.
* 보안과 개인정보 보호 측면에서 IP의 활용은 신중히 고려되어야 한다.
# 2. DHT11 온/습도 센서 제어 실습 🔧
## 2.1. 회로 연결
![image](https://github.com/user-attachments/assets/75d81c83-77f0-4f5f-8f7c-ffd816a50967)

## 2.2. 실행 코드 📄
![image](https://github.com/user-attachments/assets/b3506f3b-cba2-4dcb-bae2-3b78014fce84)

## 2.3. 실행 결과 🎥

https://github.com/user-attachments/assets/209b06c7-0f91-48d4-bfd8-c1e4c4da04c9

# 3. DHT11 온/습도 제어 실습 (Text Mode) 🔧
## 3.2. 실행 코드 📄
![image](https://github.com/user-attachments/assets/e9229050-3e45-4bd2-95bc-3a30034230db)
![image](https://github.com/user-attachments/assets/3cb2b8aa-0194-4865-b5c2-0a819bc02509)

## 3.3. 실행 결과 🎥

https://github.com/user-attachments/assets/62da9f24-4b7f-49f3-88d0-431f3f74ca7c



# 4. DHT11 온/습도 제어 실습 (HTML Mode) 🔧
## 4.1. 실행 코드 📄
![image](https://github.com/user-attachments/assets/625914d9-b235-4ae4-955d-3a7821a3c502)
![image](https://github.com/user-attachments/assets/48c48371-71fc-4c21-b68b-14e9f391f079)
![image](https://github.com/user-attachments/assets/d5ab67f0-7fdc-4a4c-b097-be5779a27a7f)
![image](https://github.com/user-attachments/assets/3f1e9aa9-373b-42aa-a786-1541bc9dd745)
## 4.2. 실행 결과 🎥

https://github.com/user-attachments/assets/51ae09f3-70ac-4aac-8618-9cd64d94f842

# 5. 서버 외부 접속 🌐
1. ngrok 다운로드 https://ngrok.com/downloads/windows
2. Your Authtoken 에서 Authtoken 복사
![image](https://github.com/user-attachments/assets/f34ef635-636c-4495-93e6-78978e08af6e)
3. 명령 프롬프트창 띄워서 인증키 값 저장하기
## 5.1. 실행 결과 🎥
![image](https://github.com/user-attachments/assets/983c4e6f-07e7-472a-abe7-2ba72314a373)

# 6. 오류 및 해결법 📌
* ngrok를 실행하고 인증키를 써도 에러가 뜬다면 해외결제가 가능한 카드로 ngrok 사이트에서 카드정보를 등록해야한다.
* 시리얼 모니터에서 주소가 안뜬다면 핫스팟 연결을 끊고 집 와이파이로 연결했다가 다시 핫스팟으로 연결해서 실행하면 나올수도 있다.
  * 아니면 ESP보드에 EN버튼을 한번 누르면 나올수도 있다.
* ngrok를 실행하고 주소를 입력했는데 페이지가 안나오면 tcp://를  http://로 바꿔서 해보면 될 수도 있다.


