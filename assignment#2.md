1. 언제 어디서 아플지 모르기 때문에 부산에 있는 종합병원의 위치를 한눈에 파악하고자 종합병원을 표시하기로 결정하였습니다. 우선 국가 공간 정보 포탈에 들어가 부산광역시의 주요 군/구 들의 shp파일을 다운 받았습니다.
![272860078-db4b3ea0-cff0-4332-a280-6fd175a1f6c2](https://github.com/Ju-hyunjin/Surveying2-/assets/144122524/e094ff80-d7b9-4e97-8316-855ad2f83a76)

qgis에 업로드한 후  openstreetmap을 연 모습입니다.

<img width="1280" alt="2023-10-11 (2)" src="https://github.com/Ju-hyunjin/Surveying2-/assets/144122524/436fb51a-66ff-46ca-8f82-0c98b13290d3">

3.부산 공공데이터포털에서 부산의 종합병원에 대한 csv파일을 다운받았습니다. 그러고 나서 qgis에 올립니다.



<img width="1280" alt="2023-10-11 (13)" src="https://github.com/Ju-hyunjin/Surveying2-/assets/144122524/54f4a30a-1ce4-4d57-885e-a3302d5f24f6">

4. 불러온 테이블 자료에 있는 항목과 shp파일에 있는 EMD-NM을 조인시켜주었습니다.

<img width="442" alt="2023-10-11 (11)" src="https://github.com/Ju-hyunjin/Surveying2-/assets/144122524/73cba903-7a4a-4ed7-8139-a78f16b5c0fe">
<img width="1280" alt="2023-10-11 (12)" src="https://github.com/Ju-hyunjin/Surveying2-/assets/144122524/406414d8-a67c-4edd-8978-acd28de68c1d">

다음으로 지오레퍼런스를 해보겠습니다.
1. 네이버 지도에서 부산 종합병원을 검색한 후 사진을 다운받았습니다.

![naver_map](https://github.com/Ju-hyunjin/Surveying2-/assets/144122524/04de6fc1-6d4a-47af-a71c-c51db887741a)

2.지오레퍼런싱을 통하여 동일한 위치에 gcp 10개의 점을 찍었습니다.

<img width="1280" alt="2023-10-11 (15)" src="https://github.com/Ju-hyunjin/Surveying2-/assets/144122524/989ddf8e-87e1-445e-a83e-f0da2d5d8826">

3. 지오레퍼런스를 실행한 결과입니다.

<img width="1280" alt="2023-10-11 (17)" src="https://github.com/Ju-hyunjin/Surveying2-/assets/144122524/59c7f6d9-ac2c-44a6-a1a2-5816876583b3">

4.사진과 실제 지도가 아주 자연스럽게 맞아 들어가는 모습입니다.