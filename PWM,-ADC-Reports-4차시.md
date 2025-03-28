# 1.PWM이란? 📖
* (Pulse Width Modulation) 펄스 변조의 일종으로 신호의 크기에 따라 펄스의 폭을 변조하는 방식이다.
* 펄스 파형의 Low 상태와 High 상태 파형의 비율을 듀티 사이클이라고 부르는데, 이 듀티 사이클을 조정해서 변조하는 방식이다.
## 1.1. PWM 특징 🧾
* LEDC(Low-Energy Digital Controller) 모듈 사용
* 최대 16채널 지원 (독립적인 16개의 PWM 출력 가능)
* 분해능 조정 가능 (1~16비트) (기본 8비트 사용, 256단계 조절 가능)
* 주파수 범위: 1Hz ~ 40MHz
* 가변 듀티 사이클 (0~100%)
* 모든 GPIO 핀에서 PWM 출력 가능 (단, GPIO34~39는 입력 전용)
## 1.2. PWM 신호 용어 개념 📖
* 주기(Period): 한 사이클의 총 시간
* 주파수(Frequency): 초당 반복 횟수
* 듀티 사이클(Duty Cycle, %): ON 상태 비율
  * 0%: 항상 OFF (출력 0V)
  * 50%: ON/OFF 동일 (출력 평균값 50%)
  * 100%: 항상 ON (출력 최대)

![3](https://github.com/user-attachments/assets/ec5b8240-e66b-4628-9154-dd079fdeeace)
# 2. DAC란? (Digital-to-Analog Converter) 📖
* 디지털 신호를 아날로그 신호로 변환하는 장치이다.
* ESP32는 2개의 8비트 DAC 채널을 제공한다.
## 2.1. DAC 특징 🧾
* 내장 DAC 채널: 2개 (DAC1, DAC2)
* DAC1: GPIO25, DAC2: GPIO26
* 분해능: 8비트 (0 ~ 255 값 출력, 0V ~ 3.3V 범위)
* 출력 전압 범위: 0V ~ 3.3V (VDD에 따라 달라짐)
* 단순한 아날로그 신호 생성 가능 (파형 생성, 전압 제어)
* PWM 방식과 비교하여 출력이 부드러움
# 3. ADC란? (Analog-to-digital converter) 📖
* DAC와는 반대의 역할을 수행한다.
* 센서값이나 소리 같은 아날로그 신호를 디지털 신호로 변환한다.
* 방식으로는 병렬비교형과 적분형 등이 있다.
## 3.1. ADC 특징 🧾
* ADC1: 8개 채널 (GPIO32-GPIO39)
* ADC2: 10개 채널 (GPIO0, 2, 4, 12-15, 25-27)
* 분해능(Resolution): 기본 12비트 (0~4095 값 출력, 설정 가능)
* 입력 전압 범위: 기본 0~3.3V (조정 가능)
* ADC2는 Wi-Fi와 동시에 사용할 경우 제한됨
* 노이즈 영향이 크므로 평균값 필터링 필요
# 4. PWM, ADC를 활용한 실습 ⚙️
## 4.1. PWM 출력을 이용한 LED 깜빡이기 ⚙️
### 4.1.1 출력 코드 📄
<img width="570" alt="1" src="https://github.com/user-attachments/assets/bf22e073-58ea-4839-b86e-e55293c73049" />

### 4.1.2. 결과 🎥

https://github.com/user-attachments/assets/ed40eab7-b9e2-468f-b81b-8d32db403b43

## 4.2. ADC를 통해 LED 밝기 조절 ⚙️
### 4.2.1. 출력 코드 📄
<img width="389" alt="4" src="https://github.com/user-attachments/assets/a93ea56c-d17f-4e3a-a47c-17f408b04f2d" />


### 4.2.2. 결과 🎥


https://github.com/user-attachments/assets/2070f54d-6b3e-4e51-ac8c-13e51696d9a5

# 5. 오류 및 해결법 📌
* 교수님이 올려주신 코드로 실행하였을 때  계속 오류가 발생하였다. 알고 보니 업데이트로 인한 코드 변경 때문에 계속 해서 오류가 떴었던 것이다.
* LED 깜빡이기 수행할 때 코드는 실행 되었지만 불이 안들어온다면 LED를 뒤집고 다시 꽃아보면 될 수도 있다. 
* [필수!](https://github.com/dhryu60/SmartDevice_2025-1/wiki/4%EC%A3%BC%EC%B0%A8_%EC%95%88%EB%82%B4-:--%60ledcAttachPin%60-%ED%95%A8%EC%88%98-%EB%B3%80%EA%B2%BD-%EA%B4%80%EB%A0%A8)<-- 오류가 자주뜨는 주요 원인 해결법이니 꼭 읽을 것!
 
# 6. 결론 🧾
* PWM과 ADC는 전자 회로 및 임베디드 시스템에서 필수적인 기술들로, 각 디지털 신호를 아날로그처럼 활용하거나 아날로그 신호를 디지털로 변환하는 역할을 한다.
* PWM은 LED 밝기 조절, 모터구동, 전력제어 등 널리 사용된다.
* ADC는 오디오 신호, 의료기기, 센서 데이터 수집 등에서 필수적이다.
* 이 두 기술 모두 다양한 분야에서 활용되며, 전자공학의 핵심적인 요소이다.










