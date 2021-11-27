# Design and Planning

# Document Revision History

- 2021-10-31 Initial Version
- 2021-11-13 v1.1

# System Architecture
![system](https://user-images.githubusercontent.com/62289118/139578352-a74deb43-1a17-425d-aa1a-45f4036eda4a.png)

# Model
![test](https://user-images.githubusercontent.com/62289118/141611448-fa577b1d-900b-4935-a664-9f9277da748b.png)

# View

Title Bar
- Will always contain our system logo and information

Menu Bar
- User can click the ‘search’  button -> redirect to the Search page
- User can click ‘test’ -> redirect to the test page
- User can click ‘profile’ -> redirect to their profile page

Login page (/log-in/)
-	Users can log in with a username and password
-	They will be redirected to ‘Main page’ after logging in

Sign up page (/sign-up)
-	A simple login form 
-	They will be redirected to the login page after signing up

Profile Page (/my-profile/)
-	User can see their profile page that includes
o	Their Favorites (/my-favorites)
o	Their Reviews
-	User will have access to settings

Main page (/main/)
-	Refresh Recommendation Button

Taste Test page (/taste-test/) or (/)
-	It will be the first page users will be able to visit
-	After they take the test they will be redirected to the recommendation page

Recommendation Page (/rec/)
-	User will see the alcohol recommendation of our system
-	User will be asked to sign-up or log in for accessibility to further feature

Searching (/search/)
-	User can see the Alcohol

Review page (/articles/)
-	User can see the review regarding the specific alcohols
-	User can click the write-review button and they will be redirected to the Write review page

Write Review page (/write-articles/)
-	User can write their review on the selected alcohol
-	User will be redirected to the Review page after submitting


# API

|Description|API endpoint|GET|POST|PUT|DELETE|
|-----------|------------|:-:|:--:|:-:|:----:|
|Sign up|`/api/signup/`||O|||
|**Sign in**|`/api/signin/`||O||
|**Sign out**|`/api/signout/`|**O**||||
|Get Category|`/api/category/`||O|||
|Get Alcohol list in category|`/api/category/int:id/`||O|||
|User Profile|`/api/user/int:id/`|O||O|
|Get alcohol list|`/api/alcohol/`|O|||
|Get info of specific alcohol|`/api/alcohol/int:id/`|O|||
|Search alcohol|`/api/alcohol/search/`|O|||
|User review list|`/api/review/`|O|O|||
|Specific user review|`/api/review/`|O|||O|
|Main page content|`/api/recommend/`|O|||
|Taste test|`/api/test/`|O|O|
|friend|`/api/friend/`|O|O|O|O|

## `/api/signup/`
### POST
- request: `{'username': user_name, 'password': pass_word}`
- return: `201` when successed. 

## `/api/signin`
### POST
- request: `{'username': user_name, 'password': pass_word}`
- return: `204` when successed. `401` when fail.

## `/api/signout/`
### GET
- request: none
- return: `204` when successed. `401` when fail. 

## `/api/category/`
### GET
- request: none
- return: `[{id: category_id, name: category_name} ... ]`

## `/api/category/int:id`
### GET
- request: none
- return: `{id: category_id, name: category_name, alcohol_list: [{id: alcohol_id, name: alcohol_name} ...]}`

# Implementation Plan

|Page|Feature|Difficulty|Sprint|Time|Asignee|
|------|-------------|---|---|---|------|
|/api/user|show user profile|1|**4**||**박범규**|
|/api/friend|friend|1|**4**||윤성원|
|/api/logout|logout|1|3||Karimi|
|/api/signup|signup|2|3||Karimi|
|/api/login|login|2|3||Karimi|
|/api/write-review|write review|2|3||박범규|
|/api/review|Review list|2|3||박범규|
|/api/alcohol|alcohol info|3|3||홍수나|
|/api/main|main page|4|3||박범규|
|/api/alcohol/search|search|3|**3**||윤성원|
|/api/recommend|recommend|4|4||**박범규**|
|/api/test|test page|3|4||**홍수나**|
|/api/test|ml functions|5|5|

# Testing Plan
## Unit test
All Units should be tested completely.
- Django: Python unit test
- React: Jest, Enzyme

## Functionality Test
All APIs should be tested completely.
- Django: Python unit test
- React: Jest, Enzyme

Functionality Test will be performed at Sprint 4

## Integrity Testing
- Integrity Test: Travis CI

Integrity Test will be performed at Sprint 5