# 1. ESP32 Wi-Fi 모드란?
* ESP32는 강력한 Wi-Fi 기능을 내장하고 있어서, 무선 네트워크에 연결하거나 자체적으로 Wi-Fi 네트워크를 생성할 수 있다.
* 크게 두 가지 모드가 있다.
  * STA(Station) 모드
  * AP(Access Point) 모드
# 2. STA 모드 개념
* STA 모드는 ESP32가 Wi-Fi 클라이언트로 동작하는 모드다.
* 스마트폰이나 노트북처럼 ESP32가 Wi-Fi 라우터에 접속해서 인터넷이나 네트워크 기능을 사용하는 상태이다.
* 또 집이나 회사의 기존 Wi-Fi 공유기에 연결된다.
## 2.1. STA 모드 특징
* ESP32는 와이파이 공유기에 접속해서 IP 주소를 할당받는다.
* 다른 기기나 서버와 데이터 송수신 가능하다.
* 일반 스마트폰이나 노트북처럼 기존 Wi-Fi 네트워크에 접속한다.
## 2.2. STA 모드 사용 예시
* 집안 Wi-Fi에 연결한 후, 웹 브라우저로 ESP32 IP 접속
* 센서값 확인용 웹서버, LED 원격제어 등
## 2.3. STA 모드 장점
* 클라우드와 연동 가능
* 외부 서버와 실시간 통신 가능
* 다른 장치와 동일한 네트워크 존재
# 3. AP 모드 개념
* AP 모드는 ESP32가 와이파이 공유기처럼 직접 Wi-Fi 신호를 생성하는 모드다.
* 기존 유선 인터넷을 무선으로 확장해주는 역할을 한다.
* 스마트폰, 태블릿 등 다른 기기가 ESP32에 직접 연결한다.
## 3.1. AP 모드 특징
* 유선 인터넷을 무선으로 전환
  * LAN 케이플을 이용해 인터넷 신호를 받아서 무선으로 뿌려줌
* SSID 및 보안 설정 가능
* 속도 손실 없음
  * 무선 확장기보다 안정적이고 속도 손실이 거의 없음
* 연결된 장치는 ESP32에서 제공하는 페이지/서비스에 접근 가능
## 3.2. AP 모드 사용 예시
* 캠핑장, 농장, 전기시설 등 Wi-Fi 없는 외부 환경에서 ESP32 직접 제어
* 앱이나 브라우저에서 직접 ESP32에 접속 (인터넷 불필요)
## 3.3. AP 모드 장점
* 속도 저하 없다.
* 안정적인 연결 품질
* 간단한 구성
  * 별도의 IP관리나 라우팅 설정 없이도 쉽게 무선 환경 구축 가능하다.
# 4. 웹서버 구축 실습
## 4.1. 실행 코드
![image](https://github.com/user-attachments/assets/cec5d90c-8e5c-428c-b356-927eb827be17)

## 4.2. 결과

https://github.com/user-attachments/assets/269b3b39-9abd-4029-b21a-64f400541ebb

# 5. 내장 LED를 제어하는 웹서버 실습
## 5.1. 실행 코드
![image](https://github.com/user-attachments/assets/2ca0e8cd-a6c2-49f6-b6bd-73e86358e5b0)
![image](https://github.com/user-attachments/assets/3c393bff-4012-4dbb-8ee3-eafe7d326dbe)
![image](https://github.com/user-attachments/assets/75d7288a-6848-44af-a55d-150b4857e12b)

## 5.2. 결과

https://github.com/user-attachments/assets/bf0f79f7-1f89-4a7f-9a7c-3ede380f785b
