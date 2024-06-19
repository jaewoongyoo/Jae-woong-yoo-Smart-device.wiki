# 목차           
**1. Jason**           
* 1-1) Jason이란?      
* 1-2) Jason의 특징    
* 1-3) Jason의 주요 문법       

**2. Node Red**    
*  Node Red 란?    
*  Node Red의 사용     

**3. 실습**    
* 3-1) Jason 디코딩
* 3-2) Jason 인코딩            

      
**4. 후기**        
         
         
# 1. Jason        
## 1-1) Jason이란?      
![1](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/0433308d-b1b6-4ad5-97cf-5fe3b7789b5d)                   
                 
* **javaScript Object Notation 의 줄임말로 Javascript 객체 문법으로 구조화된 데이터를 표현하기 위한 문자 기반의 표준 포맷이다. 웹 어플리케이션에서 데이터를 전송할 때 일반적으로 사용한다.**          
         
## 1-2) Jason의 특징        
1. **서버와 클라이언트 간의 교류에서 일반적으로 많이 사용된다.**           
2. **자바스크립트 객체의 형식을 기반으로 만들어져서 표기법과 아주 유사하다.**
3. **바스크립트를 이용하여 JSON 형식의 문서를 쉽게 자바스크립트 객체로 변환할 수 있다.**
4. **특정 언어에 종속되지 않으며, 프로그래밍 언어에서 JSON 포맷 데이터를 핸들링 할 수 있는 라이브러리를 제공.**               
          
## 1-3) Jason의 주요 문법        
* **key : value 형식**          
           
```
{
"people" : [
{
    "name" : "CHOLE".
    "lastName" : "Kim"
},
{
    "name" : "CHOLE".
    "lastName" : "Kim"
}
]
}          
```            
       
* **자바스크립트 객체와 마찬가지로 key : value가 존재할 수 있으며 key값이나 문자열은 항상 쌍따옴표("...")로 표기.**
* **객체, 배열 등의 표기를 사용가능.**     
* **자바스크립트 객체처럼 원하는 만큼 중첩시켜 사용 가능.**
*  **JSON형식에서는 null, number, string, array, object, boolean도 사용 가능**             
         
# 2. Node Red     
## 2-1) Node Red 란? 
![5](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/fd3f8579-6ae4-41b1-8948-604d799df1d7)            
      
     
* **정의:Node Red는 하드웨어 장치들, API, 온라인 서비스를 사물 인터넷의 일부로 와이어링 (배선화)시키기 위해 본래 IBM이 개발한 시각 프로그래밍을 위한 플로 기반 개발 도구이다**
          
## 2-2)  Node Red의 사용        
![image](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/e1b47d8e-846b-42f6-9e28-a7a0edf548e4)       

     
* **IoT 처럼 다양한 데이터 모델과 연결하여 웹으로 시각화 할 수 있게 보여지는 용도 라즈베리 파이의 센서등을 시각화 하는 용도로 개발다. 그렇지만 일반적인 웹도 만들 수 있다.**             
          
 # 3. 실습           
## 3-1) Jason 디코딩        
### 1. 라이브러리 설치 ("Arduinojson by Benoit Blanchon")                 
![image](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/baccf1af-3a75-4259-95a9-39008f9c12d6)             
### 2. 버퍼 사이즈 계산 ("https://arduinojson.org/v6/assistant/#/step1")  & Processor와 Mode, Input type 설정              
![image](https://github.com/jaewoongyoo/Jae-woong-yoo-Smart-device/assets/163230024/9ef728fc-8cb2-47fc-80f2-c67718a05027)               
          


 
 
   




