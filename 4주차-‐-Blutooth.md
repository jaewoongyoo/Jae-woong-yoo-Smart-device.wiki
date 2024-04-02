# 목차  
 **1. Bluetooth**
* 1-1) 이동통신 기술
* 1-2) 블루투스의 기술
* 1-3) 클래식 블루투스 
* 1-4) BLE 블루투스    

 **2.주파수**
* 2-1) 주파수란?
* 2-2) 주파수 스펙트럼
* 2-3) 대역폭

 **3.실습**
* 3-1) Classic 방식의 데이터 송수신 실습
* 3-2) RGB 모듈 제어 실습
* 3-3) BLE 방식의 데이터 송수신 실습 (RGB 모듈 COLOR 조작)

**4. 느낀점**
 
# 1. Bluetooth 
## 1-1) 이동통신기술 
![스크린샷 2024-03-27 160556](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/0b616bef-9b1c-4d2a-8ca8-8b3c54fb0088)    
이동통신은 사용자가 단말기를 장소에 구애받지 않고 통신할 수 있도록 **이동성이 부여된 통신 체계**를 말한다.     
1980년대 음성 지원만 되는 1G부터 시작하여 기술의 발달로  현재 멀티미디어 기능이 가능한 4G(LTE), 더 빠른 고속도와 고주파수를 사용하는 5G가 존재한다. 추가로 차세대 기술인 6G도 미국에서 개발 중이라고 한다.


##  1-2) Bluetooth 통신 기술
![스크린샷 2024-03-27 154657](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/a30aa925-44d8-4dbb-a46f-31acd96abdd5)    
블루투스 통신 기술은 무선 통신 기술 중 하나로 , **짧은 거리에서 전자 기기들이 서로 통신**할 수 있게 해주는 기술이다.     
블루투스는 처음 컴퓨터와 헤드셋을 연결 하기 위해 개발 되어있지만 기술의 발전으로 스마트폰, 이어폰, 스피커, 컴퓨터 등 다양한 장치들과 연결할 수 있다.    
현재 블루투스 기술은 2017년 Bluetooth v5.0 이 정식 출시되어 최대 속도 2.0Mbps, 전송 거리 최대 4배 증가 등 더 적은 전력과 더 넓은 범위 그리고 더 빠른 전송 속도를 누릴 수 있다.


##  1-3) Classic Bluetooth
![스크린샷 2024-03-27 161304](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/7ffff74e-7f71-4246-8e99-f7f39614081a)     
Bluetooth Classic은 높은 애플리케이션 처리량(최대 2.1Mbps)으로 지속적인 양방향 데이터 전송을 위해 설계되었다.    
 **전송 속도가 매우 효과적이지만 단거리**에서만 가능하다. 따라서 스트리밍 오디오 및 비디오, 마우스 및 지속적인 광대역 링크가 필요한 기타 장치의 경우 완벽한 솔루션이다.
## 1-4) BLE
![스크린샷 2024-03-27 162908](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/9a9d0f2a-f6c0-4300-9f5b-7e72f0ae9af4)     

BLE는 "Bluetooth Low Energy" 로 저전력 블루투스를 뜻한다. 약 10m 도달 반경을 가진 2.4GHZ 주파수 대역에서 저전력 저용량 데이터 송수신이 가능한 기술이다. **저전력**이기 때문에 Classic Blooth에 비해 **짧은 연결 범위, 낮은 전송 속도**를 갖는 것이 특징이다.     

* BLE vs Classic Bluetooth   

![스크린샷 2024-03-27 163122](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/9c3787e8-0f18-4fb5-91a7-210057b7afd8)


# 2. 주파수
## 1-1) 주파수란?    
주파수는** 1초 동안에 진동하는 수**를 말한다. 전파는 눈에 보이지는 않지만 파도와 같은 모양으로 출렁이면서(진동)진행한다.      
그 진동하는 회수가 1초 동안에 1번 진동하면 1Hz(헤르츠), 2번 진동하면 2Hz(헤르츠), 200번 진동하면 200Hz(헤르츠) 라고 한다.
![스크린샷 2024-03-27 180329](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/c76138cb-f8cb-46d6-bdb4-f391047bcdd1)
## 1-2) 주파수 스펙트럼
전체 또는 일부 전자파를 주파수 순으로 펼쳐놓은 것을 주파수 스펙트럼이라고 한다.    
주파수 스펙트럼 중에서 전파(무선)대역은 무선 통신에 사용되는 대역으로써 ITU(국제전기통신연합)에서 주파수 범위를 3,000GHz(3THz) 까지로 정하고 있다.    
![스크린샷 2024-03-27 180729](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/47ad856b-8d0d-42f9-b850-ec62455b2e2b)
## 3-3) 대역폭 
어떤 매체나 기기를 경유하여 정보를 전송할 때의 전송량을 대역폭이라고 한다.     
![스크린샷 2024-03-27 181028](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/0cdf0d47-54a7-4767-82e0-7a1ff8aa67b5)


# 3.실습
##  3-1) 클래식 방식 데이터 송수신 실습   

**1. 보드와 핸드폰 블루투스 연결** 

![스크린샷 2024-03-27 151212](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/935c7d5f-0812-4e21-b86c-5eab7396743a)     

   
스마트폰에 “Serial Bluetooth terminal”를 설치하고 esp32보드와 연결한다.


**2. 코드작성**
<pre>
#include "BluetoothSerial.h"

//#define USE_PIN // Uncomment this to use PIN during pairing. The pin is specified on the line below
const char *pin = "1234"; // Change this to more secure PIN.

String device_name = "WOONG-Slave"; //장치 이름 설정

#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)
#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it
#endif

#if !defined(CONFIG_BT_SPP_ENABLED)
#error Serial Bluetooth not available or not enabled. It is only available for the ESP32 chip.
#endif

BluetoothSerial SerialBT;

void setup() {
  Serial.begin(115200); //초당 115200 비트씩 전송
  SerialBT.begin(device_name); //Bluetooth device name
  Serial.printf("The device with name \"%s\" is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str());
  //Serial.printf("The device with name \"%s\" and MAC address %s is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str(), SerialBT.getMacString()); // Use this after the MAC method is implemented
  #ifdef USE_PIN
    SerialBT.setPin(pin);
    Serial.println("Using PIN");
  #endif
}

void loop() {
  if (Serial.available()) {
    SerialBT.write(Serial.read()); // SerialBT에 데이터가 있으면 그 값을 받아 블루투스에 보냄 (임시저장)
  }
  if (SerialBT.available()) {
    Serial.write(SerialBT.read()); //.블루투스bt에 데이터가 있으면 그 값을 serial에 보냄 (무선으로 들어온 데이터가 저장되있는 레지스터)
  }
  delay(20);
}
</pre>         

* 자신의 esp보드를 블루투스에서 쉽게 찾기 위해 이름을 설정한다 (String device_name = "WOONG-Slave"; //장치 이름 설정)
* 장치 간 **전송 속도를 115200으로 설정**한다. (Serial.begin(115200); //초당 115200 비트씩 전송)
* void loop() 함수에 두 장치의 데이터를 **서로 공유하기 위한** 코드를 작성한다. (위 void loop() 함수 참고)     

**3.실습 결과**

https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/15d70839-b98e-4f68-a1ae-a212d05fb195   


코드를 컴파일 시킨 후 프로그램 상단 도구-> 시리얼 모니터를 클릭한 후 **핸드폰과 보드 간 통신이 되는 것**을 확인한다.   
 * 주의사항 : set up() 코드 맨 윗 줄 전송 속도와 시리얼 모니터 우측 **전송 속도를 꼭 동일하게 설정**해야한다.


## 3-2) RGB 모듈 제어 실습
**1. RGB 모듈 연결**    
* 실습 준비물 ESP32, ESP32 확장실드, RGB LED 모듈, 점퍼 케이블
![스크린샷 2024-03-27 163719](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/1f9bcf76-f576-4f91-855d-f0c2771616e3)      
점퍼 케이블을 사용해 RGB LED 모듈를 확장 실드에 연결한다.
* 주의 사항: 위 사진 우측을 따라서 RGB모듈과 실드 간 와이어 연결을  핀 번호를  정확히 확인하여 연결시킨다.

 **2. 코드 작성**
<pre>
#define RED_PIN 4   // 빨간색 핀
#define GREEN_PIN 15 // 초록색 핀
#define BLUE_PIN 2  // 파란색 핀

void setup() {
  pinMode(RED_PIN, OUTPUT);
  pinMode(GREEN_PIN, OUTPUT);
  pinMode(BLUE_PIN, OUTPUT);
  
  // 모든 핀을 HIGH로 설정하여 LED를 꺼진 상태로 초기화합니다.
  digitalWrite(RED_PIN, HIGH);
  digitalWrite(GREEN_PIN, HIGH);
  digitalWrite(BLUE_PIN, HIGH);
}

void loop() {
  // 빨강
  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 255);
  delay(1000);

  // 초록
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 0);
  analogWrite(BLUE_PIN, 255);
  delay(1000);

  // 파랑
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 0);
  delay(1000);

  // 백색
  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 0);* 
  analogWrite(BLUE_PIN, 0);
  delay(1000);

  // 끄기
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 255);
  analogWrite(BLUE_PIN, 255);
  delay(1000);
}
</pre>


**3.실습 결과**      


https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/bd59f4ef-cecc-45da-be53-404c150ded06    

코드를 따라 RGB모듈이 **1초 간격으로 설정한 4개의 색으로 돌아가면서 바뀌는 것**을 확인할 수 있다.



## 3-3) BLE 방식의 데이터 송수신 실습 (BLE를 통해 RGB LED의 색을 바꿔보자)
**1. 코드 작성**
<pre>
//라이브러리를 가져옵니다.
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>
//서비스와 특성에 대한 UUID를 정의합니다.
#define SERVICE_UUID        "4fafc201-1fb5-459e-8fcc-c5c9c331914b"
#define RGB_CHARACTERISTIC_UUID "beb5483e-36e1-4688-b7f5-ea07361b26a8"
#define NOTYFY_CHARACTERISTIC_UUID "d501d731-f0f9-4121-a7f6-2c0f959f1583"
//RGB LED에 사용될 핀 번호를 정의합니다
#define RED_PIN   4
#define GREEN_PIN 15
#define BLUE_PIN  2
//BLE 관련 객체를 선언합니다.
BLEServer *pServer; //BLE 서버 객체
BLEService *pService; // BLE 서비스 객체
BLECharacteristic *pRGBCharacteristic = NULL; //BLE 특성 객체
BLECharacteristic* pCharacteristic = NULL; //BLE 특성 객체
//RGB 값을 저장할 변수들을 초기화합니
int redValue = 0;
int greenValue = 0;
int blueValue = 0;
//BLE 특성에 대한 콜백 클래스를 정의합니다.
class MyCallbacks : public BLECharacteristicCallbacks {
  //특성의 값을 읽어와 RGB 값을 파싱하고 LED를 제어합니다.
  void onWrite(BLECharacteristic *pCharacteristic) {
    String value = pCharacteristic->getValue().c_str(); //특성의 값을 문자열로 읽어옵니다.

    // 값이 유효한 경우에만 처리
    if (value.length() > 0) {
      // RGB 값을 파싱하여 각각의 변수에 저장
      int delimiterPos1 = value.indexOf(',');
      int delimiterPos2 = value.lastIndexOf(',');

      if (delimiterPos1 != -1 && delimiterPos2 != -1 \
             && delimiterPos2 < value.length() - 1) {
        redValue = value.substring(0, delimiterPos1).toInt();
        greenValue = value.substring(delimiterPos1 + 1, delimiterPos2).toInt();
        blueValue = value.substring(delimiterPos2 + 1).toInt();

        // RGB 값을 LED의 밝기로 변환하여 제어합니다.
        analogWrite(RED_PIN, 255 - redValue);
        analogWrite(GREEN_PIN, 255 - greenValue);
        analogWrite(BLUE_PIN, 255 - blueValue);
      }
    }
  }
};

void setup() {
  // BLE 초기화하고 이름을 "RGB LED Control"로 설정합니다
  BLEDevice::init("RGB LED Control");
  pServer = BLEDevice::createServer();
  pService = pServer->createService(SERVICE_UUID);
  
  // RGB 특성 생성 및 설정
  pRGBCharacteristic = pService->createCharacteristic(
    RGB_CHARACTERISTIC_UUID,
    BLECharacteristic::PROPERTY_WRITE
  );  
  pRGBCharacteristic->setCallbacks(new MyCallbacks());

  // Notify/Indicate 특성 생성 및 설정
  pCharacteristic = pService->createCharacteristic(
                      NOTYFY_CHARACTERISTIC_UUID,
                      BLECharacteristic::PROPERTY_NOTIFY |
                      BLECharacteristic::PROPERTY_INDICATE
                    );
    // Create a BLE Descriptor
  pCharacteristic->addDescriptor(new BLE2902());

  // 서비스를 서버에 추가
  pService->start();

  // BLE 광고 시작
  BLEAdvertising *pAdvertising = pServer->getAdvertising();
  pAdvertising->start();

    // 모든 핀을 HIGH로 설정하여 LED를 꺼진 상태로 초기화합니다.
  digitalWrite(RED_PIN, HIGH);
  digitalWrite(GREEN_PIN, HIGH);
  digitalWrite(BLUE_PIN, HIGH);
}

void loop() {
  // RGB 값을 16진수 형태로 변환하여 Notify
  char hexValue[8]; 
  sprintf(hexValue, "#%02X%02X%02X", redValue, greenValue, blueValue);
  //Notify 특성의 값을 hexValue로 설정합니다.
  pCharacteristic->setValue(hexValue); 
  pCharacteristic->notify(); //Notify를 통해 값을 전달합니다.

  delay(100);  // 알림 간격을 조절할 수 있습니다.
}

</pre>     
 
**2. “nRF Connect for Mobile” APP을 설치 후 연결/조작**    
![스크린샷 2024-04-02 180208](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/1854af39-100c-4b92-b08f-e4fffc4a4891)

* “nRF Connect for Mobile” APP을 설치한다.
* 우측 상단 SCAN을 누른 후 RGB모듈을 CONNECT한다.
* Unknown Characteristic 오른쪽 위를 향한 화살표를 누른 후 색을 바꾸기 위해 255,0,0을 입력하고 text로 바꾸면 된다.

**3. 실습 결과**   
  
![KakaoTalk_20240402_173545181](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/865bd2e7-aea7-48be-8a8b-84032fd72862)





![KakaoTalk_20240402_175641099](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/32ef53e4-1a61-40fc-ae3d-971498b5a88e)    

앱 화면에서 **#FA0000 으로**바뀐 것을 확인할 수 있고 **RGB전구의 색이 빨간색**으로 바뀐 것을 확인할 수 있었다. 


# 4. 느낀점
4주차 강의에선 블루투스에 관한 정보와 블루투스 기술을 활용해 모듈을 외부 장치로 조작하는 실습을 해보았다. IOT의 핵심 기능 중 하나인 원격 통신을 직접 세팅하고 조작해보니 매우 흥미로웠다. 우리가 이제껏 쓰는 블루투스가 CLASSIC,BLE로 나뉘어 지는 것도 이번 강의를 통해 처음 알았다. 실습 간 애로 사항으로 첫 번째 실습과 세 번째 실습이 ESP32보드와 IOS호환 문제로 애를 먹었다. 원인이 무엇인지 구글링을 해보며 해결 방안을 찾아보았지만 끝내 찾지 못했다. 그래도 안드로이드 기반의 핸드폰으로 실습 결과는 성공적으로 확인하여 의미있는 시간이였다. 
