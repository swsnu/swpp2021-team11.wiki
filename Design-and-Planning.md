# Design and Planning

# Document Revision History

2021-10-31 Initial Version

# System Architecture
![system](https://user-images.githubusercontent.com/62289118/139577148-b43e7ef7-4e15-414b-b7a9-ef798da6509b.png)

# Model
![models](https://user-images.githubusercontent.com/55188721/139577551-fc4c06f8-5131-4893-b5f5-bdb10cf4d699.png)

# View

# API

|Description|API endpoint|GET|POST|PUT|DELETE|
|-----------|------------|:-:|:--:|:-:|:----:|
|Sign up|/api/signup||O|||
|Log in|/api/login||O||
|Log out|/api/logout||O|||
|User Profile|/api/user|O||O|
|Get info of alcohol|/api/liquor|O|||
|Search alcohol|/api/liquor/search|O|||
|User review|/api/review|O|O|O|O|
|Main page content|/api/main|O|||
|Taste test|/api/test|O|O|
|friend|/api/friend|O|O|O|O|
|recommend|/api/recommend|O|||

# Implementation Plan