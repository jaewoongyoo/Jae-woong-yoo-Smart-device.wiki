# 목차
**1. 컴퓨터의 구조**
* 1-1) 컴퓨터의 구조
* 1-2) CPU란?
* 1-3) CPU의 작동 원리

**2.ESP32**
* ESP32란?
* ESP32의 특징

**3. Arduino IDE 실행**
* Arduino IDE 설치 방법
* ESP32 연결


**4. 내장 LED 점멸 실습**
* 코드 작성

# 1.컴퓨터의 구조

## 1-1) 컴퓨터의 구조
  컴퓨터의 구조는 크게 하드웨어 와 소프트웨어로 나뉘어 진다.
* 하드웨어 : 입력장치(키보드, 마우스,모니터 등) ,중앙처리장치 (CPU), 메인보드 , 주기억장치 (RAM, DIMM 등), 보조기억장치(SDD, 외장하드 등)
* 소프트웨어 : 응용 소프트웨어 (워드 프로세서, 사무용 소프트웨어) , 시스템 소프트웨어 (Windows, OS, Linux, Android, IOS 등)
## 1-2) CPU란?
* Central Processing Unit의 줄임말로 중앙처리장치를 뜻한다. 주어진 임무를 실행하기 위해 소프트웨어부터 받은 명령어를 실행하는 장치이며 마이크로프로세서 또는 프로세서라고도 불린다.
## 1-3) CPU의 작동 원리
![CPU1](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/c7ff635e-6747-4fff-8217-d13ea29bd6c3)

 * CPU를 구성하는 트랜지스터 반도체 (전자와 양공의 이동을 통해 전류 형성)
 * 트랜지스터를 이용한 논리 회로의 구성 (AND, OR, NOT, XOR게이트)
 * 논리 게이트를 이용한 산술 논리 장치 형성(ALU)
 * CPU의 여러 메모리의 정보를 저장하는 레지스터
 * 위 구성 요소들을 거쳐 인출->해석->실행->저장 의 과정을 거쳐 명령어 실행

# 2.ESP32
![ESP32](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/81ebad93-1977-4456-94d4-dc2ae48382a5)
## 2-1) ESP32란?
* ESP32는 Espressif Systems에서 개발한 저전력, 고성능의 마이크로컨트롤러 (System on a Chip, SoC)다. 이 칩은 IoT프로젝트와 관련된 다양한 애플리케이션에 널리 사용되며, 와이파이(Wi-Fi) 및 블루투스(Bluetooth) 저전력 기능을 통합한 연결성을 제공한다.
## 2-2)  ESP32의 주요 특징
* 듀얼 코어 처리기 : 성능을 향상
* WI-FI 및 블루투스 연결
* 낮은 전력 소비
* GPIO 및 주변장치 지원 : 사용자의 다양한 환경에 적용 가능
* 개발 도구 및 지원 (Aduino와 호환)


#  3. Arduino IDE 실행
## 3-1) Arduino IDE 설치 방법
다음 사이트에서 Arduino IDE 프로그램을 설치한다.
* https://www.arduino.cc/en/software
![아두이노](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/badcbbb6-1a3f-4d92-92c4-f226346be9b0)
## 3-2) ESP32 연결
Arduino IDE 내에서 ESP32를 프로그래밍 하려면 프로그램 내부에 ESP32를 추가해야한다.

### 1. 추가 보드 관리자에 ESP32 추가 
 ![ESP32](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/b34ba98d-7057-403b-9b31-3604c214b1e6)

 파일 > 환경 설정 / 설정 창 아래에 있는 추가 보드 관리 URL 칸에 아래의 주소를 넣고 확인을 누른다.
* https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

### 2. 보드 매니저에서 ESP32를 다운로드 받는다.

![ESP323](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/73f1599d-fb64-4aaf-9899-e76f284d1a96)

사이드 탭에서 보드 매니저를 선택한 후 ESP32 by Espressif Systems 검색 후 설치한다.

### 3. 컴퓨터와 ESP32를 USB 케이블로 연결 후 세팅


![esp32 5](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/5638cc6c-25e3-4293-911a-76167c602ae7)

본체 usb포트에 ESP32 연결 -> 프로그램 상단 툴바에 알수 없음 COM1을 누른다 -> 위 창에서 ESP32 Dev Module를 검색 후 선택한다.


# 4. 내장 LED 점멸 실습
이번 주의 실습 내용은 ESP32 보드에 장착되어있는 파란색 LED를 점멸시키는 것이다.
## 코드 작





  


