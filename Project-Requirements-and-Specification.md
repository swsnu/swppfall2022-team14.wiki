# Project Requirements and specifications - Qualla(Team 14)
## Document Revision History
- Rev. 1.0 2022-10-14 - initial version
- Rev. 1.1 2022-11-09 - Revised at the Sprint #3 : User stories for [Init Page](https://github.com/swsnu/swppfall2022-team14/wiki/Project-Requirements-and-Specification#story-7--sprint-4-) and [Navigation Bar](https://github.com/swsnu/swppfall2022-team14/wiki/Project-Requirements-and-Specification#story-5--sprint-4-) were added. Sprint labels for some user stories implemented in advance were modified.
- Rev. 1.2 2022-11-25 - Revised at the Sprint #4 : User stories for [Rating system](https://github.com/swsnu/swppfall2022-team14/wiki/Project-Requirements-and-Specification#story-4--sprint-5-) 
and [My Bookmark](https://github.com/swsnu/swppfall2022-team14/wiki/Project-Requirements-and-Specification#story-5--sprint-4--1) 

## Project Abstract
By using Qualla, people can make cocktails at home easily. Qualla is a cookbook of cocktail recipes. Using Qualla service, people can know what they need to prepare.. Additionally, the information of cocktails like ABV, price is provided with recipes. Secondly, Qualla is a community between cocktail lovers. After making cocktails with recipes on Qualla, people can share the thought that It would taste better to make it in other ways. Some users can comment on the custom recipes of others. They can communicate with each other for better recipes. Finally, Qualla recommends user fitted cocktails. When a user uploads their own ingredients, this service finds the cocktail that can be made with those ingredients or some additional ingredients. By using Qualla, get drunk with home-made cocktails. Try to be a “Qualla”.

## Customer
* People who are interested in cocktails, especially home-made cocktails.
* People who want to be a bartender.
* Beginner or Hobbyist of bartending or drinking cocktails.

## Competitive Landscape
There exist some similar services to ours such as drink pick up services or cocktail instruction sites. These services also provide information of cocktail ingredients or recipes along with filtering or classification. However, our service aims to provide user-friendly and interactive features such as managing my ingredients, registering custom cocktails, and rating cocktails.
 
There are two representative competitive services:
1. 	[daily shot](https://dailyshot.co/) :
Drink pick up service
Categorized alcohol information
 Liquor store information based on location
 
2. 	Cocktail recipe sites such as[ Absolut Drinkspiration](https://www.absolutdrinks.com/en/) :
Cocktail recipe information by ingredients, type, etc
 Rate cocktails
 Cocktail making instruction
 Cocktail photos uploaded by users( link with sns )
 User personal feature: my favorite cocktail
 

Also, there are features which make our service different from existing services:
1. 	Provide cocktail information based on user’s ingredients and taste
2. 	Sharing custom cocktail recipes




## User story(SWPP team14 - Qualla)
### Initial Page
### story 1 [ Sprint #2 ]
* **Feature**: List some popular standard cocktails
* **Actors**: Users looking for some useful cocktail recipe
* **Trigger**: Open main page
* **Scenario**:
The first page displays a list of popular cocktails at that time.
* **Acceptance Test**:
The user should see a list of popular cocktail and its length should be 20
### story 2 [ Sprint #2 ]
* **Feature**: List some popular custom cocktails
* **Actors**: Users looking for some useful custom cocktail recipe
* **Precondition**: The user must be on the initial  page
* **Trigger**: Push button to custom cocktail page. 
* **Scenario**:
The page displays a list of popular custom cocktails at that time.
* **Acceptance Test**:
The user should see a list of popular custom cocktails and its length should be 20.
### story 3 [ Sprint #2 ]
* **Feature**: List some filtered cocktails and find the full list.
* **Actors**: Users looking for the cocktail recipe
* **Precondition**: The user must be on the standard cocktail page or custom cocktail page
* **Trigger**: Set the filter for cocktails list and click the “more” button. 
* **Scenario**:
When the user sets a filter, the page should be redirected to a full list url and the filter should be maintained.
* **Acceptance Test**:
When a user sets some filter(ex. price, ingredients)
Then the url should be redirected to the full list url with filter constraints should be maintained.
### story 4 [ Sprint #3 ]
* **Feature**: Login
* **Actors**: User who wants to log in to upload his info
* **Precondition**: None
* **Trigger**: Push button to Login. 
* **Scenario**:
The page displays two input boxes which get id and password and one button “Login”
* **Exceptions**:
The user does not fill out all fields.  <br/>
The password and email are wrong.
* **Acceptance Test**:
When a user pushes the Login button on the top of the page.  <br/>
Login Modal popup.  <br/>
When the user puts the id/password and clicks the Login button.  <br/>
Then the modal is closed with the user logged in.  <br/>
### story 5 [ Sprint #3 ]
* **Feature**: Go to mypage
* **Actors**: User who wants to go mypage
* **Precondition**: The user must be logged in.
* **Trigger**: Push button to My page. 
* **Scenario**:
The page has Mypage button.
Acceptance Test:
When a user pushes the My page button on the top of the page.  <br/>
The user should be redirected to my page.
### story 6 [ Sprint #3 ]
* **Feature**: Check my store in initial page
* **Actors**: Users who wants to check my store in 
* **Precondition**: The user must be logged in.
* **Trigger**: Push the right  button to My page. 
* **Scenario**:
The page has the “My store” float button on the right side.
* **Acceptance Test**:
When a user pushes the “My store” float button on the right side.  <br/>
The subpage of my store should slide left.
### <span style="color:red">story 7 [ Sprint #4 ]</span>
* **Feature**: List cocktails that can be made with my ingredients.
* **Actors**: Users looking for cocktails that he/she can make right now with his/her ingredients
* **Precondition**: The user must be on the standard cocktail page or custom cocktail page (init page)
* **Trigger**: click 'find cocktails that can be made right now' button
* **Scenario**:
When the clicks on the 'find cocktails that can be made right now' button,
the page should be redirected to a list page showing cocktails can be made with the user's ingredients
* **Acceptance Test**:
When a user pushes the My page button on the top of the page.  <br/>
The user should be redirected to list page with the user's ingredients list params.



## Navigation Bar
### story 1 [ Sprint #2 ]
* **Feature**: List new filtered cocktails/ingredients
* **Actors**: Users looking for new filtered cocktails/ingredients
* **Precondition**: The user must be on any page except initial page
* **Trigger**: 
Select one of standard cocktail, custom cocktail, and ingredient  <br/>
Set the filter (and search word)  <br/>
Click the “search” button. 
* **Scenario**:
The page displays a new list of cocktails filtered by conditions user selected  <br/>
When the user clicks the “search” button, the page should be reconstructed with a new list
* **Acceptance Test**:
When a user selects some filter(ex. price, ingredients) and search word, and click the “search” button  <br/>
Then the user should see a new list of cocktails/ingredients that match the filter  <br/>
### story 2 [ Sprint #3 ]
* **Feature**: Show my liquor
* **Actors**: User who manages my liquor list
* **Precondition**: The user must be on any page except the initial page & The user must be logged in.
* **Trigger**: Click the “my liquor” button. 
* **Scenario**:
When the user clicks the “my liquor” button, the my liquor sidebar should be popped up on the current page  <br/>
* **Acceptance Test**:
When the user clicks the “my liquor” button  <br/>
Then the user should see my liquor list  <br/>
### story 3 [ Sprint #3 ]
* **Feature**: Upload custom recipe
* **Actors**: Users who upload a custom recipe
* **Precondition**: The user must be on any page except to initial page.  <br/>
          The user must be logged in.
* **Trigger**: Click the “upload recipe” button. 
* **Scenario**:
When a user clicks the “upload recipe” button, the modal uploading recipe should be popped up in the current page
* **Acceptance Test**:
When a user clicks the “upload recipe” button
Then the user should see a new list of cocktails that match the filter
### story 4 [ Sprint #3 ]
* **Feature**: Show my page
* **Actors**: Users who move to my page
* **Precondition**: The user must be on the cocktail list page
	          The user must be logged in.
* **Trigger**: Click the “my page” button. 
* **Scenario**:
When a user clicks the “my page” button, the url should be redirected to my page url
* **Acceptance Test**:
When a user click the “my page” button   <br/>
Then the user should see my page
### <span style="color:red">story 5 [ Sprint #4 ]</span>
* **Feature**: List cocktails that can be made with my ingredients.
* **Actors**: Users looking for cocktails that he/she can make right now with his/her ingredients
* **Precondition**: The user must be on the standard cocktail page or custom cocktail page (init page)
* **Trigger**: click 'find cocktails that can be made right now' button
* **Scenario**:
When the clicks on the 'find cocktails that can be made right now' button,
the page should be redirected to a list page showing cocktails can be made with the user's ingredients
* **Acceptance Test**:
When a user pushes the My page button on the top of the page.  <br/>
The user should be redirected to list page with the user's ingredients list params.


## Cocktail/Ingredient List Page
### story 1 [ Sprint #3 ]
* **Feature**: Show detail
* **Actors**: Users looking for details of a particular cocktail
* **Precondition**: The user must be on the cocktail/ingredient list page
* **Trigger**: Click a cocktail
* **Scenario**:
The page displays details of the cocktail that the user clicked
* **Acceptance Test**:
When a user clicks a cocktail   <br/>
Then the user should see details of the cocktail   <br/>
### story 2 [ Sprint #3 ]
* **Feature**: Show more list (pagination)
* **Actors**: Users looking for more cocktails/ingredients lists
* **Precondition**: The user must be on the cocktail/ingredient list page
* **Trigger**: Click page number button
* **Scenario**:
The page displays another list of the cocktails/ingredients
* **Acceptance Test**:
When a user clicks a page number button   <br/>
Then the user should see another list of the cocktails/ingredients   <br/>

## Item[Cocktail / Ingredient] Page
### story 1 [ Sprint #2 ]
* **Feature**: Load detail information of Item
* **Actors**: Users who click the particular cocktail in listPage
* **Precondition**: The user must be on the cocktail list page & click Item
* **Trigger**: Click a cocktail Image in list page
* **Scenario**:
The page displays details & comments of item and users can see it   <br/>
When the user clicks a cocktail   <br/>
* **Acceptance Test**:
Then the user should see details of the cocktail   <br/>
Detail ➝ name, info, price, rate, comment list etc…
### story 2 [ Sprint #3 ]
* **Feature**: Comment on Item
* **Actors**: Users who communicate about item with others
* **Precondition**: The user must be logged in
* **Trigger**: Click the text input div or re-comment button
* **Scenario**:
The page show list of comments   <br/>
Users can communicate with others   <br/>
* **Acceptance Test**:
Users can create/edit/delete comments
### story 3 [ Sprint #3 ]
* **Feature**: Search by tags
* **Actors**: Users who want search items by tag
* **Precondition**: Item must have at least 1 tag
**Trigger**: Click the tag div
* **Scenario**:
A user wants to search items with same tag
* **Acceptance Test**:
Redirect to List page   <br/>
List items which include the tag
### story 4 [ Sprint #5 ]
* **Feature**: Rate on Item
* **Actors**: Users who rate the cocktail
* **Precondition**: The user must be logged in
* **Trigger**: input rate number and click rate button
* **Scenario**:
Users can communicate with others   <br/>
* **Acceptance Test**:
The average of this cocktail in screen is changed


## Upload & Edit Page
### story 1 [ Sprint #2 ]
* **Feature**: Upload custom cocktail
* **Actors**: Users who want to share their own cocktail recipe
* **Precondition**: The user must be logged in
* **Trigger**: Click the upload button on Nav bar
* **Scenario**:
A user writes the information about cocktail   <br/>
Information: name, ingredient, method, short-info
The user uploads the cocktail image
* **Acceptance Test**:
Input text is shown correctly   <br/>
Price & ABV are calculated by information   <br/>
Images are saved well into the DB   <br/>
Reject the bad type data   <br/>
### story 2 [ Sprint #2 ]
* **Feature**: Edit custom cocktail
* **Actors**: Users who want to edit the post
* **Precondition**: The user must be author of post and logged in
* **Trigger**: Click the edit button in Item page
* **Scenario**:
A user wants to change detail   <br/>
* **Acceptance Test**:
Remain current contents   <br/>
Success the edit post, redirect to Item page

## My Page
### Story 1 [ Sprint #4 ]
* **Feature**: Manage my liquor
* **Actors**: Users who want to manage his/her ingredients he/she has
* **Precondition**: The user has to be a registered user and logged in
* **Trigger**: User clicks on the “my liquor” button on Mypage(which is clicked by default)
* **Scenario**:
The page displays a list of liquor and ingredients that the user has registered.

* **Acceptance Test**: 
When a user clicks the ‘Add’ button   <br/>
Then a modal for adding ingredients is opened.    <br/>
In the modal, the user can search for liquor and ingredients.    <br/>
After selecting the ingredients, the user clicks the 'confirm’ button to add the ingredients.   <br/>
### Story 2 [ Sprint #4 ]
* **Feature**: List my custom cocktails
* **Actors**: Users who want to check a list of custom cocktails he/she has registered
* **Precondition**: The user has to be a registered user and logged in
* **Trigger**: User clicks on the “My Cocktails” Button on Mypage
* **Scenario**: 
The page displays a list of short descriptions of custom cocktails that a user has registered.
* **Acceptance Test**:
When a user clicks the title of his/her custom cocktail, the page is redirected to the custom cocktail detail page.   <br/>
When the user clicks on the ‘Add’ button, the page is redirected to custom cocktail upload page
###  Story 3 [ Sprint #3 ]
* **Feature**: List my comments
* **Actors**: A user who wants to check a list of comments he/she has registered on cocktails
* **Precondition**: The user has to be a registered user and logged in
* **Trigger**: User clicks on the “My replies” Button on Mypage
* **Scenario**:
The page displays a list of comment previews that a user has registered to the cocktail detail page.    <br/>
The comment preview includes { cocktail name, comment preview, rate }   <br/>
* **Acceptance Test**:
When a user clicks the comment, the page is redirected to the cocktail detail page.
###  Story 4 [ Sprint #4 ]
* **Feature**: Edit account information
* **Actors**: Service user who wants to check and edit his/her account information
* **Precondition**: The user has to be a registered user and logged in
* **Trigger**: User clicks on the “manage personal information” Button on Mypage
* **Scenario**:
The page displays nickname, email, one line introduction, and profile picture of the user
* **Acceptance Test**:
When the user clicks edit icon on the right side of nickname and one line introduction, the content field is changed to input field    <br/>
The user can edit those information using input field and confirm button   <br/>
When the user clicks the 'image upload’ icon under the profile picture, a window for uploading profile image is opened. The user can post/modify profile    picture with this modal.   <br/>
When the user clicks the ‘edit password’ button, a window for verification is opened. The user can change password after verification.
###  Story 5 [ Sprint #4 ]
* **Feature**: List Bookmark cocktails
* **Actors**: Service user who wants to see my bookmark cocktails
* **Precondition**: The user has to be a registered user and logged in
* **Trigger**: User clicks on the “my bookmark” Button on Mypage
* **Scenario**:
The page displays the list of cocktails that the user bookmark
* **Acceptance Test**:
When the user clicks edit icon on the right side of nickname and one line introduction, the content field is changed to input field    <br/>
The user can edit those information using input field and confirm button   <br/>
When the user clicks the 'image upload’ icon under the profile picture, a window for uploading profile image is opened. The user can post/modify profile    picture with this modal.   <br/>
When the user clicks the ‘edit password’ button, a window for verification is opened. The user can change password after verification.

## User Interface Requirements
[figma](https://www.figma.com/file/XuV2i6yHwx5GiLTKhvI6P9/Qualla?node-id=0%3A1)   <br/>
![UI](https://user-images.githubusercontent.com/66145493/195971349-b294d9a8-c2ab-4229-b115-366b094a6d2d.png)
