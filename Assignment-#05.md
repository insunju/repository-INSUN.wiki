-assignment #5

Chapter 5  Map Making에서  5.6.1부터 5.6.4까지 따라하기 
OSM 자료뿐만아니라, AirBNB 부분도 다 따라하기



![화면 캡처 2022-10-27 110924](https://user-images.githubusercontent.com/112919897/198207931-412c93e6-8413-4b15-a24f-0b3fd6fdcf1c.jpg)
-데이터 다운로드
(1) osm greater-london-latest-free.shp.zip
(2) london boroughs the statistical-gis-boundaries-london.zip
(3) airbnb listings.csv

![화면 캡처 2022-10-27 113541](https://user-images.githubusercontent.com/112919897/198207995-8b2dbf9f-57b5-49d7-a2bf-55cc973f90a6.jpg)
-gis_osm_pois_a_free_1데이터를 로드한다.

![화면 캡처 2022-10-27 114753](https://user-images.githubusercontent.com/112919897/198208016-26214876-2d42-4a3c-967b-3bb5fe2b7c00.jpg)
-osm 데이터를 재투영한다. 좌표계 4326에서 27700으로 재투영
-osm 데이터에서 호텔을 추출하기 위해 톱니바퀴 '속성으로 추출'에서 value를 hotel로 설정한다.
-추출한 데이터를 London borough와 조인한다. ('위치를 이용하여 속성을 결합(요약)'기능 사용)

![화면 캡처 2022-10-27 115048](https://user-images.githubusercontent.com/112919897/198208040-48535446-0366-4e1a-ab24-0c31bc22d3e0.jpg)
-결합한 데이터

![화면 캡처 2022-10-27 140553](https://user-images.githubusercontent.com/112919897/198208108-7b1e40e0-bf75-4ab6-ab16-d8b3cf4c78ef.jpg)
-결합 데이터 레이어의 옵션-속성-심볼-단계 구분을 선택한다.
-값과 색상을 설정하고 적용

![화면 캡처 2022-10-27 141718](https://user-images.githubusercontent.com/112919897/198208135-e93d13ba-6a3f-4c92-90e9-a3901de2e2fc.jpg)
-구분자로 분리된 텍스트에서 airbnb데이터를 불러온다. 
-좌표계를 설정한 후 osm데이터와 같은 방식으로 결합한다.

![화면 캡처 2022-10-27 143107](https://user-images.githubusercontent.com/112919897/198208152-77378264-541e-4774-83de-4d2efbc20c2b.jpg)
-결합한 데이터

<img width="1280" alt="스크린샷_20221027_031945" src="https://user-images.githubusercontent.com/112919897/198210735-be94427d-a4ea-42f2-a1e8-3e4ec2280d36.png">
-'프로젝트'-'조판'에서 새 조판을 연다.
조판에 airbnb지도와 hotel지도를 불러온다. 축척 막대와 범례를 불러온다.

![image](https://user-images.githubusercontent.com/112919897/198208304-f38305c1-a75d-4bf9-95ba-2588b62d28c1.png)
-dova-gis에서 영국 지도 데이터를 내려받은 후 지도에 결합한다.
-완성
