# 1. Firebase란? 📖
* irebase는 Google이 제공하는 모바일 및 웹 애플리케이션 개발 플랫폼입니다.
* 서버 없이 빠르게 앱을 개발하고, 사용자 데이터를 저장·분석하며, 실시간으로 기능을 확장할 수 있습니다.
## 1.1. Firebase 특징 📄
* 실시간 데이터 처리 
  * Realtime Database 또는 Cloud Firestore를 이용해 여러 사용자가 동시에 데이터를 주고받을 수 있음
* 확장성 있는 클라우드 기반
  * Google Cloud 기반으로 작동하므로 사용량이 증가해도 자동으로 확장 가능
* 통합된 개발 도구 제공
  * Crashlytics: 실시간 오류 리포팅
  * Performance Monitoring: 앱 성능 분석
  * Analytics: 사용자 행동 추적
* 플랫폼 간 호환성
  * Android, iOS, 웹 앱 모두 지원
## 1.2. Firebase 장점 📚
* 서버리스(Serverless) 아키텍처 가능
* 빠른 개발 속도
* Google Cloud와 통합 용이
* 실시간 기능 제공
* 다양한 라이브러리 및 SDK 제공
# 2. NTP란? 📖
* NTP(Network Time Protocol)는 네트워크를 통해 컴퓨터 시스템의 시계를 정확하게 동기화 하기 위한 통신 프로토콜이다.
## 2.1. NTP 주요 특징 📄
* 정확한 시간 동기화
  * 인터넷 또는 로컬 네트워크 상의 타임 서버와 연결하여 시스템 시간을 자동으로 맞춤
* UDP 포트 123 사용
  * NTP는 가볍고 빠른 전송을 위해 UDP 프로토콜의 123번 포트를 사용
* 고정밀 및 오차 보정
  * 밀리초(ms) 또는 마이크로초 단위까지 정밀한 동기화 가능
## 2.2. NTP 원리 📄
* ESP32와 같은 디바이스가 인터넷상의 NTP 서버에 현재 시간을 요청
* 서버는 응답으로 정확한 UTC 시간을 전송
* ESP32는 이를 수신하여 내부 시간을 보정
## 2.3. 사용 예시 📚
* 서버 클러스터 간 동기화
* 로그 기록 시간 정렬
* 은행, 통신, 산업 시스템에서 정확한 시간 필요 시
# 3. 조도 센서란? 📖
* 조도 센서는 주변의 빛의 세기를 감지하여 디지털 또는 아날로그 신호로 변환하는 센서입니다.
## 3.1. 조도 센서 기본 원리
* 빛에 반응하는 광소자를 사용
* 감지된 빛의 양에 따라 전압이나 전류가 변하고, 이를 통해 조도값을 알림
## 3.2. 조도 센서 종류 📚
* **CDS 셀 (광저항)** : 저렴하고 단순, 정확도 낮음 
* **Photodiode **: 응답속도 빠름, 정밀한 측정  
* **TSL2561 / BH1750 **: 디지털 출력, 고정밀 
* **APDS-9960** : 조도 외 제스처 인식 지원  
## 3.3. 조도 센서 장점 👍 
* 작고 저전력이다.
* 다양한 플랫폼과 연동 가능
* 실시간 환경 인식에 적합하다.
# 4. Firebase를 이용하여 ESP32 내장 LED 키고 끄기 실습 🔧
## 4.1. 회로 연결 
![image](https://github.com/user-attachments/assets/49301678-2c70-4562-9c43-6c6492f74c31)
## 4.2. 실행 코드 📃
![image](https://github.com/user-attachments/assets/95422ab4-54e7-4481-9c25-bfee6e56ac00)
![image](https://github.com/user-attachments/assets/95ccb498-5d47-41a3-98b6-91ba10d943cd)
![image](https://github.com/user-attachments/assets/38fc48d1-ffc7-47ab-8abe-b63944a9f89c)
## 4.3. 실행 결과 🎥

https://github.com/user-attachments/assets/9b71b34a-bbd4-4d63-ae7e-d96fc3e7d90a


# 5. 조도 센서로 인한 값의 변화를 시리얼 모니터로 확인하는 실습 🔧
## 5.1. 실행 코드 📃
![image](https://github.com/user-attachments/assets/8cc3e30b-1299-4bee-950e-bae945467a38)
## 5.2. 실행 결과 🎥

https://github.com/user-attachments/assets/66a0a386-f5a2-4744-b820-64f7331db333

# 6. ESP32의 타임스탬프를 사용하여 Firebase 실시간 데이터베이스에 데이터 로깅하는 실습 🔧
## 6.1. 실행 코드 📃
![image](https://github.com/user-attachments/assets/bd89a320-45ca-4b87-84f9-80501962a797)
![image](https://github.com/user-attachments/assets/3f9264c7-371b-49aa-bf90-cbb2578cafdf)
![image](https://github.com/user-attachments/assets/4ae17ee4-5813-423c-9828-d5ff21ed2982)
## 6.2. 실행 결과 🎥

https://github.com/user-attachments/assets/0cd2bac2-dbcd-4ba0-9544-30c27f72f612


# 7. EPS32에 시간대별로 저장된 빛 센서의 변화량을 실시간으로 표시해 주는 앱 실습 🔧
## 7.1. 실행 코드 📃
![image](https://github.com/user-attachments/assets/31377082-f5d3-4252-b5ca-ca17fcb38202)
![image](https://github.com/user-attachments/assets/90037a61-b416-46d8-967e-98f59f17a3d9)
![image](https://github.com/user-attachments/assets/875f14bd-d2fb-48e0-af14-3f4c9e0b3efc)
![image](https://github.com/user-attachments/assets/de81c7bd-e3b8-40a1-8946-15b4bb6990b4)
## 7.2. 실행 결과 🎥
![image](https://github.com/user-attachments/assets/c5ebfc4a-37f4-491e-92ea-033be8c606ea)

# 8. 오류 및 해결법 📌
* 첫번째 실습 할 때 코드가 실행 되었지만 데이터베이스에서 함수가 안나오는 경우가 있었다. 이를 해결하기 위해 아두이노 재설치, 라이브러리 전부 다 삭제하고 재설치, 아두이노 설정 파일 경로 확인 등 여러가지를 시도해봤다.
* 회로 연결 및 자기 와이파이 이름 및 비밀번호 재확인
* 4번 실습 할 때 자기가 만든 웹 설정에서 const firebaseConfig로 시작하는 코드가 있을것이다 그 코드 밑에 여러 키들이 있을텐데 그 키들을 꼭 복사하여 기본 코드에서 잘 교체하여 실행 할 수 있도록 하자



