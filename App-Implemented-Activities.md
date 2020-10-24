# Our car app is consist of about 9 activities:
- Loading activity
- Main activity
- Search by name activity
- smart search activity
- user login activity 
- user register activity
- Present Car activity
- Web activity
- User guide activity

## Loading Activity
The starting activity of the app. It will delay for 2 seconds to show the logo and company details.

![image](https://gitlab.cecs.anu.edu.au/u6744849/comp2100-assignment/-/wikis/uploads/17f4200d373912508c6a3e468af04a67/image.png)

## Main Activity
After the app is loaded, app jumps into MainActivity. This activity consists of 3 buttons that jump to respective activities when clicked: Search By Name, Smart Search and How to Use.

![image](uploads/a8c6a1f94757fdf6af68fc026e97a918/image.png)



## SearchbyName Activity
Consists of a search view, recycler view and a floating action button.
- The search view listens queries of user. When the user submits a query, the search view gets to search for that particular query, and pass on the result to the recycler view.
- The recycler view shows the image and specs of a car. It is set to show the list of all cars in data by default.
- On clicked, the floating action button will reverse the order of the result shown in recycler view.

![image](uploads/dc4dc53d33d44ec6e1248c7cf4e35246/image.png)

## Smart Search Activity
Consists of one edit text view and a Go button. When Go button is clicked, the query in edit text view will be analsed using parser and return the expected result, and recycler view will show that result.
This function is only for registered users, hence before using smart search user authentication needs to be passed.

![image](uploads/93cfaf836cbf2ca8a8ff7cbccdde3d87/image.png)

### Login Activity
Login Activity reads in the user name and password, and check with the credentials stored in firebase to validate the user. If user is not registered before, then he can use "register here" button to jump to register activity and register an account.

![image](uploads/cfe55be745488f238222df4db6d627dd/image.png)

### Register Activity
User can enter an username and a password to become a registered user. After registered, user can use "login here" button to login.

![image](uploads/b8d235387fddb427f7a2f80e41d58f87/image.png)

## Present Car Activity
When one car of search result in recycler view is clicked, the car's details will be passed on to Present Car Activity and shown. There are two buttons at bottom of this page: Home button and See More button. Home button jumps to MainActivity when clicked and see more button jumps to a Web activity.

![image](uploads/6b501b6b415b536c417ea4a631befe10/image.png)

### Webview Activity
Links to the steam page of GTA5 game.


 


