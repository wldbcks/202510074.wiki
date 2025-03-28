# 1.PWM이란?
* (Pulse Width Modulation) 펄스 변조의 일종으로 신호의 크기에 따라 펄스의 폭을 변조하는 방식이다.
* 펄스 파형의 Low 상태와 High 상태 파형의 비율을 듀티 사이클이라고 부르는데, 이 듀티 사이클을 조정해서 변조하는 방식이다.
## 1.1. PWM 특징
* LEDC(Low-Energy Digital Controller) 모듈 사용
* 최대 16채널 지원 (독립적인 16개의 PWM 출력 가능)
* 분해능 조정 가능 (1~16비트) (기본 8비트 사용, 256단계 조절 가능)
* 주파수 범위: 1Hz ~ 40MHz
* 가변 듀티 사이클 (0~100%)
* 모든 GPIO 핀에서 PWM 출력 가능 (단, GPIO34~39는 입력 전용)
## 1.2. PWM 신호 용어 개념
* 주기(Period): 한 사이클의 총 시간
* 주파수(Frequency): 초당 반복 횟수
* 듀티 사이클(Duty Cycle, %): ON 상태 비율
  * 0%: 항상 OFF (출력 0V)
  * 50%: ON/OFF 동일 (출력 평균값 50%)
  * 100%: 항상 ON (출력 최대)
https://private-user-images.githubusercontent.com/29499419/426831607-cdbcd5db-a548-444c-8adf-af87d34459b2.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDMxMjgxMTcsIm5iZiI6MTc0MzEyNzgxNywicGF0aCI6Ii8yOTQ5OTQxOS80MjY4MzE2MDctY2RiY2Q1ZGItYTU0OC00NDRjLThhZGYtYWY4N2QzNDQ1OWIyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTAzMjglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwMzI4VDAyMTAxN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWQyZjE3Njc4ZWI2OWNmZTZkNmI1NWFhZmEwNDhhZmJiYjZiOWRiOTdkYWFmMjgxZjhjYjk2NWYzNTM4ZGIzMjUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.ExsMvWmFLPEHYE4TgiCfMDmB6Ch2sKcN8mFC1lLHHnc