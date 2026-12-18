# Smart Pillbox · 스마트 약통

세 개의 약통 중 어느 칸을 사용할지 앱에서 설정하고, ESP8266이 Firebase에서 설정을 읽어 부저와 LED로 안내하는 IoT 팀 프로젝트입니다.

[프로젝트 보고서](smart%20pill%20box.pdf) · [개발 계획서](smart%20pilll%20bottle%20project%20development%20plan.pdf)

## 1. 앱의 선택이 LED로 바뀌는 과정

앱은 A·B·C 세 칸의 선택 상태를 0~7 사이의 정수로 저장합니다. 보드는 요일에 맞는 설정을 가져와 각 비트를 `control[0]`, `control[1]`, `control[2]`로 나눕니다.

| 저장값 | A | B | C | 의미 |
| ---: | --- | --- | --- | --- |
| 0 | 꺼짐 | 꺼짐 | 꺼짐 | 선택 없음 |
| 1 | 켜짐 | 꺼짐 | 꺼짐 | A 선택 |
| 5 | 켜짐 | 꺼짐 | 켜짐 | A와 C 선택 |
| 7 | 켜짐 | 켜짐 | 켜짐 | 세 칸 모두 선택 |

## 2. 시각과 거리 조건

`Smartpill_iot.ino`는 NTP로 시각을 맞추고 초음파 센서로 접근을 감지합니다.

| 입력 조건 | 현재 펌웨어에서 관찰할 동작 |
| --- | --- |
| 설정 시각과 현재 시각이 같음 | 부저를 울립니다. |
| 감지 거리 30 cm 미만 | 선택된 칸의 LED를 켜고 접근 상태를 기록합니다. |
| 감지 거리 30 cm 이상 | LED를 끄고 이탈 상태를 기록합니다. |

**구현상의 한계** — 시간 비교문의 두 분기 모두 `timeis_ok`를 1로 설정합니다. 따라서 설정 시각 밖에서도 가까이 다가가면 LED가 켜질 수 있습니다. 접근 상태만으로 실제 복약 여부를 확인할 수는 없습니다. 기구 개폐 목표는 개발 계획서에 정리되어 있습니다.

## 3. 보드에서 동작 확인

1. ESP8266용 Arduino 환경에 `FirebaseESP8266`과 `NTPClient`를 설치합니다. 별도 테스트 네트워크와 데이터베이스를 사용하고 인증 정보는 공개 저장소에 올리지 않습니다.
2. 직렬 모니터를 9600 baud로 열고 현재 시각과 A·B·C 선택값을 확인합니다.
3. 시험값 5를 설정하고 30 cm 전후에서 A·C 표시가 바뀌는지 확인합니다. 예약 시각 안팎에서 같은 동작을 반복해 시간 조건도 검사합니다.

## 4. 팀원과 역할

| 이름 | 역할 | 대학 | 학과 |
|------|------|------|------|
| 이재욱 | 보드 간 통신 최적화 | 성균관대학교 | 전기전자공학과 |
| 김진희 | 보드 간 통신 최적화 | 성균관대학교 | 전자전기공학부 |
| 이승엽 | 초음파 센서에서 서보 모터로 작동 신호 전송, 통신 해석 최적화 | 성균관대학교 | 기계공학부 |
| 이태호 | 복약 정보 입력, 시간, 요일을 설정을 위한 애플리케이션 개발 | 성균관대학교 | 전기/전자공학부 |
| 장연경 | 시간RSS 정보 데이터베이스 구축 | 성균관대학교 | 화학/고분자공학부 |

<details>
<summary>English overview and team credits</summary>

The ESP8266 reads three compartment flags from Firebase. A matching time triggers the buzzer. Both branches of the current time check set the LED permission flag, so proximity can also trigger the selected LEDs outside the scheduled time. The sensor records proximity only.

### Development Team

| Name | Role | Univ | Dept |
|------|------|------|------|
| Jaewook Lee | Optimize communication between boards | SungKyunKwan University | School of Mechanical Engineering |
| Jinhee Kim | Optimize communication between boards | SungKyunKwan University | School of Electrical and Electronic Engineering |
| Seungyeop Lee | Send operating signals from ultrasonic sensor to servo motor, optimize communication | SungKyunKwan University | School of Mechanical Engineering |
| Taeho Lee | Develop application for medication information input, time, and day | SungKyunKwan University | School of Electrical and Electronic Engineering |
| Yeonkyung Jang | Load time RSS information from database | SungKyunKwan University | School of Chemical Engineering |

</details>
