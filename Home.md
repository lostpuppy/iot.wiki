D1 Mini로 미세먼지 측정기 만들기

I. 준비물 
- D1 mini
  - nodemcu와 비교했을때 사이즈도 작고 3.3v 와 5v 출력이 가능하여 보다 유용함
   ![](https://www.mikrocontroller.net/attachment/379622/esp8266-WemosD1MiniPinout.png)
- PMS7003 미세먼지 센서
  - VCC, GND, TX만 연결해주면 센서값을 읽어올수 있음 (3개만 연결해도 사용에는 별 지장이 없음)
    단점은, 전원이 공급되면 내부 팬이 24시간 계속 가동되기때문에 센서 수명이 짧음 (2~3년 예상) 
    이를 해결하려면 측정할때만 켜지게 하면 되는데 D1 mini를 Deep Sleep모드로 구성하고 PMS7003의 RST와 연결해 주면 됨
    단, 이 경우에도 먼지측정을 위해 안정된 값을 읽어오려면 켜지고 1분 정도 지나서 측정하도록 설정해야 함
    (참고 주소: https://www.losant.com/blog/making-the-esp8266-low-powered-with-deep-sleep)

   ![](http://mblogthumb3.phinf.naver.net/MjAxNzA4MTVfMTA1/MDAxNTAyODA4NTM4NzEy.cbWWyZSwmEES-5HiaN0tyuEhqIv4x3fSa-vDOjhUDTIg.l3MZBpYGZVo74XS5pDhzzkDwpOX0U_QPUmzWolfsDdcg.PNG.compass1111/image.png?type=w800)

- MH-Z19 CO2 센서
- AM2301 온습도 센서
- SSD1306 OLED 디스플레이(선택사항)
- 전선가닥, 인두기 등

II. 순서
 1. D1 mini 센서에 ESP Easy 펌웨어 올리기
   - 참고 사이트 : https://www.letscontrolit.com/wiki/index.php/ESPEasy#Tutorials
   - ESP Easy에서 지원하는 센서 종류들은 아래 사이트에 정리되어 있고 그대로 따라하면 연결 가능함
     https://www.letscontrolit.com/wiki/index.php?title=Devices


 2. 센서 연결
   - OLED : https://www.letscontrolit.com/wiki/index.php?title=OLEDDisplay
     - OLED 는 I2C 통신을 해야 하므로 ESP Easy 설정을 아래 그림의 I2C Interface와 같이 해주어야 함
     ![](https://www.letscontrolit.com/wiki/images/thumb/d/da/I2C-Pinsettings.jpg/500px-I2C-Pinsettings.jpg)
     - OLED는 3.3v가 필요하므로 d1 mini와 연결은 다음과 같음
       1. oled vcc - d1 mini 3.3v
       2. oled gnd - d1 mini gnd
       3. oled sda - d1 mini gpio-4(D2)
       4. oled scl - d1 mini gpio-5(D1)

  - PMS7003 : https://www.letscontrolit.com/wiki/index.php?title=PMSx003
   - PMS7003은 5V 전원 공급이 필요하지만 통신은 3.3v를 이용함
    - PMS7003 PIN1 (5V) - D1 MINI USB (5V)
    - PMS7003 PIN3 (GND) - D1 MINI GND
    - PMS7003 PIN9 (TX) - D1 MINI D3 (GPIO0)
     ![](https://t1.daumcdn.net/cfile/tistory/2543E83C57BA687929)

  - MH-Z19 CO2 센서 : https://www.letscontrolit.com/wiki/index.php?title=%22CO2_Sensor_MH-Z19%22