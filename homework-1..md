측량학 첫번째 리포트


과제 첫번째 목표 : 코로나 검사를 받을 수 있는 부산 보건소들의 위치를 알고 싶다. 그럼으로 부산 보건소들의 위치를 쉽게 알아볼 수 있는 지도를 만들었다.


목표 설정 이유 : 예전에는 크게 관심이 없었던 보건소들이 코로나 이후로 관심이 커졌다. 코로나 검사를 받을 수 있기 때문이다. 이 때문에 보건소들의 위치를 쉽게 볼 수 있는 지도의 필요성이 생겼다.


첫번째 과제 해결 과정


1. 부산 행정구역시군구 경계(shapefile)를 다운로드 받음

![화면 캡처 2023-10-11 202620](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/b26ff9cb-502a-4ad8-9f8f-86b343995433)

2. 부산 행정구역시군구 경계와 함께 openstreetmap을 사용. openstreetmap과 부산 행정구역시군구 경계가 잘 일치. 그리고 속성 테이블에는 총 16개의 구와 위치정보가 있음.

![화면 캡처 2023-10-11 203747](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/2704e1a0-f7ff-4359-bff8-b323b02ad366)

![화면 캡처 2023-10-11 203509](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/c76c02c5-ac24-4cc7-97f8-b646cdd5b591)

3. 부산 보건소들의 위치정보를 얻기 위하여 부산통계:공공데이터 포털을 이용. 포털에서 부산광역시_보건소 현황(csv) 파일을 다운로드 파일에는 보건소명, 우편번호, 주소, 전화번호, 팩스번호, 위치, 위도, 경도에 대한 정보가 포함됨.
![화면 캡처 2023-10-11 211343](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/32bf4a52-e031-41a8-a7e1-de14f6ffe123)

4. 다운로드 된 csv 파일을 구분자로 분리된 텍스트 레이어 추가를 이용하여 벡터 데이터로 변경

![화면 캡처 2023-10-11 211819](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/c5e20518-18f2-4e73-8a63-43776f3651c6)

![화면 캡처 2023-10-11 211837](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/877fe320-d814-441d-8524-d83293569b40)

5. 조인을 이용하여 부산시 행정구역경계 데이터에 보건소 현황 데이터를 합침

![화면 캡처 2023-10-11 213845](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/d5c3a645-cc75-43a9-86b7-e18634e396cc)

![화면 캡처 2023-10-11 214002](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/1881c01d-3d64-4b85-ab29-f683364d12b5)

6. 속성테이블을 확인한 결과 각각의 구에 맞게 보건소의 정보가 잘 합쳐져 있음.

![화면 캡처 2023-10-11 214020](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/39f88631-4492-4b46-a646-bd004283a4e0)

과제의 첫번째 목표를 달성하였다.




과제의 두번째 목표 : 지오레퍼런스를 통하여 좌표값이 없는 부산 관광 지도에 좌표값을 부여하고 맵에 로딩하는 것이다.


두번째 과제 해결 과정


1. 인터넷에서 부산 관광 지도 이미지를 다운받음

![부산 관광 지도](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/70419569-bae6-4ba3-bf34-292b8627ec6a)

2. 지오레퍼런싱창에서 gcp를 11개 입력함. 변환설정을 한 뒤 지오레퍼런싱 시작을 눌러서 부산 행정구역 경계와 부산 관광지도가 거의 일치함을 확인.


![화면 캡처 2023-10-11 230058](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/0617303b-6a77-4c54-936f-fa629b79de39)

![화면 캡처 2023-10-11 230125](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/9fbccb30-72d5-4bdf-82f7-cc1d68098b45)

![지오레퍼런싱 완료](https://github.com/myeongwoonsung/myeongwoonsung/assets/144207364/5da15f45-1c8e-4f37-9733-ea18d83815a5)



