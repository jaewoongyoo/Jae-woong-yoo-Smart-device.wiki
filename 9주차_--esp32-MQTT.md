# 목차           
**1. IOT (사물인터넷) 프로토콜**          
* 1-1) 정의
* 1-2) 유형

 
**2. MQTT**
* 2-1) MQTT란         
* 2-2) Broker와 Topick
* 2-3) MQTT의 특징         
* 2-4) MQTT의 장점      

**3. 실습**
* 3-1) 초음파 센서 거리측정
* 3-2) 초음파 센서 데이터를 발행하는 Publisher 만들기
* 3-3) 능동 부저 연결 
* 3-4) 능동 부저 MQTT Subcriber 실습     
     
**4. 실습**     

      
# 1. IOT (사물인터넷) 프로토콜      
## 정의
* IoT 통신 프로토콜은 디바이스 간의 원활한 소통을 가능케 하는 언어로 작용      
* IoT 생태계 전체의 기본을 이루며 디바이스 간 데이터 교환의 원할한 흐름을 보장        
## 유형   
### 1.무선 통신 프로토콜                
    
     
1. 무선 메쉬 네트워크를 위한 **Zigbee, Z-Wave**  
2. 로컬 연결을 담당하는 **Bluetooth 및 BLE**             
3. 원격 지역에서의 연결을 강조하는 **LoRa**      
4. 고속, 저지연 통신을 가능케 하는 **5G, NB-IoT**       

### 2. 유선 통신 프로토콜       
1. 경량성과 효율성을 강조하는 비동기 통신을 하기 위한 **MQTT**     
2. 제한된 환경에 최적화된 REST 기반의 프로토콜인 **CoAP**         
3. 메세지 전송을 위한 XML기반의 프로토콜인 **XMPP**     
4. 웹 기술을 기반으로 하는 통신 프로토콜인 **HTTP/HTTPS**


       
       
           

# 2.MQTT
##  2-1) MQTT란          
![MQTT-Broker-structure](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/af79015e-73e6-42b2-bf29-e7559ebd0135)        

* "Message Queuing Telemetry transport"의 줄임말 저대역폭 환경에서 원격 측정을 위해 설계된 경량 발행-구독 메시징 프로토콜이다         

## 2-2) Broker와 Topick
**1. Broker**         
**정의**: MQTT 브로커는 여러 클라이언트 간의 메시지를 조정하는 백엔드 시스템을 말한다.      
**역할**  :   
* MQTT 클라이언트 권한 부여 및 인증          
* 추가 분석을 위해 다른 시스템으로 메시지 전달      
* 누락된 메시지 및 클라이언트 세션 처리            

**2. Topic**    
* Pub와 Sub는 토픽을 기준으로 작동한다. 토픽은 슬래시(/)를 이용해서 계층적으로 구성할 수 있어서 대량의 센서 기기들을 효율적으로 관리 할 수 있다.
 
##  2-3) MQTT의 특징   
**1.사물인터넷에 최적화 된 프로토콜**      
* 무선으로 네트워크에 연결된 비교적 단순한 기기들 간의 간단한 소통을 목적으로 만들어진 만큼 리소스를 매우 적게 요구함
* 헤더가 작게는 단 2바이트일 정도로, HTTP와는 비교도 안되게 작음
          
              
**2. 연결지향적**         
* 연결이 끊어지면 재접속 가능
* Live 라는 하트비트와 Topic 에 발행되는 메세지를 통해 연결을 유지하고 메세지 송수신을 하게 됨     

**3. 브로커를 통한 통신**
* MQTT의 발행-구독 메시징 패턴은 오로지 브로커를 통해서만 통신할 수 있으며 개설된 Topic에 메세지를 발행하면 해당 Topic을 구독하는 클라이언트들에게 메세지를 발행 
  할 수 있다.               
* 1:1, N:N(다수) 통신 모두 가능             
            
**4.QOS(Quality of Serivece)**       
     
MQTT 클라이언트에 발행물을 전달하는 것에 대해 세 개의 서비스 품질(QoS)을 제공한다.       
* **QoS=0**  : 가장 빠른 전송 모드, 이 모드는 "실행 후 삭제"라고도 한다.     
* **QoS=1**  : 기본 전송 모드 (송신자가 수신확인을 수신하지 않는 경우, 메시지는 수신확인이 수신될 때까지 DUP 플래그가 설정되어 다시 송신된다.)        
* **QoS=2**  : 가장 안전하지만 가장 느린 전송 모드, 메시지가 송신자에서 삭제되기 전에 송신자와 수신자 사이에 최소 두 쌍의 전송이 발생

    
**5. 메세지 유형**   
* 연결하기 : 서버와의 연결을 기다린 다음, 노드 간 링크를 생성
* 연결 끊기 : MQTT 클라이언트가 해야 할 일을 기다리고 인터넷 프로토콜 스위트 세션의 연결이 끊어지기를 기다림
* 발행하기 :  MQTT 클라이언트에 요청이 전달된 직후 어플리케이션 스레드에 즉시 반환       

**6.다양한 언어의 클라이언트 지원**     
* C/C++/Java/Node.js/Python/Arduino 등 여러 종류로 브로커와 라이브러리가 존재

## 2-4) MQTT의 장점       
1. 발행/구독 구조를 사용해 N:N(다수) 전송이 용이           
2. QoS(Quality of Service)를 통해 메시지 전송을 보증        
3. 메세지 전송 후 전송한 메시지를 바로 삭제하지 않고 메시지 전송이 완료되었다는 패킷을 기다리기 때문에 전송에 실패한 메세지를 주기적으로 재전송 할 수 있음        
4. 작은 패킷 크기로 인해 오버헤드가 적고 저전력 환경에서도 동작이 가능


# 3.실습
##  3-1) 초음파 센서 거리 측정
### 1. 준비물     


![실습1 ](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/cef4a573-e2f5-4e79-aa20-f1efbe407a3e)

### 2. 초음파 센서 연결    
 
![실습 2](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/b4c258e1-5d96-4bc6-807d-a269f31d81ef)

### 3. 코드 작성
<pre>
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}           
</pre>                
           
*  초음파센서Triger 핀은 Output, Echo 핀은Input으로 설정 - 1.2번 code      
*  Triger 핀으로 초음파를 송신, echo 핀에 수신된 초음파 시간을 측정  - 17번, 21번 code     
*  시간에 따른 거리 계산 코드 -24번 code
### 4.실습 결과       
![실습결과 1](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/fb6a2fd2-3054-4772-ba5e-9173385108bd)          

코드를 컴파일 시키면 시리얼 모니터에 물체와 초음파 센서 모듈의 거리가 1초 간격으로 측정되는 것을 확인할 수 있었다.

## 3-2) 초음파 센서 데이터를 발행하는 Publisher 만들기
### 1. 라이브러리 설치
![실습 3](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/75553874-1044-4acd-ad3e-1acbed1865a3)         
          
“PubSubClient by Nick O’Leary”를 검색하고 설치한다.        
### 2. 코드작성
<pre>
#include <WiFi.h>          //Wi-Fi 연결 관련 라이브러리
#include <PubSubClient.h>  //MQTT 프로토콜을 사용하기 위한 라이브러리

// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "Your_SSID";          // 사용하는 WiFi 네트워크 이름 (SSID)
const char* password = "Your_Password";  // 사용하는 WiFi 네트워크 비밀번호

const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883;

WiFiClient espClient;
PubSubClient client(espClient);

long lastMsgTime = 0;

void setup() {
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, mqttPort);

  pinMode(echoPin, INPUT);  // 에코 핀을 입력으로 설정
  // 트리거 핀 초기화
  pinMode(trigPin, OUTPUT);
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
}

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  // 연결이 될 때까지 반복
  while (!client.connected()) {
    Serial.print("MQTT 연결 시도 중...");
    // 랜덤 클라이언트 ID 생성
    String clientId = "ESP32Client-";
    clientId += String(random(0xffff), HEX);
    Serial.print("클라이언트 ID: ");
    Serial.println(clientId);
    // 연결 시도
    if (client.connect(clientId.c_str())) {
      Serial.println("연결됨");
    } else {
      Serial.print("실패, rc=");
      Serial.print(client.state());
      Serial.println(" 5초 후 다시 시도");
      // 5초 대기 후 다시 시도
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  // 클라이언트가 메시지를 처리하고 서버와 연결 유지
  client.loop();

  long now = millis();
  if (now - lastMsgTime > 1000) {  //1초 간격
    lastMsgTime = now;
    // 초음파 센서 값을 읽어옵니다.
    float sensorValue = readUltrasonicSensor();
    char sensorString[8];
    dtostrf(sensorValue, 1, 2, sensorString);
    client.publish("user1/esp32/ultra", sensorString);
  }
}

float readUltrasonicSensor() {
  // 트리거 핀을 10 마이크로초 동안 HIGH로 설정하여 초음파를 발사합니다.
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // 에코 핀에서 펄스의 지속 시간을 측정합니다.
  pinMode(echoPin, INPUT);
  float duration = pulseIn(echoPin, HIGH);

  // 소리의 속도를 기준으로 거리를 계산합니다.(343m/s로 가정)
  float distance = duration * 0.0343 / 2.0;

  return distance;
}

</pre>             
       
* 실습 환경에 맞게 SSID와 PASSWORD를 수정 - 5,6번 code
* MQTT 서버 주소를 설정 - 12번 code    
* MQTT client 객체를 선언하고 wifi가 연결되면 서버와 포트를 클라이언트에 지정 - 15번 code    
* 초음파 센서 값을 "user1/esp32/ultra" 토픽으로 Publish (String 함수 사용) - 84~87번 code     
* MQTT 서버 연결 시에 고유한 Client ID를 생성해주는 코드 - 54번 code

         

### 3.      
**1. IoT MQTT Panel 앱 설치**       

     
![1](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/1f81d5f7-03a5-4ae7-bcd4-490adb368c74)
 
**2. 커넥션 추가 및 대쉬보드 추가**             
   
![2](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/ed140a9b-6a2c-421d-9675-fda35ff95ec5)    

   
![4](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/cfd23e0c-f1d1-47a1-902f-86517c7ea308)        

![3](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/8be636c4-8d82-4213-bef5-a4508227d218)

**3.TEXT.Pannel추가**      
       
![5](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/76186c43-ba60-42db-853c-500fdf9f5d3f)      


### 4.실습 결과        
https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/378dc8a0-bc1f-492b-8acb-1e2b969e2cbf          
  
핸드폰과 초음파 센서간 거리가 멀어지거나 가까워 질 때마다 측정값이 달라지는 것을 핸드폰 화면에서 확인할 수 있었다.
    

## 3-3) 능동 부저 제어      
### 1. 준비물        

![스크린샷 2024-05-08 153435](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/3bb2f7a5-f02e-4008-b88e-d1e443669c68)        
### 2. 능동 부저 모듈 연결     
![실습 9](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/14d12a7b-781f-4499-aa2e-2df67d98b30c)           
    
### 3. 코드 작성      
<pre>
const int buzzerPin = 2; //led 핀 번호 설절
 
void setup (){
  pinMode (buzzerPin,OUTPUT );//buzzerPin 을 출력으로 설정
}
 
void loop (){
  digitalWrite (buzzerPin, HIGH ); //buzzerPin 에 HIGH 값 쓰기
  delay (500 ); // 0.5 초 기다리기
  digitalWrite (buzzerPin, LOW ); //buzzerPin 에 LOW 값 쓰기
  delay (1000 ); // 1 초 기다리기
}
</pre>
          
### 4. 실습 결과        

https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/fdf3b007-a9a9-4735-9a02-0db5dc2f4504          

* 코드를 컴파일 시킨 후 능동부저는 자체적으로 진동체를 가지고 있어 전원만 넣어주면 소리가 나는 것을 확인할 수 있다.       

## 3-4) 능동 부저 MQTT Subcrib 실습
### 1.코드 작성    
```
#include <WiFi.h>
#include <PubSubClient.h>
 
// 다음 변수들을 당신의 SSID와 비밀번호로 대체하세요.
const char* ssid = "Wifi5.0";
const char* password = "102810281028";

// MQTT 브로커 IP 주소를 여기에 입력하세요 (예: "192.168.1.144")
const char* mqtt_server = "test.mosquitto.org";
const int mqttPort = 1883 ;
const char * mqttTopic = "user1/esp32/buzzer"; // 사용자에 맞게 변경
const int buzzerPin = 2 ; // 부저에 연결된 GPIO 핀 번호
 
WiFiClient espClient;
PubSubClient client(espClient);

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}
 
void setup(){
    // 시리얼 통신 초기화
  Serial.begin(115200);
  // Wi-Fi 연결 설정
  setup_wifi();

  client.setServer(mqtt_server, mqttPort);
  client.setCallback(callback);
 
  // 부저 핀을 출력 모드로 설정
  pinMode(buzzerPin,OUTPUT);
}
 
void loop(){
  if(!client.connected()){
    reconnect();
  }
  client.loop();//MQTT 클라이언트를 유지하기 위해 호출
}
 
void callback(char*topic , byte *payload , unsigned int length){
  Serial.print("Receivedmessage: ");
  Serial.print(topic);
  Serial.print(" ");
  for(int i = 0 ; i <length;i++){
    Serial.print((char)payload[i]);
  }
  Serial.println();
 
  if(strcmp(topic, mqttTopic)== 0){
    if(payload[0] == '1'){
     // 부저를 켜는 코드 작성
     digitalWrite(buzzerPin, HIGH); 
    }else if(payload[0] == '0'){
     // 부저를 끄는 코드 작성
     digitalWrite(buzzerPin, LOW); 
    }
  }
}
 
void reconnect(){
  while(!client.connected()){
    Serial.print("Connectingto MQTT Broker...");
   String clientId = "ESP32Client-";
   clientId += String(random(0xffff), HEX);
    if(client.connect(clientId.c_str())){
     Serial.println("Connected to MQTT Broker");
     client.subscribe(mqttTopic);
    }else {
     Serial.print("Failed, rc=");
     Serial.print(client.state());
     Serial.println("Retrying in 5 seconds...");
     delay(5000);
    }
  }
}
```      
### 2.실습 결과      

https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/0f40f8ff-f00e-4d6b-8348-8c9da4b78bbb       
       
      
# 4. 후기
9주차 MQTT를 활용해보며 실습을 해보았다. 이번 시간은 직접적인 실습보단 IOT서비스의 핵심인 MQTT의 대해 공부한 것이 매우 유익했다. 원격 간의 브로커와 클라이언트가 어떤 동작 원리로 메세지를 주고 받고 할 수 있는 지 알 게 되었다. 초음파 센서와 MQTT 앱을 통해 핸드폰으로 초음파 센서의 측정값을 실시간으로 확인 할 수 있던 것이 매우 신기하고 재밌었다. 






