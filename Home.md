D1 Mini로 미세먼지 측정기 만들기

I. 준비물 
- D1 mini
  - nodemcu와 비교했을때 사이즈도 작고 3.3v 와 5v 출력이 가능하여 보다 유용함
   ![](https://www.mikrocontroller.net/attachment/379622/esp8266-WemosD1MiniPinout.png)
- PMS7003 미세먼지 센서
  - VCC, GND, TX만 연결해주면 센서값을 읽어올수 있음. (3개만 연결해도 사용에는 별 지장이 없음)
    단점은, 전원이 공급되면 내부 팬이 24시간 계속 가동되기때문에 센서 수명이 짧음 (2~3년 예상) 
    이를 해결하려면 측정할때만 켜지게 하면 되는데 D1 mini를 Deep Sleep모드로 구성하고 PMS7003의 RST와 연결해 주면 됨
    단, 이 경우에도 먼지측정을 위해 안정된 값을 읽어오려면 켜지고 1분 정도 지나서 측정하도록 설정해야 함
    (참고 주소: https://www.losant.com/blog/making-the-esp8266-low-powered-with-deep-sleep)
  - PMS7003 센서핀 간격이 좁기때문에 세밀하게 납땜을 하던가 이게 불편하다면 젠더(G7->G135)를 같이 파는 제품을 구매하는것이 좋음
    [알리링크](https://www.aliexpress.com/item/PLANTOWER-Laser-PM2-5-DUST-SENSOR-PMS7003-G7-Thin-shape-Laser-digital-PM2-5-sensor-Inculd/32784279004.html?ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_317_10696_453_10084_10924_454_10083_10618_10920_10921_10307_10922_10712_537_5734316_536_10713_10059_10884_10887_100031_321_322_10103,searchweb201603_51,ppcSwitch_0&algo_expid=567ef062-3e10-4f5e-a2b9-01c6bfbde69b-4&algo_pvid=567ef062-3e10-4f5e-a2b9-01c6bfbde69b)
   ![](http://mblogthumb3.phinf.naver.net/MjAxNzA4MTVfMTA1/MDAxNTAyODA4NTM4NzEy.cbWWyZSwmEES-5HiaN0tyuEhqIv4x3fSa-vDOjhUDTIg.l3MZBpYGZVo74XS5pDhzzkDwpOX0U_QPUmzWolfsDdcg.PNG.compass1111/image.png?type=w800)

- MH-Z19 CO2 센서
- DHT22 온습도 센서
- SSD1306 OLED 디스플레이(선택사항)
- 전선가닥, 인두기 등

II. 순서
 1. D1 mini 센서에 ESP Easy 펌웨어 올리기
   - 참고 사이트 : https://www.letscontrolit.com/wiki/index.php/ESPEasy#Tutorials
   - 펌웨어 다운로드 : https://github.com/letscontrolit/ESPEasy/releases
   - ESP Easy에서 지원하는 센서 종류들은 아래 사이트에 정리되어 있고 그대로 따라하면 연결 가능함
     https://www.letscontrolit.com/wiki/index.php?title=Devices


 2. 센서 연결

  - PMS7003 : https://www.letscontrolit.com/wiki/index.php?title=PMSx003
    - PMS7003은 5V 전원 공급이 필요하지만 통신은 3.3v를 이용함
      1. PMS7003 PIN1 (5V) - D1 MINI USB (5V)
      2. PMS7003 PIN3 (GND) - D1 MINI GND
      3. PMS7003 PIN9 (TX) - D1 MINI D3 (GPIO0)
     ![](https://t1.daumcdn.net/cfile/tistory/2543E83C57BA687929)

  - MH-Z19 CO2 센서 : https://www.letscontrolit.com/wiki/index.php?title=%22CO2_Sensor_MH-Z19%22
    - MH-Z19 전원은 3.3v 5v 모두 가능하므로 아무곳이나 연결 가능
      1. mh-z19 6번(vcc) - d1 mini 5v
      2. mh-z19 7번(gnd) - d1 mini gnd
      3. mh-z19 2번(tx) - d1 mini d7
      4. mh-z19 3번(rx) - d1 mini d6 
      ※ tx, rx는 d1 mini의 다른 d핀에 연결가능하고 값을 espeasy 화면에서 맞게 셋팅해주면 됨 
      ![](http://www.ledats.pl/img/cms/mh-z19_pinout.jpg)

  - DHT22 온습도센서 : https://www.letscontrolit.com/wiki/index.php?title=DHT11_DHT22
    - lestcontrolit에 있는 센서는 저항을 달아야 하는등 불편하므로 [DHT22](https://www.aliexpress.com/item/DHT22-Digital-Temperature-and-Humidity-Sensor-AM2302-Module-PCB-with-Cable-for-Arduino-Free-Shipping-Dropshipping/32730387287.html)와 같은 제품 이용이 편함

   - OLED : https://www.letscontrolit.com/wiki/index.php?title=OLEDDisplay
     - OLED 는 I2C 통신을 해야 하므로 ESP Easy 설정을 아래 그림의 I2C Interface와 같이 해주어야 함
     ![](https://www.letscontrolit.com/wiki/images/thumb/d/da/I2C-Pinsettings.jpg/500px-I2C-Pinsettings.jpg)
     - OLED는 3.3v가 필요하므로 d1 mini와 연결은 다음과 같음
       1. oled vcc - d1 mini 3.3v
       2. oled gnd - d1 mini gnd
       3. oled sda - d1 mini gpio-4(D2)
       4. oled scl - d1 mini gpio-5(D1)
