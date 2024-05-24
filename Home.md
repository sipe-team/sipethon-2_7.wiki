# header에 "user-email: example@sipe.com" 처럼 전달해주세요.

# POST /travel-plan

여행 검색 API

## Request body

```json
{
  "location": "싱가폴",
  "duration": 3,
  "people": 2,
  "groupType": "연인",
  "budget": 250,
  "keywords": [
    "맛집",
    "쇼핑",
    "핫플",
    "인스타그램 사진",
    "아이와 함께",
    "반려동물과 함께",
    "전시",
    "액티비티",
    "가성비",
    "데이트",
    "기념일",
    "로컬들이 많이 가는",
    "호화여행"
  ]
}
```

| field      | type   | required | description                                                  |
| ---------- | ------ | -------- | ------------------------------------------------------------ |
| location   | String | true     | 여행지                                                       |
| duration   | Number | true     | 몇 박                                                        |
| people     | Number | true     | 인원                                                         |
| groupType  | String | false    | 누구랑 가는지 ( 혼자 / 가족 / 친구 / 연인 )                  |
| budget     | Number | false    | 예산                                                         |
| keywords[] | Array  |          | 키워드 (맛집,쇼핑,핫플,인스타그램 사진,아이와 함께,반려동물과 함께,전시,액티비티,가성비,데이트,기념일,로컬들이 많이 가는,호화여행 ) |







## Response body

```json
{
  "id" : 1,
  "title": "싱가폴 여행 계획을\n아래와 같이 짜보았어요",
  "thumbnail": "이미지 주소"
  "userInput": {
    "location": "싱가폴",
    "duration": "3박 4일",
    "people": "2명",
    "groupType": "연인",
    "budget": "250만원",
    "keywords": [
      "맛집",
      "쇼핑",
      "핫플",
      "인스타그램 사진",
      "아이와 함께",
      "반려동물과 함께",
      "전시",
      "액티비티",
      "가성비",
      "데이트",
      "기념일",
      "로컬들이 많이 가는",
      "호화여행"
    ]
  },
  "budget": {
    "accommodationMain": "중저가 호텔추천",
    "accommodationSub": "1박 10~20만원",
    "transportation": "50만원~100만원" 
  },
  "travelPlan": [
      {
        "day": 1,
        "schedule": [
          {
            "title": "오전",
            "activities": [
              {
                "title": "마리나 베이 샌즈",
                "category" : "관광지", 
                "type": "COMPLEX",
                "imgUrl": "이미지 주소"
              },
              {
                "content": "가든스 바이 더 베이",
                "category" : "관광지",
                "type": "COMPLEX",
                "imgUrl": "이미지 주소"
              }
            ]
          },
          {
            "title": "이동",
            "activities" : [
              {
                "name" : "도보로 10분",
                "category" : null,
                "type" : "TEXT",
              }
            ]
          },
          {
            "title": "점심",
            "activities": [
              {
                "name": "식당1",
                "category": "식당",
                "type": "COMPLEX",
                "imgUrl": "이미지 주소"
              }
            ]
          },
        ]
      }
    ],
  "isBookmarked": true
}
```



| field                                                  | type   | required                          | description                                                  |
| ------------------------------------------------------ | ------ | --------------------------------- | ------------------------------------------------------------ |
| id                                                     | Number | true                              | 아이디                                                       |
| title                                                  | String | true                              | 제목                                                         |
| thumbnail                                                  | String | true                              | 썸네일 이미지 주소                                                         |
| userInput                                              | Object | true                              | 유저 입력                                                    |
| userInput.location                                     | String | true                              | 여행지                                                       |
| userInput.duration                                     | String | true                              | 몇 박                                                        |
| userInput.people                                       | String | true                              | 인원                                                         |
| userInput.groupType                                    | String | false                             | 누구랑 가는지 ( 혼자 / 가족 / 친구 / 연인 )                  |
| userInput.budget                                       | String | false                             | 예산                                                         |
| userInput.keywords[]                                   | Array  |                                   | 키워드 (맛집,쇼핑,핫플,인스타그램 사진,아이와 함께,반려동물과 함께,전시,액티비티,가성비,데이트,기념일,로컬들이 많이 가는,호화여행 ) |
| budget.accommodationMain                                   | String | false                             | 숙박 추천                                                    |
| budget.accommodationSub                                   | String | false                             | 숙박 예산                                                    |
| budget.transportation                                  | Sting  | false                             | 교통 예산                                                    |
| travelPlan[]                                           | Array  |                                   | 여행 계획                                                    |
| travelPlan[].day                                       | Number | true                              | 며칠                                                         |
| travelPlan[].schedule[]                                | Array  |                                   | 여행 계획 스케줄                                             |
| travelPlan[].schedule[].title                          | String | true                              | 예행 계획 타이틀                                             |
| travelPlan[].schedule[].title.activities[]             | Array  |                                   | 스케줄 내 활동                                               |
| travelPlan[].schedule[].title.activities[].title       | String | true                              | 스케줄 내 활동 이름                                          |
| travelPlan[].schedule[].title.activities[].category    | String | false                             | 스케줄 내 활동 카테고리                                      |
| travelPlan[].schedule[].title.activities[].type        | String | true                              | 스케줄 내 활동 타입 ( COMPLEX => 이미지 포함, TEXT => 이미지 x ) |
| travelPlan[].schedule[].title.activities[].type.imgUrl | String  | false ( COMPLEX 타입인경우 true ) | 스케줄 내 활동 이미지 주소                                   |
| isBookmarked | Boolean  | true | 북마크 저장 여부                                 |


# GET /search-history?onlyBookmarked=false

검색 기록



## Request param

-   onlyBookmarked : true / false ( 저장된 것들만 볼지 여부 )



## Response body

```json
{
   "searchHistory":[
      {
          "id": 1,
          "thumbnail": "이미지 주소",
          "location":"싱가폴",
          "duration":"3박 4일",
          "people":"2명",
          "groupType":"연인", 
          "budget": "250만원", 
          "keywords":[ 
             "맛집",
             "쇼핑",
             "핫플",
             "인스타그램 사진",
             "아이와 함께",
             "반려동물과 함께",
             "전시",
             "액티비티",
             "가성비",
             "데이트",
             "기념일",
             "로컬들이 많이 가는",
             "호화여행"
          ],
          "createdAt": "4월 17일 오후 8시",
          "isBookmarked" : true
      }
   ]
}
```



| field                        | type    | required | description                                                  |
| ---------------------------- | ------- | -------- | ------------------------------------------------------------ |
| searchHistory[]              | Array   |          | 검색 기록                                                    |
| searchHistory[].id           | Number  | true     | 검색 기록 id                                                 |
| searchHistory[].thumbnail                                                  | String | true                              | 썸네일 이미지 주소                                                         |
| searchHistory[].location     | String  | true     | 여행지                                                       |
| searchHistory[].duration     | String  | true     | 몇 박                                                        |
| searchHistory[].people       | String  | true     | 인원                                                         |
| searchHistory[].groupType    | String  | false    | 누구랑 가는지 ( 혼자 / 가족 / 친구 / 연인 )                  |
| searchHistory[].budget       | String  | false    | 예산                                                         |
| searchHistory[].keywords[]   | Array   |          | 키워드 (맛집,쇼핑,핫플,인스타그램 사진,아이와 함께,반려동물과 함께,전시,액티비티,가성비,데이트,기념일,로컬들이 많이 가는,호화여행 ) |
| searchHistory[].createdAt    | String  | true     | 검색 기록 시간                                               |
| searchHistory[].isBookmarked | Boolean | true     | 검색 기록 북마크 여부                                        |



# POST /bookmark/{id}

북마크 토글링



## Request

-   id : history id

    

## Response body

```json
{
  "id" : 1,
  "isBookmarked": true
}
```

| field        | type    | required | description           |
| ------------ | ------- | -------- | --------------------- |
| id           | Number  | true     | 검색 기록 id          |
| isBookmarked | Boolean | true     | 검색 기록 북마크 여부 |



# GET /travel-plan/{id}

# Request

-   id : history id



## Response body

```json
{
  "id" : 1,
  "title": "싱가폴 여행 계획을\n아래와 같이 짜보았어요",
  "thumbnail": "썸네일 주소",
  "userInput": {
    "location": "싱가폴",
    "duration": "3박 4일",
    "people": "2명",
    "groupType": "연인",
    "budget": "250명",
    "keywords": [
      "맛집",
      "쇼핑",
      "핫플",
      "인스타그램 사진",
      "아이와 함께",
      "반려동물과 함께",
      "전시",
      "액티비티",
      "가성비",
      "데이트",
      "기념일",
      "로컬들이 많이 가는",
      "호화여행"
    ]
  },
  "budget": {
    "accommodationMain": "중저가 호텔추천",
    "accommodationSub": "1박 10~20만원",
    "transportation": "50만원~100만원" 
  },
  "travelPlan": [
      {
        "day": 1,
        "schedule": [
          {
            "title": "오전",
            "activities": [
              {
                "title": "마리나 베이 샌즈",
                "category" : "관광지", 
                "type": "COMPLEX",
                "imgUrl": "이미지 주소"
              },
              {
                "content": "가든스 바이 더 베이",
                "category" : "관광지",
                "type": "COMPLEX",
                "imgUrl": "이미지 주소"
              }
            ]
          },
          {
            "title": "이동",
            "activities" : [
              {
                "name" : "도보로 10분",
                "category" : null,
                "type" : "TEXT",
              }
            ]
          },
          {
            "title": "점심",
            "activities": [
              {
                "name": "식당1",
                "category": "식당",
                "type": "COMPLEX",
                "imgUrl": "이미지 주소"
              }
            ]
          },
        ]
      }
    ],
  "isBookmarked": true
}
```

| field                                                  | type   | required                          | description                                                  |
| ------------------------------------------------------ | ------ | --------------------------------- | ------------------------------------------------------------ |
| id                                                     | Number | true                              | 아이디                                                       |
| title                                                  | String | true                              | 제목                                                         |
| thumbnail                                                  | String | true                              | 썸네일 주소                                                         |
| userInput                                              | Object | true                              | 유저 입력                                                    |
| userInput.location                                     | String | true                              | 여행지                                                       |
| userInput.duration                                     | String | true                              | 몇 박                                                        |
| userInput.people                                       | String | true                              | 인원                                                         |
| userInput.groupType                                    | String | false                             | 누구랑 가는지 ( 혼자 / 가족 / 친구 / 연인 )                  |
| userInput.budget                                       | String | false                             | 예산                                                         |
| userInput.keywords[]                                   | Array  |                                   | 키워드 (맛집,쇼핑,핫플,인스타그램 사진,아이와 함께,반려동물과 함께,전시,액티비티,가성비,데이트,기념일,로컬들이 많이 가는,호화여행 ) |
| budget.accommodationMain                                   | String | false                             | 숙박 추천                                                    |
| budget.accommodationSub                                   | String | false                             | 숙박 예산                                                    |
| budget.transportation                                  | Sting  | false                             | 교통 예산                                                    |
| travelPlan[]                                           | Array  |                                   | 여행 계획                                                    |
| travelPlan[].day                                       | Number | true                              | 며칠                                                         |
| travelPlan[].schedule[]                                | Array  |                                   | 여행 계획 스케줄                                             |
| travelPlan[].schedule[].title                          | String | true                              | 스케줄 타이틀                                             |
| travelPlan[].schedule[].title.activities[]             | Array  |                                   | 스케줄 내 활동                                               |
| travelPlan[].schedule[].title.activities[].title       | String | true                              | 스케줄 내 활동 이름                                          |
| travelPlan[].schedule[].title.activities[].category    | String | false                             | 스케줄 내 활동 카테고리                                      |
| travelPlan[].schedule[].title.activities[].type        | String | true                              | 스케줄 내 활동 타입 ( COMPLEX => 이미지 포함, TEXT => 이미지 x ) |
| travelPlan[].schedule[].title.activities[].type.imgUrl | String  | false ( COMPLEX 타입인경우 true ) | 스케줄 내 활동 이미지 주소                                   |
| isBookmarked | Boolean  | true | 북마크 저장 여부                                 |