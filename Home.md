D1 Mini로 미세먼지 측정기 만들기

I. 준비물 
- D1 mini
   ![](https://www.mikrocontroller.net/attachment/379622/esp8266-WemosD1MiniPinout.png)
- PMS7003 미세먼지 센서
   ![](http://mblogthumb3.phinf.naver.net/MjAxNzA4MTVfMTA1/MDAxNTAyODA4NTM4NzEy.cbWWyZSwmEES-5HiaN0tyuEhqIv4x3fSa-vDOjhUDTIg.l3MZBpYGZVo74XS5pDhzzkDwpOX0U_QPUmzWolfsDdcg.PNG.compass1111/image.png?type=w800)
- MH-Z19 CO2 센서
- AM2301 온습도 센서
- SSD1306 OLED 디스플레이(선택사항)
- 전선가닥, 인두기 등

II. 순서
 1. D1 mini 센서에 ESP Easy 펌웨어 올리기
  - 참고 사이트 : https://www.letscontrolit.com/wiki/index.php/ESPEasy#Tutorials
 2. 센서 연결
  - OLED 는 I2C 통신을 해야 하므로 ESP Easy 설정을 아래 그림의 I2C Interface와 같이 해주어야 함
     ![](https://www.letscontrolit.com/wiki/images/thumb/d/da/I2C-Pinsettings.jpg/500px-I2C-Pinsettings.jpg)
  - 