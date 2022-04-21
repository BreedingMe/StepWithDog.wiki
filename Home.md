**내일배움캠프 A-4조 미니 프로젝트**
> # Step With Dog (S.W.D, 스위독)<br>
**강아지와 함께 다니기 좋은 산책길을 공유할 수 있는 서비스**

* 개인이 반려동물과 산책하기 좋은 곳을 이미지와 설명을 통해서 자유롭게 공유할 수 있다.<br>
* '서울 동물복지 지원센터'에서 소개한 반려견 놀이터를 **'추천'** 탭을 통해 제공한다.

<img src="https://user-images.githubusercontent.com/103922738/164478064-82e5b9b0-4098-4917-a26b-5cb7c0ceb53e.png" width="600" height="600"><br>

>#  API <br>

| 기능 | Method | URL | Request | Response |
|---  | :---:  |:---:|  :---:  | ---: |
| 게시글 목록 불러오기 | `GET` | /post-list | | 게시글 목록|
| 추천 게시글 목록 불러오기 | `GET` | /recommend-list ||추천 목록|
| 팝업 게시글 불러오기 | `GET` | /post-box |제목, 사진, 본문, 주소||
| 게시글 저장하기 | `POST` | post |제목, 사진, 본문, 주소|사진, 글, 지도, 댓글|
| 게시글 불러오기 | `GET` | post |게시글 ID||