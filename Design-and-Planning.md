# Design and Planning

# Document Revision History

2021-10-31 Initial Version

# System Architecture
![system](https://user-images.githubusercontent.com/62289118/139577148-b43e7ef7-4e15-414b-b7a9-ef798da6509b.png)

# Model
![models](https://user-images.githubusercontent.com/55188721/139577551-fc4c06f8-5131-4893-b5f5-bdb10cf4d699.png)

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
|Sign up|/api/signup||O|||
|Log in|/api/login||O||
|Log out|/api/logout||O|||
|User Profile|/api/user|O||O|
|Get info of alcohol|/api/drink|O|||
|Search alcohol|/api/drink/search|O|||
|User review|/api/review|O|O|O|O|
|Main page content|/api/main|O|||
|Taste test|/api/test|O|O|
|friend|/api/friend|O|O|O|O|
|recommend|/api/recommend|O|||

# Implementation Plan

|Page|Feature|Difficulty|Time|Sprint|Asignee|
|------|-------------|---|---|---|------|
|/api/signup|signup|||||
|/api/login|login||||
|/api/logout|logout|||||
|/api/user|show user profile||||
|/api/alcohol|alcohol info||||
|/api/alcohol/search|search||||
|/api/review|write review|||||
|/api/main|main page||||
|/api/test|test|||
|/api/friend|friend|||||
|/api/recommend|recommend||||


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