# Arduino IDE와 ESP32를 사용한 실습 프로젝트

# 1. Arduino IDE
## 1.1. IDE란 무엇인가?
* 소프트웨어 개발에 필요한 도구들을 하나의 통합된 환경에서 제공하는 소프트웨어다.
* 프로그래머가 코드를 작성하고, 컴파일하고, 디버그하고, 실행하는 작업을 효율적으로 수행할 수 있도록 지원하는 것이 IDE의 핵심 역할이다.
## 1.2. Arduino IDE란?
* Arduino 보드를 프로그래밍하기 위한 통합 개발 환경(IDE)
* C++ 기반의 스케치(Sketch) 프로그래밍 지원
* 다양한 보드 지원 및 라이브러리 활용 가능하며 Windows, macOS, Linux에서 활용 가능하다.

# 2. Arduino 실습 세팅
1. Arduino IDE 다운로드 및 설치
2. ESP32 보드 매니저 추가
> * ESP32 보드를 컴퓨터에서 인식하려면 CP210x USB to UART 드라이버가 필요함.
3. 파일(File) > 기본 설정(Preferences) 이동
4. 추가적인 보드 매니저 URL 입력:https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
5. 도구(Tools) > 보드(Board) > 보드 매니저(Board Manager)에서 ESP32 검색 후 설치
6. ESP32 보드 선택 및 코드 작성
> * 도구(Tools) > 보드(Board) > ESP32 Dev Module 선택
> * 기본 예제 실행: 파일(File) > 예제(Examples) > WiFi > WiFiScan
> * 업로드 및 실행 후 시리얼 모니터에서 결과 확인

