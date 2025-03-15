# Arduino IDE와 ESP32를 사용한 실습 프로젝트

# 1. Arduino IDE
## 1.1. IDE란 무엇인가? 📖
* 소프트웨어 개발에 필요한 도구들을 하나의 통합된 환경에서 제공하는 소프트웨어다.
* 프로그래머가 코드를 작성하고, 컴파일하고, 디버그하고, 실행하는 작업을 효율적으로 수행할 수 있도록 지원하는 것이 IDE의 핵심 역할이다.
## 1.2. Arduino IDE란? 📖
* Arduino 보드를 프로그래밍하기 위한 통합 개발 환경(IDE)
* C++ 기반의 스케치(Sketch) 프로그래밍 지원
* 다양한 보드 지원 및 라이브러리 활용 가능하며 Windows, macOS, Linux에서 활용 가능하다.

# 2. Arduino 실습 세팅 ⚙️
1. Arduino IDE 다운로드 및 설치
2. ESP32 보드 매니저 추가
3. 파일(File) > 기본 설정(Preferences) 이동
4. 추가적인 보드 매니저 URL 입력:https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
5. 도구(Tools) > 보드(Board) > 보드 매니저(Board Manager)에서 ESP32 검색 후 설치
6. ESP32 보드 선택 
> * 코드를 실행하려면 포트가 필요하다. 포트를 알기 위해선 [CP210x 드라이버](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers)가 필요하니 꼭 다운받자.
> * USB-to-UART 연결도 꼭 다시 한번 확인하자 연결하지 않으면 포트 확인이 불가하다.
7. Blink 코드 실행 
* Arduino IDE에서 "파일(File) > 예제(Examples) > 01.Basics > Blink" 선택
* 코드 업로드

# 3. ESP32를 활용한 실습 및 오류
## 3.1. delay 500 값
1. 코드 500 값 설정
![2](https://github.com/user-attachments/assets/917c01d8-d0c9-41b7-9aac-9fc5ce7054f4)
2. 보드 확인

https://github.com/user-attachments/assets/3f0b5fda-cfaa-4b2f-b33d-ebee60819f0c

## 3.2. delay 1000 값
1. 코드 1000 값 설정
![1](https://github.com/user-attachments/assets/4b1385fc-33f3-4a9d-83ed-89d7d93a0d69)
2. 보드 확인

https://github.com/user-attachments/assets/54953707-22b0-4cd3-b994-8cac7cd30930

## 3.3. 업로드 오류 및 해결법 🔧
delay 값을 설정하고 업로드를 하였지만 오류가 계속 발생하였다. 오류 해결법을 보고 오류 해결을 시도했더니 바로 해결이 되었다.
1. Esp32 보드에는 EN과 BOOT라는 버튼이 있다. 
2. 아두이노 화면에서 우측 상단의 돋보기 버튼을 누르고 시리얼모니터에서 baudrate를 115200으로 맞춰준다.
3. BOOT 버튼을 계속 누르고있는다.
4. EN 버튼을 한번 누른다. 그러면 'waiting for download' 라는 문구가 뜨는데, 이 상태에서 업로드를 진행해주면 된다.
>📍 !주의! 업로드가 될때까지 절대로 BOOT 버튼에서 손을 떼지말고 계속 누르고 있어야 한다. 

5. 이 외에도 다른 해결 방법들이 있다
* USB 케이블 및 포트 재확인
* 컴파일 하는 과정 재확인
* 드라이버 재설치하기

# 4. 결과 및 정리 📃
* Blink 코드에서 delay 값을 500단위로 변경했을때 LED 점멸 속도가 delay 값마다 다르다는 것을 확인할 수 있다.
* ESP32 보드 업로드는 여러 오류가 발생한다. 이를 이점으로 생각하여  여러 오류를 겪고 해결할 수 있는 능력을 키우기에 좋은 실습이라고 생각한다.
* 단계를 천천히 하나씩 거쳐서 문제를 해결하는게 좋다고 생각한다.











