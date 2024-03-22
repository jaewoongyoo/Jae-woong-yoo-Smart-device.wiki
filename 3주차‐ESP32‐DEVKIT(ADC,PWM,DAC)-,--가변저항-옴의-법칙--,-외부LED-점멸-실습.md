# 목차   
**1.ESP32‐DEVKIT(ADC,PWM,DAC)**

* 1-1) DEVKIT
* 1-2) GPIO
* 1-3) ADC/DAC/PWM


**2. 가변저항,옴의 법칙**
* 2-1) 가변저항
* 2-2) 옴의 법칙


 **3.외부LED점멸 실습**
*  3-1) 외부 LED를 점멸 
*  3-2) analogWrite 함수를 적용 
*  3-3) 버튼 모듈을 사용하여 ON/OFF 조작
*  3-4) 가변저항모듈을 연결하여 밝기 조절    
  
**4.느낀점**


# 1. ESP32- DEVKIT 
## 1-1) DEVKIT
![DEVKIT](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/90dd0832-7f4e-4098-ad8c-93e08a5efbc4)

* ESP32 DEVKIT에선 EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39)을 제외한 모든 핀을 디지털 출력으로 사용할 수 있다.   
  DEVKIT은 브레드보드와 전용 확장 실드에 장착할 수 있으며 양 쪽의 GPIO 핀에 점퍼 와이어를 사용해 다양한 모듈들과 장치를 연결하여 다양한 기능을 시도해볼 수 있다.  
## 1-2)  GPIO
* GPIO란 "general-purpose input/output"의 줄임말로 입력이나 출력을 포함한 동작이 사용자에 의해 제어될 수 있는 디지털 신호 핀이다.   
  따라서 GPIO핀을 통해 장치들을 연결하여 사용자가 직접 기능들을 제어하고 조작할 수 있다.
    
## 1-3) ADC/DAC/PWM   
   ### ADC

 "Analog to Digital Converter"의 줄임말로 아날로그 디지털 변환기를 뜻한다.   
   ADC는 연속적인 아날로그 신호를 0과 1로 구성된 디지털 신호로 바꾸는 장치 또는 회로이다.   
   ADC의 과정은 아날로그 신호를 받은 후 아래와 같은 과정으로 진행 된다. Sampling(표본화) ->Quantization(양자화) -> Coding(부호화)
   
   ![표본화](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/92ee41e5-107a-4b93-a0ac-a77a95ce0e8b)   
1.  아날로그 신호를 **일정한 간격으로 샘플링** 하는 과정

    
![스크린샷 2024-03-23 001922](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/0ca83f27-7c1d-44bb-ba70-99abe235c8b1)   

 2. 아날로그 데이터를 **수치화 할 수 있는 값으로 근사**하여 점으로 표현

![스크린샷 2024-03-23 001952](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/e49924b6-8e50-4b55-83d9-9fee44d5eedc)   
 3. 아날로그 신호의 근사치를 **2진수의 형태로 회로가 읽고 저장할 수 있도록 디지털 신호로 변환**   

###  DAC / PWM
![PWG](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/1467ff09-1ec2-43c1-8db7-55189a9e2116)

* DAC (Digital-to-Analog Converter)  
디지털 신호를 아날로그 전압 신호로 변환하며 출력한다. 
* PWM (Pulse Width Modulation)   
디지털 출력을 통해 아날로그 회로를 제어하는 방식을 말한다. 

#  2.가변저항과 옴의 법칙
## 2-1) 가변저항   

![가변저항](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/16619b15-787c-460d-9bda-a9e6dea90d81)    

전자 회로에서 **저항값을 임의로 바꿀 수 있는 저항기**이며 가변저항을 사용하여 저항을 바꾸면 전류의 크기도 바뀌게 된다. ex) 저항기의 회전을 통해 연결된 전구의 밝기 조절   

## 2-2) 옴의 법칙   
![옴의 법칙](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/9f514ff9-52bd-4b66-8d9d-c9a52a75c972)



도체의 두 지점 사이에 나타나는 전위차에 의해 흐르는 전류의 세기(I)는 전압(V)에 비례하고, 저항(R)에 반비례 한다는 이론

# 3.외부 LED 점멸 실습
## 3-1) 외부 LED를 점멸시켜보자
* 준비물: ESP32, ESP32 확장 실드 , led 모듈, 점퍼 케이블   


### 1.보드 연결
![외부 LED](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/a514fe56-33eb-43a1-b6a6-03d2134ef7c1)     
**확장실드에 보드를 꽂은 뒤 위와 같이 점퍼와이어를 사용해 외부LED모듈을 연결한다.**    
* **연결 시 주의사항** :꼭 외부LED 모듈을 실드에 있는**D4**에 연결 , 보드와 모듈 간 점퍼 케이블을 **S,G.V 양 쪽 동일**하게 연결시킨다.
### 2.코드 작성
<pre>
<code>
const int ledPin = 4; //led 핀 번호 설정
// setup함수는 리셋을 누르거나 보드에 전원을 공급할 때 한 번 실행
void setup() {
  pinMode(ledPin, OUTPUT); //ledpin을 출력으로 설정
}

// loop 함수는 전원이 꺼질때까지 계속해서 실행
void loop() {
  digitalWrite(ledPin, HIGH); //ledPin에 HIGH값 쓰기
  delay(1000);                     // 1초 기다리기
  digitalWrite(ledPin, LOW);  //ledPin에 Low값 쓰기
  delay(1000);                     // 1초 기다리기              
}
</code>
</pre>
### 3.실습 결과 확인

https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/5b6663d9-ccc5-4d76-883a-d30bba153fdc



    
 
* loop() 코드에서 설정한 것을 따라 **1초 간격으로 LED가 ON/OFF를 반복**하는 것을 확인했다.

## 3-2) analogWrite 함수를 적용해보자
* 준비물: (3-1)과 동일    


### 1.코드 작성
<pre>
<code>
// LED 핀 번호
const int ledPin = 4; // 4는 GPTO4에 해당
void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // LED 밝기 증가
  for(int i = 0; i <= 255; i++) {
    // PWM으로 LED 밝기 변경
    analogWrite(ledPin, i);
    delay(15);
  }
  // LED 밝기 감소
  for(int i = 255; i >= 0 ; i++) {
    // PWM으로 LED 밝기 변경
    analogWrite(ledPin, i);
    delay(15);
  }                  
}
</code>
</pre>
### 2.실습 결과 확인

https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/93281ae3-fbe3-4245-9f3d-464dfc603aaa    

* analogWrite 함수는 **PWM방식**을 사용하기 때문에 loop()코드에서 설정한 것에 따라 0~>255 -> 255~>0 값을 적용시켜 LED의 밝기가 **자연스럽게 증가/감소를 반복**되는 것을 확인했다.


## 3-3) 버튼 모듈을 사용하여 ON/OFF 조작
* 준비물: ESP32, ESP32 확장 실드 , led 모듈, 점퍼 케이블, 버튼 모듈
### 1.추가 버튼 모듈 연결 


![QJXMS](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/b8b7da7b-12a2-466a-966d-56e2927c1407)      

            
**실드에 점프 와이어를 사용하여  버튼 모듈를 연결한다.**    
* **연결 시 주의사항** : 버튼 모듈을 실드에 있는 **D33**에 연결



### 2.코드 작성

<pre>
<code>
const int buttonPin = 33; // 버튼 핀의 번호
const int ledPin = 4; // 4는 GPTO4에 해당
int buttonState = 0; // 버튼 상태를 읽기 위한 변수

void setup() {
  // LED 핀을 출력으로 초기화
  pinMode(ledPin, OUTPUT);
  // 푸시버튼 핀을 입력으로 초기화
  pinMode(buttonPin, INPUT);
}

void loop() {
  // 버튼의 상태를 읽습니다.
  buttonState = digitalRead(buttonPin);
  // 버튼이 눌렸는지 확인합니다. 그렇다면 buttonState는 Low입니다.
  if(buttonState == LOW) {
    //LED 켜기
    digitalWrite(ledPin, HIGH);
  } else {
    // LED 끄기
    digitalWrite(ledPin, LOW);
  }                  
}
</code>
</pre>


### 3.실습 결과 확인

https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/45ad353f-a387-4e5b-933e-1302d1a98e39


 * 추가로 **버튼 핀의 위치**를 입력하는 코드와 버튼 인식을 하는 코드를 설정하여 **버튼을 누르면 켜지고 떼면 꺼지는 것**을 확인했다.


## 가변저항모듈을 연결하여 밝기 조절
* 준비물: ESP32, ESP32 확장 실드 , led 모듈, 점퍼 케이블, 버튼 모듈    

### 1.추가 가변저항모듈 연결 
  
![image](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/9a0da77a-1e89-49ca-a59f-d7673692dc44)         
      
**실드에 점퍼 와이어를 사용해 가변저항모듈을 연결한다.**    
* **연결 시 주의사항** : 가변저항모듈을 실드에 있는 **D34**에 연결

### 2.코드 작성    
<pre>
<code>
//가변저항 모듈은 GPIO 34(아날로그 ADC1_CH6)연결
const int potPin = 34;
//LED 모듈은 GPIO 4에 연결
const int ledPin = 4;
//가변저항 값을 저장하기 위한 변수
int potValue = 0;

void setup()
{
  pinMode(potPin, INPUT);
  pinMode(ledPin, OUTPUT);
}

void loop()
{
  //가변저항 값을 읽음
  potValue = analogRead(potPin);
  analogWrite(ledPin, map(potValue, 0, 4095, 0, 255));
  delay(10);
}
</code>
</pre>   
### 3.실습 결과 확인
https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/c75ecbea-0647-45f4-a63c-9f7422d5607a    

코드에서 설정한 것 처럼 **아날로그 입력은 0~4095값을 리턴** 시키며 **가변저항모듈을 회전 시킬 때 밝기가 조절**되는 것을 확인했다.
   
# 4.느낀점
3주차 강의를 들으며 ESP32의 GPIO의 기능들에 대해 자세히 배울 수 있었다. 사전 지식이 없었던 터라 PWM, DAC와 같은 출력 방식의 원리를 이해하는 데 어려웠지만 보고서를 쓰고 실습을 해보며 원리가 이해되기 시작하니까 점점 스디바 실습 강의가 재밌어지기 시작했다. 무엇보다 보드에 여러 외부 모듈을 연결하고 모듈을 작동 시키기 위해 코드를 작성하고 해석하며 결과 까지 직접 확인한 과정이 너무나 유익한 시간이였던 것 같다.


 

















   
   
   
  
 
 







