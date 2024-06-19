# 목차           
**1. AWS**          
* 1-1) AWS란?
* 1-2) AWS의 장점   

**2. NTP**    
* 2-1) NTP란?
* 2-2) 동작원리    
* 2-3) 계층 구조     
* 2-4) 장점


**3. 실습**
* 3-1) 아두이노 클라우드 활용
* 3-2) OLED 디스플레이에 문자를 출력
* 3-3) NTP 정보를 활용하여 디지털 시계 구현      
      
**4. 후기**  


# 1. AWS  
## 1-1) AWS란?     
![스크린샷 2024-05-22 150303](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/84effcf1-6524-43dc-a3f4-66a7dd04bc58)        
       
**AWS는 미국의 아마존 기업에서 제공하는 클라우드 서비스로 컴퓨팅, 스토리지, 데이터베이스와 같은 인프라 기술부터 기계 학습 및 인공 지능, 데이터 레이크 및 분석, 사물 인터넷 등의 새로운 기술까지 다른 클라우드 공급자보다 훨씬 더 많은 서비스와 서비스 내 기능을 제공한다. 이를 통해 더 빠르고, 쉽고, 경제적으로 기존 애플리케이션을 클라우드로 이동하고 상상할 수 있는 거의 모든 것을 구축할 수 있다.**          
     
## 1-2) AWS의 장점
* **1.  저렴한 비용 : 'Pay as you go' 방식**
* **2.  속도 및 민첩성 개선 : 데이터 센터 운영 및 유지관리에 비용 투자 불필요**      
* **3.  민첩성, 즉각적 융통성 : 설치가 빠르고 관리가 편함**     

     
# 2. NTP
## 2-1) NTP란? 
![스크린샷 2024-05-22 171653](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/411711a7-b992-4d9e-b8e6-a2a15026e418)        
       
* **정의: NTP (Network Time Protocol)는 네트워크를 통해 컴퓨터 시스템 간의 시간을 동기화하는 프로토콜이다.**          
## 2-2) 작동 원리      
**1. NTP는서버와 클라이언트 간의 시간 정보를 주고 받아 시간을 동기화**       
**2. NTP 서버는 정밀한 원자 시계 또는 GPS를 통해 정확한 시간을 유지**      
**3. 클라이언트는 주기적으로 NTP 서버에 접속하여 시간 정보를 갱신**
         
## 2-3) 계층 구조
      
![스크린샷 2024-05-22 172225](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/09ab688f-d09f-466c-a9aa-fb8204fe51e1)        
       
**1. Stratum 0: 원자 시계, GPS 등 절대시간을 제공하는 장치**         
**2. Stratum 1: Stratum 0 장치와 직접 연결 된 NTP 서버**          
**3. Stratum 2: Stratum 1 서버와 동기화 된 서버들**           
    
이러한 방식으로 Stratum 15 까지 존재한다.            
        
## 2-4) 장점     
**1.데이터의 손실방지**      
**2.로그의 대한 분석효율 상승**        
**3. 예약된 작업의 실행불가 상황 방지**








# 3.실습 
## 3-1) 아두이노 클라우드 활용
### 1. 준비물  
![1](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/a9ebc25e-6f41-439c-a3c5-97bf2e082c8d)      
### 2. 보드 세팅
![2](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/1dfe89cc-15e4-4e8a-a9be-082e01cbc3fa)     
### 3.아두이노 클라우드 설정   
**1."https://cloud.arduino.cc/"에 접속 후 로그인, 오른 쪽 상단 빨간 원 부분 클릭**   
      

![3](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/5ead5a62-7362-44ce-9328-051729c37e53)     
     

**2. Thing tab에서 “CREATE THING” 버튼을 클릭**    
    
![4](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/a3fd81da-614a-4ee8-95aa-341b125769bc)      
      
**3. 프로젝트의 이름을 입력 그리고 “ADD VARIABLE” 버튼을 클릭**          
   
 
![4](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/69b0331a-08b8-43ce-b0bd-f018bc294d6a)         
     
**4. LED 상태를 제어하기 위한 led_state 변수 추가**   

   
 
![5](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/de596dbf-0d26-432e-842f-4f191ec9395a)
              
           

![5-5](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/10659223-a2b5-4a7f-9a3d-7bf13ca8621f)            


     
**5. 온습도 센서를 모니터링하기 위한 temperature변수 추가**      


![6](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/d74c0111-bc2f-4f2d-ab49-b1a8626367b0)              
       
![6-5](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/b98e931e-2cc7-4ce0-8cc5-9d0b95ab6581)          
       
    
**6. 우측 상단 “Select Device” 버튼을 클릭 , “SET UP NEW DEVICE”를 선택한 뒤, “Set up a 3rd Party device”를 클릭**

![7](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/ed86cd22-8a1c-4196-b0ad-77c4864f9eb3)         
    
**7. ESP32를 선택, 드롭다운 메뉴에서 “DOIT ESP32 DEVKIT V1”을 선택, 디바이스 이름 설정**
 
![8](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/e55a2dde-35e9-4e4a-a494-db8ff6d871d5)         
    
**8. “Device ID”와 “Security Key” 확인. “Security Key”는 이 화면에서만 조회가능**       
      
![캡처](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/63531a84-7ca0-4b55-8cc5-116cae48b789)       
      
**9. 우측 하단 네트워크 클릭 후 네트워크 설정 및 security key 입력**               

![1](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/8cdcb46b-a324-4bcd-b43e-23997fc7609b)      
         

**10. 스케치 베너에서 코드 업로드**          
     
![스케치](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/41fe86aa-aa5c-49ca-b6bb-4876181c429a)             
    
**<주의 사항>**         
**아래와 같은 메세지가 뜰 경우 Create Agent가 설치되어 있지 않은 것이기 때문에 하단 Learn more 클릭 후 설치**         
     

![스케치 2](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/d147da37-7cc6-4478-b55e-87db9840a2f5)      
       
**11. 좌측 Dashbord 배너 클릭 후 설정**      
![A](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/f0e82ad3-74ac-4167-ba17-02cfd3f450f6)           
       
**12. 해당 대쉬보드 클릭 후 위젯 추가 방법**        
 

 
![b](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/b5f94536-5e07-4a38-b6a2-ab36a6167d9b)      
         
       
**13.스위치, 차트 위젯 추가**      
       
![c](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/c272abe4-9ae8-41df-8224-5402634417e1)     
       

![d](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/99fbf307-cb47-49d1-9802-a10b6548cb20)


       
### 코드 작성     
```
#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23;
int dh11_pin = 13;

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT);
  dht.begin();
  // Initialize serial and wait for port to open:
  Serial.begin(9600);
  // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
  delay(1500);

  // Defined in thingProperties.h
  initProperties();

  // Connect to Arduino IoT Cloud
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  /*
     The following function allows you to obtain more information
     related to the state of network and IoT Cloud connection and errors
     the higher number the more granular information you’ll get.
     The default is 0 (only errors).
     Maximum is 4
  */
  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();
  // Your code here
  // Read temperature as Celsius (the default)
  temperature = dht.readTemperature();

  // Check if any reads failed and exit early (to try again).
  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }
  
  Serial.print(F("Temperature: "));
  Serial.println(temperature);
  
  delay(1000);
}

/*
  Since LedState is READ_WRITE variable, onLedStateChange() is
  executed every time a new value is received from IoT Cloud.
*/
void onLedStateChange()  {
  // Add your code here to act upon LedState change
  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH);
  }
  else {
    digitalWrite(led_pin, LOW);
  }
```           
4.실습 결과        
       
![KakaoTalk_20240528_215158540](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/2a600ec5-15a7-4de1-b769-612cbaf7b7df)               
     

![KakaoTalk_20240528_215221253](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/0167878d-3da6-4754-aad9-f528944af418)            
     

* 코드를 클라우드에서 컴파일 시키면 설정해둔 위젯에 측정값이 출력되는 것을 확인할 수 있었다.

    

## 3-2) OLED 디스플레이에 문자를 출력   
### 1. 준비물      
![9-1](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/3157791f-84e9-4e33-bbc1-e3d350022e07)

### 2. 보드 세팅      
![9-9-](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/c5fb9016-59e9-4173-b50c-baf3faf5bd77)

### 3. 라이브러리 설치   
![9-3](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/cb0e2315-1df8-465a-81d6-113bbd752d32)
       
      
* Adafruit_SSD1306 라이브러리와 Adafruit_GFX 라이브러리 두 가지 라이브러리를 검색 후 설치       
    

### 4. 코드 작성     
```
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");

  display.display();
  delay(2000);
}
```        
### 5. 실습 결과      
    
![KakaoTalk_20240522_165215921](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/9737ef79-6bb6-4831-b31c-8b014840577d)       
        
* 코드를 컴파일 하게 되면 위 코드에서 설정한 것과 같이 OLED 화면에 "Hello world"가 뜨는 것을 확인할 수 있다.      
     
## 3-2) NTP 정보를 활용하여 디지털 시계 구현
### 1. 코드 작성      
```
#include <WiFi.h>  // WiFi 통신을 위한 라이브러리
#include <time.h>  // 시간과 관련된 함수를 위한 라이브러리

#include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "Your_SSID";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "Your_Password";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}


void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();
  delay(1000);
}
```

* configTime() , NTP 서버로 칩셋의 시간을 변경하는 코드 -> 41번째 줄       
* 현재 시간을 tm구조체로 변환 시키는 구조 -> 49번째 줄        

### 2. 실습 결과 


       
![KakaoTalk_20240522_165216329](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/2fa978ae-a289-4252-a7e0-96898fecf49c)   

* 코드를 업로드 시키게 되면 OLED화면에 실시간 시간이 출력되는 것을 확인할 수 있었다.       
     
   
# 후기       
이번 주엔 아두이누 클라우드와 NTP를 활용하는 실습을 해보았다. 이번 실습을 통해 아두이노 IDE의 광대한 기능을 체감할 수 있었다. 여러 차례 해왔던 센서의 데이터 측정값을 외부 데이터베이스에서 확인할 수 있었고 무엇보다 완성도 있는 클라우드에서 위젯을 통하여 보기 쉽게 확인할 수 있었던 것이 좋았다. 두번째로 NTP를 활용하여 LED센서에 문자와 실시간 시간을 출력하는 실습은 지금까지 했던 ESP32 모듈을 활용했던 실습 중에서 제일 재밌었다. 코드도 간편하긴 했지만 이번 학기 자바스크립트를 배우면서 실시간으로 시간을 출력하는 코드를 배우고 있기 때문에 코드를 이해하는 데 도움이 많이 되었다.

        
       



       


