# Document Revision History
 - Rev. 1.0 2022-10-24 - initial version
 - Rev. 1.1 2022-11-09 - Revised at the Sprint #3 : [cocktail model attributes modified](https://github.com/swsnu/swppfall2022-team14/wiki/Design-and-Planning#er-diagram-model)(add type1, type2), [add planning for sprint 4](https://github.com/swsnu/swppfall2022-team14/wiki/Design-and-Planning#plan-for-sprint-4---2022-11-12)
 - Rev. 1.2 2022-11-25 - Revised at the Sprint #4 : [add planning for sprint 5](https://github.com/swsnu/swppfall2022-team14/wiki/Design-and-Planning#plan-for-sprint-5---2022-11-25)
, [Integration of Bookmark Method to PUT](https://github.com/swsnu/swppfall2022-team14/wiki/Design-and-Planning#backend-design)
 - Rev. 1.3 2022-12-10 - Revised at the Sprint #5 : [update planning for sprint 5](https://github.com/swsnu/swppfall2022-team14/wiki/Design-and-Planning#plan-for-sprint-5---2022-11-25)

# System Architecture
![frontcomps](https://user-images.githubusercontent.com/88565572/198822812-8857f81d-f897-45bd-a38f-484b37ca8ba0.jpg)

This is a rough summary version of MVC . It will be covered individually in more detail in Next Page.
There are 7 types of Web Front View, and 5 models in Backend Model. 


# ER-diagram Model
This is a ER diagram for backend schema model design

<img width="518" alt="image" src="https://user-images.githubusercontent.com/43671432/200848511-18a7a472-4f4d-46a6-8b3a-7c3504e1f42d.png">

There are 5 important Entities and 9 relations in the model. We have three important types: Standard, Custom, Ingredients. Standard and Custom are similar, so they generalize the cocktail model. The attributes of the Ingredient table are a little different, so we made them separately. Characteristic relation is Storage, which is implemented because what ingredients the user has is essential data of our service. Other tables and relations are similar to the general community database model.

# Database Schema Model

<img width="806" alt="image" src="https://user-images.githubusercontent.com/43671432/200848138-e66c848f-2395-4b35-901b-477765f94fd0.png">



This is the DB schema for our model. Standard and Custom generalize the cocktail model, so we can distinguish by type enum in attribute. Ingredients can belong to any Cocktail and User by ID and it is represented by _prepare table. The storage table may represent the ingredients which  the user has through each other’s ID.



# Web Design View
![Group 2](https://user-images.githubusercontent.com/88565572/198822867-bf806c1c-c86e-444a-bcc5-15a321a41043.png)



This is the user interface for web design view. The most characteristic component is the Navigation bar, which makes all pages easily accessible.



# Routing & Page Description

## 1. Main page (‘/’)
- Show the recommendation list of standard cocktail
- There are 2 taps; ‘standard cocktail’ (default) and ‘custom cocktail’
- ‘Standard cocktail’ tab gets the recommendation list of standard cocktail
- ‘Custom cocktail’ tab gets the recommendation list of custom cocktail
- If the user clicks more button, navigate to the list page of chosen tap
- If the user sets the search word and filters, and clicks search button, navigate to the list page with chosen options
- If the user clicks log-in button or my liquor button, pop-up login/registration modal
After log-in
- If the user clicks my liquor button, pop-up my liquor list modal
- If the user clicks profile image, log-out or navigate to my page
## 2. List page (‘/[standard/custom/ingredient]/’)
- Show the list of standard cocktail, custom cocktail, or ingredient corresponding to the search word and chosen filters
- There is the navigation bar
- If the user clicks an item, navigate to the item page
## 3. Item page (‘/[standard/custom/ingredient]/:id/’)
- Show the item details; name, ABV, price, rate, description, recipe, tags, and comments
- If the user is the author of item/comment, be able to edit/delete it
- If the user sets the content of comment and clicks the add button, the comment is added
- If the user clicks a tag, navigate to the list page with chosen tag
- If the user clicks the favorite button, add/delete from favorites
- If the user clicks the rate button, able to vote on a rating 
## 4. Item create page (‘/custom/create/’)
- Create an item
- If the user clicks upload button, pop-up a modal uploading image
- Able to fill each property; name, description, recipe, and tags
- If the user clicks create button, navigate to the (created) item page
## 5. Item edit page (‘/custom/:id/edit/’)
- Edit the item
- If the user clicks upload button, pop-up a modal uploading image
- Able to edit each property; name, description, recipe, and tags
- If the user clicks edit button, navigate to the (edited) item page
## 6. My page (‘/mypage/)
- Show 5 tabs; my liquor, my custom cocktail, my favorites, my comments, and info
- ‘My liquor’ tab gets the list of my liquor items
	If the user clicks the add button, pop-up liquor list modal
	If the user clicks a liquor, navigate to the item page
- ‘My custom cocktail’ tab gets the list of my custom cocktails
	If the user clicks the add button, navigate the the create item page
	If the user clicks a cocktail, navigate to the item page
- ‘My favorites’ tab gets the list of my favorite cocktails
	If the user clicks a cocktail, navigate to the item page
- ‘My comments’ tab gets the list of comments the user wrote
	If the user clicks a comment, navigate to the item page
- ‘Info’ tab gets the user information
	If the user edits info and clicks edit button, update info  
## 7. Navigation bar (not page)
- Show 6 functions; search, upload, my liquor, home, my page, log-out
- Search function is the same as the main page
- If the user clicks upload button, navigate to the create item page
- If the user clicks my liquor button, pop-up my liquor modal
- If the user clicks home button, navigate to the main page
- If the user clicks my page button, navigate to my page
- If the user clicks log-out button, Log out and navigate to the main page

# Design Details

## Frontend Design

## Frontend Components

![frontcomps drawio (1)](https://user-images.githubusercontent.com/88565572/198822881-b5cea572-aed0-4fe9-804e-529cfc7a9db4.png)


This is a description of frontend components and subcomponents. The attributes of html type and functions of each component are listed in each box.





## Frontend Algorithm
### Components
1. InitPage

- onClickLogIn: Open LoginModal
- onClickLogOut: Logout User
- onClickMyPage: Redirect to MyPage
- onClick[StdCocktail/CusCocktail]: Set search mode to [Standard Cocktail / Custom Cocktail ]
- onClickFilter: Open filter popup
- onClickSearch: Redirect to ListPage with filter contents and search mode
- onClickMyLiquor: Open the InitMyLiquorModal

2. NavBar

- onClick[Std/Cus/Ingr]Select: Set search mode to [Standard Cocktail / Custom Cocktail / Ingredient ]
- onClickUpload: Redirect to PostCocktailPage
- onClickMyLiquor: Open MyLiqourModal
- onClickHome: Redirect to InitPage
- onClickMyPage: Redirect to MyPage
- onClickLogIn: Open LoginModal
- onClickLogOut: Logout User

3. [Standard/Custom/Ingredients] List Page

- Use Item.onClickItem

4. [Standard/Custom/Ingredient] Item Page

- onClickCommentButton: Write the Comment
- onClickRate: Rate item ( for standard, custom )
- onClickBookMark: Bookmark item ( for standard, custom )
- onClickEdit: Redirect to PostCocktailPage where user can modify item’s information ( for custom)

5. PostCocktailPage

- onClickIngredientAdd: Open the AddIngredientModal
- onClickImgUpload: Call ImgUpload API and receive url
- onClickPost: Upload the Content and redirect to ListPage

6. MyPage

- onClickMyInfo: Render MyInfo
- onClickMyComments: Render MyComments
- onClickMyCustomCocktail: Render MyCustomCocktail
- onClickMyIngredient: Render MyIngredient
- onClickMyBookmark: Render MyBookmark

7. MyInfo

- onClickEdit: switch nickname, introduce text to input field
- onClickPassword: password authentication and modify password
- onClickImgUpload: call image upload api

8. MyComments

9. MyCustomCocktail

- onClickAdd: Redirect to PostCocktailPage

10. MyIngredient

- onClickIngredientAdd: Open the AddIngredientModal

11. MyBookmark

## Modal
1. LoginModal

- onClick[Login/Register]: About User Service API
- onClickToogle: Select login/register mode

2. MyLiquorModal

- onClickAdd: Open the AddIngredientModal

3. AddIngredientModal

- onClickConfirm: Add selected ingredients to my ingredients and close the Modal

4. InitMyLiqourModal

- onClickAdd: Open the AddIngredientModal

## SubComponent
1. Item

- onClickItem: Redirect to ItemPage
2. Comment

- onClickEdit: switch content text to input field
- onClickDelete: Delete comment

3. ShortComment

- onClickComment: Redirect to ItemPage where comment is written

4. NavFilter

- onClickSearch: Redirect to ListPage with filter contents and search mode

## Frontend Relations


![frontcomps](https://user-images.githubusercontent.com/88565572/198822914-17bee66c-a8a6-43e0-93bc-aaa9d1cd15d8.png)

This is a summary version of relations between components (detail version in next page)


![frontcomps drawio (4)](https://user-images.githubusercontent.com/88565572/198822920-e7d9a854-03df-4c3a-a0d3-b1d31ad8c690.png)


# Backend Design

This is a description of the essential API in our service. Models are DB schema table names.

<img width="1278" alt="image" src="https://user-images.githubusercontent.com/66145493/204080259-47a538f0-a26b-46bc-94c2-8a7424721fa2.png">





# Implementation Plan

Some of our tasks have dependency components, global components, etc…, so we plan with this aspect in mind.
Every Components’ style will be completed by next week when based on the shown picture except spri. And we will 
use github assignee to make it easier to see who is currently doing tasks.

![frontcomps drawio (6)](https://user-images.githubusercontent.com/88565572/198822971-9000df00-8d18-4179-8e3a-76d8122e5f07.png)







<img width="611" alt="plan table" src="https://user-images.githubusercontent.com/88565572/198822978-c7ab3a3f-e357-4b46-9d60-c0a0feb93749.png">


### Plan for sprint 4 - 2022. 11. 12
All features planned to be implemented on sprint #3 were completely implemented. 
The plan for Sprint 4 is as follows:
![image](https://user-images.githubusercontent.com/43671432/201462787-454b294d-e933-4822-a6e9-2941ded3c25b.png) <br/>

### Plan for sprint 5 - 2022. 11. 25
All main features have been completed except for filter expansion. The remaining sub-functions will be carried out before the poster session. <br/>
![image](https://user-images.githubusercontent.com/76851886/206738007-04dba1e9-7568-4653-88ef-3bcb325291a5.png)


# Testing Plan

## Unit Testing

Every element and unit should be tested when it is finished. We would test elements by using frameworks in react and JS. We expect the coverage is over 90%

- TS: Jest, RTL
- Django: Python unit test

## Functional Testing

Every implemented function and APIs should be tested when it is finished. We will test  scenarios which we
wrote before using frameworks. We would test backend APIs corresponding to each ER diagram flow.

- TS: Jest, RTL (Mock)
- Django: Python unit test

## Acceptance & Integration Testing & Deploy

We will test our user story without humans in the loop to perform the actions. So we use Travis CI for acceptance & Integration testing which we learn practice 8.

- Acceptance & Integration: Travis CI
- Deploy: Github Actions
[Qualla](https://qualla.site/)

