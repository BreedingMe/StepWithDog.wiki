## Step With Dog

**강아지와 함께 다니기 좋은 산책길을 공유할 수 있는 서비스**

- 강아지와 산책하기 좋은 곳을 누구든지 자유롭게 공유할 수 있다.
- **추천** 탭을 통해 [서울 동물 복지지원 센터](https://animal.seoul.go.kr/animalplay)에서 스크랩핑한 내용을 제공한다.

### 와이어 프레임

![와이어 프레임](https://user-images.githubusercontent.com/103922738/164478064-82e5b9b0-4098-4917-a26b-5cb7c0ceb53e.png)

### API 명세표

| 기능 | Method | URL | Request Param | Response |
| --- | --- | --- | --- | --- |
| 게시글 불러오기 | GET | /post/\<id\> | | {"status": "<상태>", "data": "<게시글>"}
| 게시글 저장하기 | POST | /post | title, content, address, image | {"status": "<상태>"}
| 게시글 목록 불러오기 | GET | /post-list | | {"status": "<상태>", "data": "<게시글 목록>"}
| 추천 목록 불러오기 | GET | /recommend-list | | {"status": "<상태>", "data": "<추천 목록>"}