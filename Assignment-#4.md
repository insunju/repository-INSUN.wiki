●Chapter 3에서  3.5 Part 1 projections 부분 따라하기

- gadm36_AUS.gpkg 다운 받고, 내용 보기


![1665038184340-9](https://user-images.githubusercontent.com/112919897/194231707-d0c57757-c358-4a65-b165-84ef9b113d3c.jpg)
- 이 자료의 투영 정보 확인하기


![1665038184340-10](https://user-images.githubusercontent.com/112919897/194231771-a2b9c5fd-8c29-4a90-bef4-a144487b49b0.jpg)
- EPSG 코드로 CRS 설정하기


![1665038184340-0](https://user-images.githubusercontent.com/112919897/194231889-167335b6-2bcb-4b05-98c7-3079033936cc.jpg)
- 다른 CRS로 재투영하기

![1665038184340-1](https://user-images.githubusercontent.com/112919897/194231951-ddcde055-89e4-4095-8dff-aa94f71ffdfb.jpg)
- WorldClim data 다운받기

![1665038184340-3](https://user-images.githubusercontent.com/112919897/194232050-237435e7-ebe1-414d-91f2-75fac2054729.jpg)
- 1월부터 12월까지의 평균 온도 자료 R로 불러들이기

![1665038184340-4](https://user-images.githubusercontent.com/112919897/194232113-e437a946-ed84-460a-86bf-6647d3b36954.jpg)
- raster stack하기

![1665038184340-5](https://user-images.githubusercontent.com/112919897/194232162-a80e8c0c-71d8-491c-9832-61c7b3e5bce0.jpg)
![1665038184340-6](https://user-images.githubusercontent.com/112919897/194232214-87e97207-887a-4d9b-8b42-216365b00d1c.jpg)
- 호주의 주요도시 위치 및 이름 설정하기

![1665038184340-7](https://user-images.githubusercontent.com/112919897/194232320-14d2bc00-df45-4684-8945-38a4b37aabfd.jpg)
![1665038184340-8](https://user-images.githubusercontent.com/112919897/194232379-eab817bd-6fb7-4fac-b462-33239858e5a1.jpg)

- raster::extract() 함수로 주요도시의 매월 평균온도 추출하기