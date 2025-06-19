# 1. Node-red란?
* Node-Red는 비전문가도 쉽게 사용할 수 있는 시각적 프로그래밍 도구이다.
* IoT 애플리케이션 개발에 특히 적합한 툴입니다. 브라우저에서 블록을 드래그 드롭하여 센서 데이터 처리, 외부 API 연동, 자동화 로직 구성 등 간단히 만들 수 있게 도와준다.
## 1.1. Node-Red 주요 특징
* 시각적 프로그래밍 : 블록을 연결해서 플로우를 구성하는 방식으로 프로그래밍 가능
* JavaScript 기반 : 내부는 Node.js 위에서 동작하며, 커스텀 코드 작성도 가능하다.
* 수많은 노드 제공 : MQTT, HTTP, WebSocket, 데이터베이스, 등 다양한 기능을 제공한다.
* 웹 기반 UI : 브라우저에서 설치 없이 바로 개발 가능하다.
## 1.2. Node-Red 구성 요소
* 노드 : 기능 단위 블록(예: 센서 입력, API 호출, 조건 분기 등)
* 플로우 : 노드들이 연결되어 이루는 전체 데이터 흐름도
* 팔레트 : 사용할 수 있는 노드들이 정리되어 있는 도구 모음
* 대시보드 : 사용자가 만들 수 있는 웹 인터페이스
## 1.3. 예시 사용 사례
* 스마트 홈 자동화 
* 공장 모니터링 시스템
* 실시간 날씨 정보 가져오기
* 라즈베리파이 센서 연동 및 제어
* 웹 API 호출 및 응답 자동 처리
# 2. Node-Red 실습
1. [Node.js](https://nodejs.org/en/) 설치 하기 
![image](https://github.com/user-attachments/assets/c9424b73-9cf6-4dee-905a-bf38ee7e94b2)

2. cmd 실행
3. 프롬포트에 "npm install -g --unsafe-perm node-red" 입력 후 실행
4. "node-red" 입력 후 URL 실습 페이지 실행



![image](https://github.com/user-attachments/assets/d5391fad-9238-4992-b99a-9be25468bcf8)

![image](https://github.com/user-attachments/assets/5e25b0b6-e1c2-41e4-a86a-89693979d0b7)


5. 인젝터 설정 



![image](https://github.com/user-attachments/assets/d057a290-5255-4616-b747-549e2600454b)


결과 확인


![image](https://github.com/user-attachments/assets/c46d19c3-8c2d-469c-ae6e-15c6cedd66f3)



**_메시지 객체 생성_**

![image](https://github.com/user-attachments/assets/6f2f220c-23a0-4f0e-9a14-cbbf5ca9ae2b)

![image](https://github.com/user-attachments/assets/ec97e343-a89e-4455-9659-7184d83c099b)

결과 확인

![image](https://github.com/user-attachments/assets/4638abb6-af78-46d3-b914-6b19969950c5)


각각 속성값 전달


inject 노드 수정

![image](https://github.com/user-attachments/assets/b5ef370b-ae44-46e1-bd31-b7a6dcc9cc06)

debug 하나 추가 후 아래와 같이 설정

![image](https://github.com/user-attachments/assets/c0e955af-07a6-4fdd-8efc-cf9a24c6be85)

![image](https://github.com/user-attachments/assets/6722a304-aba9-47ed-8caf-609bd6bf11cd)

debug 하나 더 추가 후 아래와 같이 설정

![image](https://github.com/user-attachments/assets/76a8f84f-cf60-436b-a0f8-17a62062dfd9)

![image](https://github.com/user-attachments/assets/64d53f1e-a719-4bcf-b640-299d984accda)

![image](https://github.com/user-attachments/assets/1b6afccb-9a9a-4502-983f-bd08a775dd0a)

**_function 노드_**

* 반말로 인사하는 노드 만들기

inject 설정


![image](https://github.com/user-attachments/assets/e4ac40b1-4bdf-4956-996b-e0ee083131a8)


function 설정

![image](https://github.com/user-attachments/assets/0cfe6dfa-418a-4be3-a72c-a175df093738)


결과

![image](https://github.com/user-attachments/assets/16a46a51-f813-4e50-87b9-fe60d1d956e4)


* 숫자 더하는 노드 만들기

inject 설정

![image](https://github.com/user-attachments/assets/e0bef597-9fa9-4012-901c-edc67a43819a)

function 설정

![image](https://github.com/user-attachments/assets/9944f705-2882-488d-ac79-af19a098c3e9)

결과

![image](https://github.com/user-attachments/assets/cc554475-10f0-4dd8-8171-03f0e2ff6adc)
![image](https://github.com/user-attachments/assets/ae0d9fe4-79b0-4de5-996d-bae573956e7d)

