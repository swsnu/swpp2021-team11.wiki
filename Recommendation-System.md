# Question List
## For manual filtering
1. 술의 도수
1. 가격

## Machine Learning
1. 술의 flavor
- 단맛
- 쓴맛
- 신맛
2. 분위기
3. 기분
4. MBTI ~~~형 사람
5. 계절
6. (좋아하는) 색상
7. 라벨 색상

# How to Use Recommendation API

## PATH

http://api.fkr.kr:8081

## `/language`

Use POST request. It recommends alcohol by User's input.

### input

`{"string" : natural language}`

### output

`{"index": [list of recommended alcohol's id]}`

### example

input : `{"string": '마음이 아플 때 먹을 술'}`

output : `{"index" : [220, 143, 192]}`

## `/similar/<int:alcohol_id>`

Use GET request. It finds alcohol like `<int:alcohol_id>`

### output

`{"index": [list of found alcohol's id]}`

### example

access `http://api.fkr.kr:8081/similar/220`

output : `{"index" : [192, 202, 143]}`


## `/update/<int:user_id>/<int:alcohol_id>`

Use GET request. It should called when user access alcohol detail page. 

### output

`{"index": user_id}`

### example

access `http://api.fkr.kr:8081/update/13/210`

Recommendation system remember that user 13 access alcohol 210's detain information. 


## `/rate/<int:user_id>/<int:rating>/<int:alcohol_id>`

Use GET request. It should called when user rate alcohol. 

### output

`{"index": user_id}`

### example

access `http://api.fkr.kr:8081/rate/13/5/234`

Recommendation system remember that user 13 rate alcohol 210 to 5

## `/recommend/<int:user_id>`

Use GET request. It makes recommendation about <int:user_id>. 

### output

`{"index": [list of recommended alcohol's id]}`

### example

access `http://api.fkr.kr:8081/recommend/13`

output : `{"index" : "index": [133, 196, 232, 197, 221]}`

## `/test/<int:user_id>/<int:question_index>`

It returns `question_index`th question.

access `http://api.fkr.kr:8081/13/1`
output: `{
    "question": "오늘은 어떤 술이 필요하신가요?",
    "answer": [
        "가볍게 혼자 마실 술",
        "친구들과 떠들며 즐겁게 마실 술",
        "분위기 잡고 마실 술"
    ]
}`

## `/test/<int:user_id>/<int:question_index>/<int:answer_index>`

It records which answer user select. 