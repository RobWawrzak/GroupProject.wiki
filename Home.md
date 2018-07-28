# Welcome to the GroupProject wiki!
## JavaScript files should be named similarly to the associated html file. This will prevent merge conflicts.
* For example, 
  * login.html:login.js or 
  * commit.html:commit.js

## Please review and understand line 40 of login.js
* You can find this file under \login-dp\login.js
* This contains the user object created by firebase.auth and the reference example to the user object created in the database. The combination of these two:
  * Provides us with all the details about the user necessary to operate our app
  * Tells us when the user is logged in and when the user is logged out

## Session Varilables
* You can assume the following session are available when coding your pages:
  * userId
  * commitId
  * offerId
* Use the following command to get them
  * sessionStorage.getItem("NAME OF SESSION VARILABLE")
* If you need any more information about the object, you must use firebase.database() to access the users object specifying the UID.

## Reference Apps
  * Sample Login Page [https://robwawrzak.github.io/GroupProject/login-dp/login.html](https://robwawrzak.github.io/GroupProject/login-dp/login.html)
  * Session Variable Modifier App [https://robwawrzak.github.io/GroupProject/sessionVar/session.html](https://robwawrzak.github.io/GroupProject/sessionVar/session.html)