## 💥 문제 상황(1)

추천 채용 공고 조회 API `api/postings` 에서 추천 채용 조건이 광범위 할 때(ex [직무: 전체, 지역: 전체, 경력: 전체]) 
<br>
데이터 처리 속도가 느림
<br>
<br>

## 💡 문제 파악(1)

해당 조건은 DB에서 약 8천여개의 데이터를 읽고 불러오는 작업을 수행
<br>
<br>

## ✨ 문제 해결(1)
query문에서 `limit`, `offset` 을 활용해
<br>
해당 API의 respons값에 제한을 두고 paging

![image](https://user-images.githubusercontent.com/87584033/183016054-9e1ed182-7f14-47c3-80e8-ef4a70f146c7.png)
<br>
<br>

## 🎇 결과(1)

![image](https://user-images.githubusercontent.com/87584033/183016253-cc4600fd-585a-4721-b83d-170ce791beb8.png)
<br>
해당 API의 쿼리 성능이 약 3.27배 상승
<br>
<br>

## 💥 문제 상황(2)

paging 중 `page(∝offset)`가 커지면 데이터 처리 시간도 늘어남
<br>
<br>

## 💡 문제 파악(2)

현재 paging 방식은
<br>
만약 `offset`이 10000, `limit`이 20이라면 10020개의 데이터를 읽고 그 중 20개를 가져오는 방식이므로
<br>
`offset`과 데이터 처리 속도가 비례함
<br>
<br>

## ✨ 문제 해결(2)

query문에서 `offset` 을 활용하지 않고
<br>
`cursor`를 `res.query` 로 받아와 `where`문의 옵션으로 활용해 paging

![image](https://user-images.githubusercontent.com/87584033/183018286-3425594c-0aea-4d9b-82a0-1f5ff772b682.png)
<br>
<br>
## 🎇 결과(2)
기존(`offset` 750)과 개선 후(`cursor` paging)
<br>
![image](https://user-images.githubusercontent.com/87584033/183022444-e6504cbf-0171-4e60-bd8d-72236c619858.png)
<br>
✅ 같은 데이터를 조회할 때, 기존과 비교해 개선 후의 쿼리 성능이 약 2.19배 상승했음을 확인