# 1. 블루투스란? 📖
* 근거리 무선통신 기술
* 줄여서 BT 또는 BLE라고도 부른다.
## 1.1. 무선통신이란? 📖
* 통신과 방송을 전자기파나 음파 등을 통하여 전선같은거 없이 신호를 송수신하는 시스템이다.
* 대부분의 무선시스템에는 무선주파수를 의미하는 RF, 적외선을 의미하는 IR 등이 사용된다.
### 1.1.2. 무선통신의 기본 개념 📖
* 주파수 (Frequency)
  * 전파가 1초 동안 진동하는 횟수 (단위:Hz)
  * 일정한 크기의 전류나 전압 또는 전계와 자계의 진동(oscillation)과 같은 주기적 현상이 단위 시간(1초) 동안에 반복되는 횟수.
* 특징:
  * 주파수가 높을수록 데이터 전송 속도 ↑, 거리 ↓
  * 주파수가 낮을수록 통신거리 ↑, 데이터 속도 ↓ 
* 채널 (Channel)
  * 주파수 대역 내에서 데이터 전송을 위해 사용되는 세부 주파수 영역
* 간섭(Interference)
  * 여러 기기가 같은 주파수 대역에서 통신 할 때 신호 충돌이 발생하는 현상
* 확산 대역 통신 (Spread Spectrum)
  * 의도적으로 신호를 넓은 주파수 대역에 분산시켜 도청, 간섭 방지
### 1.1.3. 무선통신 종류
* 단거리 무선통신 종류
  * 블루투스: IEEE 기반의 근거리 무선통신 기술
  * Wifi: 근거리에서 고속 인터넷 연결을 지원
  * UWB: 초광대역 (UWB) WiMedia Alliance에서 정의한 단거리 무선 통신 기술 표준입니다.
* 장거리 무선통신 종류
  * LoRa (Long Range): 저전력, 장거리 통신, IoT 및 센서 네트워크에 적합
  * NB-IoT: 셀룰러 네트워크 기반의 저전력 통신 기술
## 1.2. 블루투스의 두 가지 방식 📚
ESP32에서는 클래식 블루투스와 BLE(Bluetooth Low Energy) 이 두 가지 방식이 사용된다.
* 클래식 블루투스는 전력소비가 높으며 데이터 전송속도도 높고 연결되는 범위도 길다.
* 반대로 BLE는 전력소비가 낮고 데이터 전송속도도 낮고 연결되는 범위도 짧다.
# 2. 텍스트 송수신 실습
## 2.1. 실행 코드 📃
![1](https://github.com/user-attachments/assets/23c51e51-9559-480b-9187-452850faad34)
## 2.1. 실행 결과 🎥

https://github.com/user-attachments/assets/a117ace8-ce12-4fd5-99d6-5884a25e5301

# 3. 클래식 블루투스를 이용하여 LED 제어
## 3.1. 실행 코드 📃
![3](https://github.com/user-attachments/assets/559eed2c-de18-4918-b15a-16387c9a37f3)
## 3.2. 실행 결과 🎥


https://github.com/user-attachments/assets/433e6a76-a2d9-4377-be47-71e4b2803629

# 4. BLE를 사용한 RGB LED 제어
## 4.1. 실행 코드 📃
![6](https://github.com/user-attachments/assets/66f9774c-266d-4cda-91b6-6391ff042240)
![7](https://github.com/user-attachments/assets/7012d3aa-884d-4722-b54f-6d25a1b42c4b)
![8](https://github.com/user-attachments/assets/fbaaf12c-7cc5-4c7c-94cc-b13c19068e58)

## 4.2. 실행 결과 🎥
* 빨간색

![1](https://github.com/user-attachments/assets/48fabe19-9c91-4eb5-8868-d00272fc2bc3)

* 결과

![2](https://github.com/user-attachments/assets/c30ed193-7450-4b45-8fbc-cf66a3d26237)

* 초록색

![3](https://github.com/user-attachments/assets/e4ec1117-7897-4fd8-b294-57aa88cf0ac9)

* 결과

![4](https://github.com/user-attachments/assets/c12375a1-4f46-422e-933f-7e8f59eb6377)

* 파란색

![5](https://github.com/user-attachments/assets/83c4683b-701e-4fdf-9b08-06634947e5b2)

* 결과

![6](https://github.com/user-attachments/assets/d8e67776-a67e-4bb9-910c-920652d7ca3b)

* 보라색

![7](https://github.com/user-attachments/assets/f7de183d-2d92-441d-ade6-993f81b67da1)

* 결과

![8](https://github.com/user-attachments/assets/123bff72-88dd-46be-9f32-8b0d2f165342)

# 5. 오류 및 해결법 📌
* 1번 실습과 3번 실습에서 코드 실행도 되고 블루투스 연결도 되었는데, 어플에서 인식을 못하는 경우가 발생하였다.
  * 이를 해결하기 위해서 연결되어있던 ESP 보드 블루투스를 연결해제하고 어플도 지웠다가 다시 깔아서 처음부터 다시 블루투스 연결하고 어플 실행하니 해결이 되었다.
* ESP 보드에 연결되어있는 선들을 잘 확인하고 블루투스 이름도 잘 확인하여 연결하자.
 
# 6. 결론 📜
* 클래식 블루투스와 BLE는 각각의 장단점과 목적에 맞는 활용이 중요하다.
* 클래식 블루투스는 고속 전송 및 스트리밍 환경에 좋다.
* BLE는 낮은 전력 소비와 간혈적 통신이 중요한 IoT 기기에 적합한 것 같다.





