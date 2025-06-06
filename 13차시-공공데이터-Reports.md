# 1. 공공데이터란? 📖
* 정부, 지방자치단체, 공공기관 등이 업무 수행 과정에서 생성하거나 수집한 정보를 국민 누구나 사용할 수 있도록 개방한 데이터를 말한다.\

## 1.1. 공공데이터의 주요 특징 📚
* 공익 목적
  * 국민의 알 권리 보장, 행정의 투명성 제고, 민간의 창의적 활용 유도
* 다양한 형식
  * CSV, XML, JSON 등 기계가 읽을 수 있는 형태로 제공된다.
* 재사용 및 재배포 가능
  * 누구나 자유롭게 활용하여 애플리케이션 개발, 연구, 창업 등에 이용 가능하다.
## 1.2. 국내 주요 공공데이터 제공 기관 🗃️
* 한국환경공단
  * 주요 데이터: 대기오염 정보 (미세먼지, 오존 등)
  * 활용 사례: 미세먼지 농도, 등급별 정보 제공 API
  * 특징: 전국 측정소별 실시간 데이터 제공
* 기상청
  * 주요 데이터: 기온, 강수량, 풍속, 기상특보, 생활기상지수
  * 활용 사례: 실시간/예보/과거 날씨 정보 API
  * 특징: JSON/XML 포맷으로 다양한 기상 데이터 제공
* 도로공사
  * 주요 데이터: 고속도로 교통정보 (정체구간, 소통상황)
  * 활용 사례: 도로 소통정보, 사고 현황 API
  * 특징: 실시간 데이터 제공, 노선별 상세 정보
* 보건복지부
  * 주요 데이터: 병원 정보, 응급실 현황, 약국 운영 정보
  * 활용 사례: 응급의료기관 위치, 약국 운영시간 API
  * 특징: 지역별 의료서비스 현황 정보 제공
* 통계청
  * 주요 데이터: 국가통계포털 데이터
  * 활용 사례: 인구, 경제, 사회 통계 API
  * 특징: 대규모 데이터셋 제공, 주제별 통계 지원
# 2. OLED 디스플레이에 아이콘 표시 실습 🔧
## 2.1. 회로 연결 ⚙️
![image](https://github.com/user-attachments/assets/a26d9c3b-6d2c-4152-bb5a-ce74ceac3a28)
## 2.2. 아이콘 그림 준비 🎞️
* 실습에 활용할 그림들
![image](https://github.com/user-attachments/assets/9ede1749-9c00-497a-82d5-76575a95294e)

* [이미지 변환 사이트](https://javl.github.io/image2cpp/)에 들어가서 사이즈를 32x32로 바꿔준다


![image](https://github.com/user-attachments/assets/da9a4019-d354-4a3c-ab2c-0c60496a6ce1)
![image](https://github.com/user-attachments/assets/7a15b2e4-e855-4195-b2a8-004d673c6e10)

* Generate Code를 누르면 각 아이콘들 마다 코드가 나올텐데 그 코드들을 아두이노 새 탭 "images.h"로 만들어서 그 창에다가 코드를 입력해놓는다.

![image](https://github.com/user-attachments/assets/e3766e86-1d8c-4b1d-9f04-532da08ec028)
![image](https://github.com/user-attachments/assets/31f6539c-5668-403a-9a8d-60174e5c9073)


![image](https://github.com/user-attachments/assets/0c64a0f9-893e-46c5-b870-f488a6b2d1c4)
## 2.3. 실행 코드 📜
![image](https://github.com/user-attachments/assets/cc098ade-c284-48a8-84c5-f3769b5022f3)
![image](https://github.com/user-attachments/assets/06b35b51-953b-4b99-bdd8-389ea92407c0)
## 2.4. 실행 결과 🎥
![d](https://github.com/user-attachments/assets/85af01cf-f626-415e-867d-cadaca194b67)

# 3. OLED display에 미세먼지 상태표시 실습 🔧
## 3.1. 실행 코드 📜
![image](https://github.com/user-attachments/assets/a65b7c60-8b51-4d37-8c92-511d29344d90)
![image](https://github.com/user-attachments/assets/3413d604-3d4d-452e-b72f-6d6677f96810)
![image](https://github.com/user-attachments/assets/68029fc6-ec46-49c3-9d1d-9260f8449a01)
![image](https://github.com/user-attachments/assets/a5756be1-88d5-412c-a7cc-0137421eae53)
![image](https://github.com/user-attachments/assets/73ffce24-530b-4d9b-be9a-9620b15765fb)
## 3.2. 코드 설명 📝
### 3.2.1. 라이브러리
    #include <Wire.h>
    #include <Adafruit_GFX.h>
    #include <Adafruit_SSD1306.h>
    #include <WiFi.h>
    #include <time.h>
    #include "images.h"

* Wire: I2C 통신을 지원.
* Adafruit_GFX, Adafruit_SSD1306: OLED 디스플레이 제어 라이브러리.
* WiFi: ESP32의 Wi-Fi 연결을 위해 포함.
* time.h: 시간 관련 기능 제공.
* images.h: 등급별 이미지 데이터를 포함한 헤더 파일.

### 3.2.2. WiFi 및 API 설정
    const char* ssid = "Your_SSID";
    const char* password = "Your_Password";
    const int httpPort = 80;
    const char* apiKey = "...";  // 공공데이터 API 인증키
    const char* version = "&ver=1.3";
    const char* server = "apis.data.go.kr";
    const char* stationName = "과천동";
    const char* returnType = "xml";
    const char* numOfRows = "1";
    const char* pageNo = "1";
    const char* dataTerm = "DAILY";
    WiFiClient client;
* Wi-Fi 연결 정보와 API 요청 파라미터를 정의.
* WiFiClient client: HTTP 요청 및 응답 처리를 위해 생성.

### 3.2.3. OLED 디스플레이 설정
    #define SCREEN_WIDTH 128
    #define SCREEN_HEIGHT 32
    #define OLED_RESET -1
    #define SCREEN_ADDRESS 0x3C
    Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);
* OLED 디스플레이의 크기와 주소를 설정하고 display 객체 생성.

### 3.2.4 Requesthttp() 함수
     void Requesthttp() {
       if (client.connect(server, httpPort)) {
    Serial.println("\nSuccessed connection, and request http protocol");
    client.print(String("Get /B552584/ArpltnInforInqireSvc"));
    client.print(String("/getMsrstnAcctoRltmMesureDnsty?serviceKey=") + apiKey);
    client.print(String("&returnType=") + returnType);
    client.print(String("&numOfRows=") + numOfRows);
    client.print(String("&pageNo=") + pageNo);
    client.print(String("&stationName=") + urlencode(stationName));
    client.print(String("&dataTerm=") + dataTerm);
    client.print(version);
    client.print(" HTTP/1.1\r\n");
    client.print("Host: " + String(server) + "\r\n");
    client.print("Connection: close\r\n\r\n");
      } else {
        Serial.println("\nfailed connection");
      }
    }
* Wi-Fi를 통해 공공데이터 API 서버에 연결하고 HTTP GET 요청을 전송.

### 3.2.5. displayString() 함수
    void displayString(String dnt, String pmval) {
      display.setCursor(50, 3);
      display.println(dnt.substring(0, 10));  // 날짜
      display.setCursor(50, 13);
      display.println(dnt.substring(11));     // 시간
      display.setCursor(50, 23);
      display.print(pmval);
      display.println(" ug/m^3");             // 미세먼지 농도
    }
* 날짜, 시간, 미세먼지 농도를 OLED에 출력.
## 3.3. 실행 결과 🎥
![c](https://github.com/user-attachments/assets/796467cc-2f23-4cad-a1bb-61096dde9066)
