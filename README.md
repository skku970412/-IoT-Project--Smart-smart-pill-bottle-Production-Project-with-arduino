# Smart Pillbox · 스마트 약통

요일별 복약 설정을 Firebase에 저장하고, ESP8266에서 현재 시각과 사용자의 접근 여부를 확인해 해당 칸의 LED를 켜는 IoT 팀 프로젝트입니다.

[프로젝트 보고서](smart%20pill%20box.pdf) · [개발 계획서](smart%20pilll%20bottle%20project%20development%20plan.pdf)

## 동작 과정

1. 앱에서 세 칸의 선택 상태를 3비트 값으로 묶어 Firebase에 저장합니다.
2. 보드는 NTP에서 현재 시각을 읽고 요일에 맞는 설정을 가져옵니다.
3. 설정 시각에 초음파 센서가 30 cm 안쪽의 접근을 감지하면 선택한 LED를 켭니다. 사용자가 멀어지면 LED를 끕니다.

설계 문서에는 약통 개폐 목표도 포함되어 있습니다. 공개된 스케치로 확인할 수 있는 동작은 거리 감지와 LED 제어이며, 접근 기록만으로 복약 여부를 판단할 수 없습니다.

## 보드에서 확인하기

`Smartpill_iot.ino`를 열고 ESP8266용 Arduino 환경에 `FirebaseESP8266`과 `NTPClient`를 준비합니다. 로컬에서 별도의 테스트용 네트워크와 Firebase 환경을 설정한 뒤 직렬 모니터를 **9600 baud**로 열어 시각, 세 칸의 제어값, 거리 순으로 확인하세요. 실제 인증 정보가 들어간 설정은 저장소에 커밋하지 마세요.

## 개발 팀

| 이름 | 역할 | 대학 | 학과 |
|------|------|------|------|
| 이재욱 | 보드 간 통신 최적화 | 성균관대학교 | 전기전자공학과 |
| 김진희 | 보드 간 통신 최적화 | 성균관대학교 | 전자전기공학부 |
| 이승엽 | 초음파 센서에서 서보 모터로 작동 신호 전송, 통신 해석 최적화 | 성균관대학교 | 기계공학부 |
| 이태호 | 복약 정보 입력, 시간, 요일을 설정을 위한 애플리케이션 개발 | 성균관대학교 | 전기/전자공학부 |
| 장연경 | 시간RSS 정보 데이터베이스 구축 | 성균관대학교 | 화학/고분자공학부 |

<details>
<summary>English overview and team credits</summary>

The ESP8266 reads a three-channel schedule from Firebase and checks the time using NTP. At the scheduled time, a nearby user triggers the selected LEDs. The firmware uses distance as a proximity signal. It cannot establish whether someone took a dose.

## Development Team

| Name | Role | Univ | Dept |
|------|------|------|------|
| Jaewook Lee | Optimize communication between boards | SungKyunKwan University | School of Mechanical Engineering |
| Jinhee Kim | Optimize communication between boards | SungKyunKwan University | School of Electrical and Electronic Engineering |
| Seungyeop Lee | Send operating signals from ultrasonic sensor to servo motor, optimize communication | SungKyunKwan University | School of Mechanical Engineering |
| Taeho Lee | Develop application for medication information input, time, and day | SungKyunKwan University | School of Electrical and Electronic Engineering |
| Yeonkyung Jang | Load time RSS information from database | SungKyunKwan University | School of Chemical Engineering |

</details>
