# Team 11 - Project Requirement and Specification
Soolae(술래)

Traditional Korean Alcohol Recommendation Service

## Document Revision History

Version 1.1 (2021/10/25)

## Abstract
In our web service, consumers who are interested in traditional liquor can get recommendations and share reviews about drinks. First, simple tests to get users' preference are provided to customers. Second, using machine learning, the web service gives recommendations. Third, users who have made an account for the web service can receive recommendations based on the user's history, they can also save recommendation results and rate the drinks. Finally, customers can post reviews about the drinks.

## Customer
Basically, our web service targets everyone who is interested in traditional liquor. Our web service especially aims at people who want to try new kinds of alcohol which they have never tried before or who want to share their drinking experience with other users. 

## Competitive Landscape
There are severel websites that provide services for traditional alcohol lovers.

### thesool.com
'thesool.com' has automatic recommendation feature. It asks about the user's taste and finds a matching product. Another feature is alcohol categorization. It is useful when looking up and searching alcohol.

### sooldamhwa.com
'sooldamhwa.com' is a traditional alcohol store which has some good information about its products. 'sooldamhwa.com' evaluates the taste of the product and show the result with a figure chart. It also recommends some snacks that goes well with the product.

Our service, Soolae, provides many features like many other services. On top of that, it records the user's taste and customize the recommendation system. Also, community feature enables users to discuss and post reviews more actively.
 

## User Story
### User Story 1
Feature: Taste Test

Actors: Users who need recommendation

Trigger: User clicks on the ‘Start Test’ button

Scenario: 
1. The page displays a question about the taste the user wants and possible answers.
2. User clicks an answer and moves on to the next question.
3. Repeat 1~2 until the user answers every question.
4. The page shows the matching alcohol.

Acceptance Test: User should get different results, based on the answers the user has chosen.

### User Story 2
Feature: Sign up

Preconditions: Users must not be log in. 

Actors: Users

Trigger: Users hit Sign up button.

Scenario:
1. The page displays username, password, and nickname form. 
2. Users fill all the form. 
3. Users hit the sign up button. 
4. Users are redirected to main page, and user account is generated. 

Exceptions: Users did not fill form correctly. 

Acceptance Test: User account should be generated. 

### User Story 3
Feature: Login

Preconditions: Users must not be log in.

Actors: Users who want to use other features than testing

Trigger: User clicks the login button in the profile tab.

Scenario:
1. The page displays id field, password field, sign in button and sign up button.
2. The user fills out the fields and clicks on the sign in button.
3. The user is logged in, and redirected to the main page.

Exceptions: The user does not fill out the fields or write wrong id or password.

Acceptance Test: If the user writes the correct id and password, the user should be logged in and redirected to the main page.

### User Story 4
Feature: Searching Reviews 1

Preconditions: Users must be logged in.

Actors: Users

Trigger: Users hits Search tab

Scenario:
1. The page displays a List of categories.
2. User clicks one of the categories, then the page shows traditional alcohols included in the category.
3. User clicks one of the alcohols, then the user is redirected to the page of the alcohols which shows the alcohol’s information and the list of reviews.
4. User clicks one of the reviews, then the page redirects to the review page of the reviewed alcohol.

Exceptions: The user is not logged in. The user clicks the search button without writing the search keyword.

Acceptance Test : The correct reviews are shown by categories.

### User Story 5
Feature: Write Review

Preconditions: Users must be logged in.

Actors: Users

Trigger: In the review list page, the user clicks on the ‘Write’ button.

Scenario:
1. The page displays a form for creating a review.
2. The user should fill in the fields such as title, content, alcohol picture etc.
3. The user clicks on the ‘Confirm’ button.
4. The user is redirected to the review page the user wrote.

Acceptance Test: If the user fills out all the necessary fields and clicks the ‘Confirm’ button, a review should be created based on what the user wrote.


### User Story 6
Feature: Searching Reviews 2

Preconditions: Users must be logged in.

Actors: Users

Trigger: The user enters the search keyword in the search bar and clicks on the ‘search’ button.

Scenario:
1. Reviews matching the keyword are shown.
2. The user can choose either to sort the reviews by timeline or upvotes.

Acceptance Test: The page should display results related to the keyword the user wrote.

### User Story 7
Feature: Refresh recommendations.

Preconditions: Users must be logged in.

Actors: Users

Trigger: Users click refresh button in recommendation page. 

Scenario: 
1. The page displays another recommendation. The recommendation can include drinks which users have never tried before. 

Acceptance Test: The web service should show recommendations which have never been shown. 

### User Story 8
Feature: Check the user’s reviews.

Preconditions: Users must be logged in.

Actors: Users

Trigger: Users click the button ‘My Reviews’ button in the profile tab.

Scenario:
1. The page displays reviews the user worte.
2. User clicks one of the reviews.
3. The page redirects to the detailed review page.

Acceptance Test: The page should show reviews written by the logged in user only.


### User Story 9

Feature : Read the detailed review.

Preconditions: Users must be logged in

Actors: Users

Trigger: Users are in the detailed review page.

Scenario:
1. The page displays the review of the specific alcohol.
2. Users can see the alcohol’s information including alcohol content, materials and so on, category to which the alcohol belongs, the writer, photo, and the content.
3. When the user clicks the category, the page redirects to the category alcohol lists page.
4. When the user clicks the alcohol, the page redirects to the alcohol review pages.

Acceptance Test: The page should show correct review.

## Overall UI and Storyboard

![soolae](https://user-images.githubusercontent.com/62289118/137427190-ab558e4d-fc00-47de-a75d-476b21537afa.png)

https://ovenapp.io/view/fEwZ55A9Lj6S2uKqFFb3S3704AxOiP7Q/lMSKX
