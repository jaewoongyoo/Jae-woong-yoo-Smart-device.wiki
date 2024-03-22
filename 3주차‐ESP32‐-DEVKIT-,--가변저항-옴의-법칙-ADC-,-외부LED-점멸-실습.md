# 목차
## 1. ESP32 DEVKIT과 
* 1-1) DEVKIT
* 1-2) GPIO
* 1-3) ADC/DAC/PWM


## 2. 가변저항,옴의 법칙
* 2-1) 가변저항
* 2-2) 옴의 법칙


## 4. 실습
*  4-1) 외부LED점멸
*  4-2) 코드 수정을 통하여 밝기 조절
*  4-3) 버튼 모듈을 사용하여 ON/OFF 조작
*  4-4) 가변저항모듈을 활용하여 밝기 조절  


# 1. ESP32- DEVKIT 
## 1-1) DEVKIT
![DEVKIT](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/90dd0832-7f4e-4098-ad8c-93e08a5efbc4)

* ESP32 DEVKIT에선 EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39)을 제외한 모든 핀을 디지털 출력으로 사용할 수 있다.   
  DEVKIT은 브레드보드에 장착할 수 있으며 양 쪽의 GPIO 핀에 점퍼 와이어를 사용해 다양한 모듈들과 장치를 연결하여 다양한 기능을 시도해볼 수 있다.  
## 1-2)  GPIO
* GPIO란 "general-purpose input/output"의 줄임말로 입력이나 출력을 포함한 동작이 사용자에 의해 제어될 수 있는 디지털 신호 핀이다.   
  따라서 GPIO핀을 통해 장치들을 연결하여 사용자가 직접 기능들을 제어하고 조작할 수 있다.
    
## 1-3) ADC/DAC/PWM   
* **ADC**
 "Analog to Digital Converter"의 줄임말로 아날로그 디지털 변환기를 뜻한다.   
   ADC는 연속적인 아날로그 신호를 0과 1로 구성된 디지털 신호로 바꾸는 장치 또는 회로이다.   
   ADC의 과정은 아날로그 신호를 받은 후 아래와 같은 과정으로 진행 된다. Sampling(표본화) -> Quantization(양자화) -> Coding(부호화)
![표본화](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/92ee41e5-107a-4b93-a0ac-a77a95ce0e8b)   
1.  아날로그 신호를 **일정한 간격으로 샘플링** 하는 과정

    
![스크린샷 2024-03-23 001922](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/0ca83f27-7c1d-44bb-ba70-99abe235c8b1)   

 2. 아날로그 데이터를 수치화 할 수 있는 값으로 근사하여 점으로 표현

![스크린샷 2024-03-23 001952](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/e49924b6-8e50-4b55-83d9-9fee44d5eedc)   
 3. 아날로그 신호의 근사치를 2진수의 형태로 회로가 읽고 저장할 수 있도록 디지털 신호로 변환


   
   
   
  
 
 







