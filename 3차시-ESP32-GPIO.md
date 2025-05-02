# ESP32에 GPIO를 사용한 실습 프로젝트
## 1. GPIO 📖
* 다용도 입출력 핀이다 이걸 사용하여 디지털 신호를 입력 받을 수 있고 출력도 할 수 있음
* GPIO는 특정한 목적이 미리 정의되지 않으며 기본적으로 사용되지 않는다.
* 보드에는 34개의 GPIO 핀을 가지고있다.
## 2. GPIO 핀의 구성 📖
* 대부분의 GPIO 핀은 사용가능
* 그치만 몇몇 핀은 특정 기능이 필요함.
* 입력 전용 핀: GPIO 34, 35, 36, 39
* PWM/DAC 출력 가능 핀
  * PWM: GPIO 0-19, 21-23, 25-27, 32-33
  * DAC: GPIO 25, 26
* Wi-Fi 사용 시 제한되는 핀: ADC2 핀 (GPIO 4, 0, 2, 15, 13, 12, 14, 27, 25, 26)
![image](https://github.com/user-attachments/assets/c409df84-ea10-4f84-801f-2613aac42eff)
## 3. GPIO 핀 개요 📖
* 디지털 입출력(GPIO): 기본적인 HIGH/LOW 신호 출력 및 입력
* ADC (아날로그-디지털 변환): ADC1(0~4095 범위), ADC2(Wi-Fi와 충돌 가능)
* DAC (디지털-아날로그 변환): GPIO25(DAC1), GPIO26(DAC2)
* 터치 센서: GPIO4, 0, 2, 15, 13, 12, 14, 27, 33, 32
* PWM 출력: 모든 GPIO에서 사용 가능 (GPIO34~39 제외)
## 4. ESP32 LED 실습 프로젝트 📍
### 4.1. LED 깜빡이기
* 회로 연결 하는 법
  * ESP32 GPIO 4 → LED 모듈 S
  * ESP32 GND → LED 모듈 G
  * ESP32 3.3V → LED 모듈 V
![image](https://github.com/user-attachments/assets/bcc7fd36-0e90-4db3-b879-2b7a93e8a798)
#### 4.1.1. 출력 코드 🖥️
![image](https://github.com/user-attachments/assets/ed8808a6-59aa-48a3-91b9-0936114db482)

#### 4.1.2. 결과 📽️

https://github.com/user-attachments/assets/35b14c8c-3e0c-4a56-82c9-b2ef0d31755e

### 4.2. 버튼을 활용한 LED 조종 (버튼 눌렀을 때 소등) 📍
* 회로 연결 하는 법
  * ESP32 GPIO 4 → LED 모듈 S
  * ESP32 GND → LED 모듈 G
  * ESP32 GPIO 33 → 버튼 모듈 S
  * ESP32 GND → 버튼 모듈 G
 ![image](https://github.com/user-attachments/assets/d49d33a6-704e-48ba-8f46-6e3fb1120d62)
#### 4.2.1. 출력 코드 🖥️
![image](https://github.com/user-attachments/assets/1ffec678-1cf6-4fae-b940-ca713dca386b)

#### 4.2.2. 결과 📽️

https://github.com/user-attachments/assets/66a63d1e-7c78-4e94-a505-1c8e0040adee

### 4.3. 버튼을 활용한 LED 조종 (버튼 눌렀을 때 점등)(응용) 📍
* 회로 연결 하는 법은 위에 방법과 같다.
* 대신 코드를 바꿔야한다.
> > 버튼을 누를때 LED를 켜지게 하려면 버튼이 LOW일 때 LED를 HIGH로 바꿔준다.

#### 4.3.1. 결과 📽️

https://github.com/user-attachments/assets/03bfeeae-ab25-4b1e-9d8a-5ad20a7c473e

## 5. 오류 및 해결 📌
* 아두이노 업로드를 하는데 에러 "Failed uploading" 이 발생하였다. 이를 해결하기 위해 보드 값을 재설정을 하였다 BOOT 버튼을 누른채로 EN버튼 한번 누르면 재설정을 한다. 이를 실행하고 다시 업로드를 하니 해결이 되었다.
* GPIO 핀 번호 잘 확인하고 연결하자
* 버튼 연결 상태를 다시 한번 확인하고 실행한다.

## 6. 옴의 법칙이란? 📖
* 옴의 법칙은 전기 회로에서 전압(Voltage, V), 전류(Current, I), 저항(Resistance, R) 사이의 관계를 설명하는 기본적인 법칙이다.
 * V (전압, 볼트): 전자의 흐름을 밀어주는 힘
 * I (전류, 암페어): 전자의 흐름
 * R (저항, 옴): 전자의 흐름을 방해하는 요소
### 6.1. 옴의 법칙 쉽게 기억하는 법
* 전압(V)을 구하려면 → V = I × R
* 전류(I)를 구하려면 → I = V / R
* 저항(R)을 구하려면 → R = V / I

## 7. 풀업 저항과 풀다운 저항 📖
* 풀업 저항 (Pull-up Resistor): 높은 전압(VCC)에 연결된 저항
* 풀다운 저항 (Pull-down Resistor): 낮은 전압(GND)에 연결된 저항

이 두 개념은 디지털 회로에서 입력 신호가 불안정해지는 플로팅 현상을 방지하기 위해 사용된다.
### 7.1. 플로팅 현상이란? 📖
* 특정 노드가 어떠한 전압(0V 또는 VCC)에도 명확히 연결되지 않은 상태를 의미한다
* 전압이 불안정하여 0V, 5V 또는 그 중간값이 될 수 있으므로 예측 불가능한 상태가 발생한다
* 플로팅 상태에서는 노이즈에 취약하고, 회로의 동작이 불안정해질 가능성이 높다.
#### 7.1.1  플로팅 현상 해결법
* 풀업 저항과 풀다운 저항을 사용하여 입력 신호를 항상 High(1) 또는 Low(0) 상태로 유지함으로써 안정적인 회로 동작을 보장할 수 있다.

