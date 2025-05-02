# 1. MQTT란? 📖
* MQTT(Message Queuing Telemetry Transport)는 경량 메시지 전송 프로토콜이다
* 제한된 대역폭, 저전력, 고지연 환경에서도 안정적으로 통신할 수 있도록 설계된 프로토콜이다.
* 주로 사물인터넷(IoT) 환경에서 사용된다.
## 1.1 MQTT 주요 특징 📚
* **발행/구독(Publish/Subscribe) 방식**
  * 데이터를 보내는 쪽과 받는 쪽이 직접 연결되지 않고, 브로커를 통해 중개한다.
  * 브로커는 데이터를 받아 구독자에게 전달한다.
* **경량 프로토콜**
  * 헤더가 작고 통신 부하가 적어, 센서나 모바일 기기처럼 리소스가 적은 장치에 적합하다.
* **QoS(Quality of Service)**
  * 메시지 전달 품질을 3단계로 설정 가능
     > 0: 한 번만 전달, 보장 없음
     > 1: 최소 한 번 전달
     > 2: 정확히 한 번 전달
* **지속 연결**
  * 연결이 끊기지 않도록 주기적으로 메시지를 보내 상태를 유지
* **저전력 소비**
## 1.2. MQTT 통신 구조 ⚙️
* **Publisher**: 특정 토픽에 메시지를 발행
* **Broker**: 메시지를 수신하고, 구독자에게 전달
* **Subscrriber**: 관심 있는 토픽을 구독하고 메시지를 받음
![image](https://github.com/user-attachments/assets/e85efd0d-2196-4798-992b-6ebf98ff74d2)

## 1.3. MQTT 주요 용어 📝
* **Client** | MQTT 통신에 참여하는 장치 또는 프로그램
* **Broker** | 클라이언트 간 메시지 중계 서버
* **Publish** | 토픽에 메시지를 보내는 행위
* **Subscribe** | 특정 토픽에 대해 메시지를 받겠다고 등록하는 행위
* **Topic** | 메시지를 주고받는 가상의 채널 경로
* **Payload** | 실제로 전송되는 데이터 내용
* **QoS(Quality of Service)** | 메시지 전송의 신뢰성 수준 설정 (0, 1, 2 레벨)
## 1.4. MQTT 주요 사용 사례 ⚙️
* 스마트 홈 (예: 조명, 온도 제어)
* 스마트 팩토리 (IoT 기반 생산 라인 모니터링)
* 자동차(텔레매틱스, 차량 상태 모니터링)
* 헬스케어 (웨어러블 기기 데이터 전송)
* 에너지 관리 (스마트 미터링)
* 농업 (스마트 팜, 원격 관개 시스템)
# 2. HTTP란? 📖
* HTTP(HyperText Transfer Protocol)는 웹에서 데이터를 주고받기 위한 통신 규약 프로토콜이다. 
* 우리가 웹사이트를 볼 때 브라우저와 서버가 정보를 주고받는 방식이 바로 HTTP이다.
## 2.1. HTTP 핵심 특징 📚
* 클라이언트-서버 구조
  * 클라이언트: 웹 브라우저 같은 사용자 프로그램
  * 서버: 웹 페이지, 이미지, 데이터 등을 제공
  * 클라이언트가 요청, 서버가 응답
* 비연결성
  * 한 번 요청하고 응답이 끝나면 연결이 종료된다.
  * 매 요청마다 새로 연결됨
* 무상태성
  * 서버는 이전 요청 정보를 기억하지 않는다.
  * 로그인 정보 유지 등은 쿠키, 세션으로 처리한다.
# 3. 초음파 센서를 이용한 거리 측정 실습 🔧
## 3.1. 회로 연결
![image](https://github.com/user-attachments/assets/0291b0c3-75ef-493b-a916-5892eb9a6d82)

## 3.2. 실행 코드 📃
![image](https://github.com/user-attachments/assets/ae68b4e9-f18c-44c6-8376-dc5fb1729737)
## 3.3. 실습 결과 🎥

https://github.com/user-attachments/assets/0a1e3d2b-fc9c-49fe-9bc2-c9bc1b66ab67

# 4. 초음파 센서 값 Publish 실습 🔧
## 4.1. 실행 코드 📃
* 📌**주의! 라이브러리 PubSubclient by Nick O'Leary 설치를 먼저 해야함!**

![image](https://github.com/user-attachments/assets/6c3ad358-682c-4f14-825b-51762fe0abf7)
![image](https://github.com/user-attachments/assets/a1c4890c-acce-41fc-a6c1-090d00d2a15d)
![image](https://github.com/user-attachments/assets/22bb2c2c-c059-4a71-9904-8bead99235aa)
## 4.2. 실습 결과 🎥
![image](https://github.com/user-attachments/assets/48ddf809-b43c-4c4a-a2ad-7f0d1c9b7028)
![image](https://github.com/user-attachments/assets/9b91b060-12b6-44c8-b681-224b2115cfda)

https://github.com/user-attachments/assets/ceca6c70-eda4-44c0-bd8c-6ecad0b3c87c

# 5. 능동 부저 제어 실습 🔧
## 5.1. 회로 연결
![image](https://github.com/user-attachments/assets/9f6cc9ac-121f-41b3-9fd2-923aeb2e5fa4)
## 5.2. 실행 코드 📃
![image](https://github.com/user-attachments/assets/acf9cb43-c9a2-427d-ab18-ef431bd89a8a)
## 5.3. 실습 결과 🎥

https://github.com/user-attachments/assets/321a76b6-f294-4e46-9ad3-60c345209e8e

* 📌**소리 필수!** 

# 6. 능동 부저 Subscriber 실습 🔧
## 6.1. 실행 코드 📃
![image](https://github.com/user-attachments/assets/2f017daa-8153-4093-a54a-fa304ed97f56)
![image](https://github.com/user-attachments/assets/8eacc7fd-e771-4704-80d7-2e59c45f0b04)
## 6.2. 실습 결과 🎥
![image](https://github.com/user-attachments/assets/acad7c25-6abf-497b-be49-2cf9da3b26c1)
![image](https://github.com/user-attachments/assets/b1ddddd0-b651-4851-a34b-479346456650)

https://github.com/user-attachments/assets/96a2f806-2aa3-4254-a1e0-e20602228448

* 📌**소리 필수!**

# 7. 오류 및 해결법 📌
* 코드들 실행 할 때 SSID와 비밀번호 꼭 입력하고 하기!
* MQTT Connection 화면에서 연결이 안된다면 Host를 'test.mosquitto.org'로 바꿔서 해보면 될 것이다.
* 초음파 센서 Publish 실습 할 때 MQTT를 실행하고 Explorer 화면에서 검색에다가 꼭 'user1/esp32/ultra'를 입력해야 결과를 확인 할 수 있다.
* 능동 부저 Subscriber 실습 할 때 MQTT를 실행하고 Topic 칸에 'user1/esp32/ultra' 라고 쓰여있을 것이다. 뒤에 ultra만 buzzer로 바꿔주면 된다.
