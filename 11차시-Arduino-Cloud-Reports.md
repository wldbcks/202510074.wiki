# 1. Arduino Cloud란? 📖
* Arduino Cloud는 Arduino에서 제공하는 클라우드 기반 IoT 플랫폼이다
* 인터넷을 통해 아두이노 보드의 원격제어, 데이터 모니터링, 자동화 등을 쉽게 구현할 수 있게 해준다.
## 1.1. 주요 기능 📚
* IoT 기기 연결
  * Arduino, ESP32, ESP8266 같은 보드를 인터넷에 연결하고 관리할 수 있다.
* 데이터 시각화
  * 센서 데이터(온도, 습도 등)를 실시간으로 그래프나 대시보드로 확인할 수 있다.
* 자동화 및 제어
  * 특정 조건이 충족되면 자동으로 작동하는 규칙을 설정할 수 있다.
* 코드 자동 생성 및 OTA 업로드
  * 웹에서 간단하게 코드를 작성하고, 보드에 무선으로 업로드할 수 있다.
* 웹 대시보드 및 모바일 앱 지원
  * 스마트폰이나 PC에서 원격으로 장치 제어 및 모니터링이 가능하다.
## 1.2. 장점 👍 
* 쉬운 사용성과 직관적인 인터페이스
  * 자동 코드 생성, 드래그앤드롭 방식 대시보드로 초보자도 쉽게 IoT 프로젝트 가능
* 원격 제어 및 모니터링
  * PC나 스마트폰으로 언제 어디서나 장치 상태 확인 및 제어 가능
* 다양한 보드 지원
* 클라우드 데이터 저장 및 시각화
  * 센서 데이터의 저장 및 그래프 기반 시각화, 데이터 분석 용이
# 2.Arduino Cloud를 활용한 실습 🔧
## 2.1. 회로 연결 ⚙️
![image](https://github.com/user-attachments/assets/f49cbc94-7a3b-40bc-aced-4fcf376efc11)
## 2.2. 실습 준비 🗃️
1.[Arduino Cloud Page](https://cloud.arduino.cc/)에 접속하여 회원가입 및 로그인


2.Thing tab에서“CREATE THING” 버튼을 클릭한다.


3.ADD 버튼을 눌러 아래 사진과 같이 생성한다.

![image](https://github.com/user-attachments/assets/3f410aea-a52c-43db-b63f-787437dc4aa0)
![image](https://github.com/user-attachments/assets/c5e0efb0-47d4-4ccd-9db3-81abb3321844)


4. “Associated Device” 섹션에서 “Select Device” 버튼을 클릭한다.


![image](https://github.com/user-attachments/assets/bcf5372f-e778-4cb5-bec3-93dee075803d)


5. “SET UP NEW DEVICE”를 선택한 뒤, “Set up a 3rd Party device”를 클릭한다.


![image](https://github.com/user-attachments/assets/fa509ffb-5bdf-4ef0-b75c-6ec3b2f60ba6)


6. 장치 보드와 이름을 설정 해준 뒤 “Device ID”와“Security Key”를 받게된다. “Security Key”는 그 화면에서만 볼 수 있으니 반드시 메모를 해두자.


7. Network” 섹션에서 “Configure”버튼을 클릭한다.


![image](https://github.com/user-attachments/assets/a811a46d-6fd3-49b1-a8b3-4ee2aad5ea58)


8. 네트워크 이름과  네트워크 암호 및 “Security Key”를 입력한다.


9. "Sketch" 탭에서 자동으로 생성된 스케치 파일을 볼 수 있을 것 이다.


## 2.3. 실습 코드 📜
![image](https://github.com/user-attachments/assets/a655ce36-3509-437f-84ab-0f8aa38c3b0a)
![image](https://github.com/user-attachments/assets/1b2194b0-230c-4965-92df-5f6ec18b0f44)

## 2.4. 실행 결과 🎥

https://github.com/user-attachments/assets/0faee6f8-995f-48dd-bfe9-f4a468434efb

# 3. 오류 및 해결법 📌

* 이번 실습에 받은 코드는 Arduino 앱 말고 Arduino Cloud "Sketch" 화면에서 코드를 실행해야 정상적으로 작동된다.
* 네트워크 처음 설정할 때 혹시나 모르니 본인이 연결중인 와이파이 이름이랑 패스워드를 입력하도록 하자.
* 스케치에 업로드 하기 전에** Arduino Cloud Agent** 다운로드가 필수이니 꼭 확인하자.

