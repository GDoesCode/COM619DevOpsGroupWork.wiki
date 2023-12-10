# JavaScript

##  What is JavaScript
JavaScript is a programming language that revolves around the use of scripts. Scripts are code that enable the creation of dynamically updated content, control multimedia and many more features. These scripts can be either written directly into the sites HTML pages or as separate script files that will be specified in the HTML pages. 

JavaScript is widely considered a "safe" programming language as it doesn't provide low-level access to memory or the CPU due to it's initial purpose being use in browsers which do not require this access.

JavaScript's functionality and usability greatly depend on it's running environment. In the case of our application, we are using NodeJS which supports functions allowing JavaScript to read/write files, perform network requests and many more tasks.

# NodeJS

## What is NodeJS

NodeJS is an open source server environment that is cross-platform and free to use. This technology has a range of functions such as being able to generate dynamic page content, performing a range of tasks using files on the server and can also be used to handle database data.

## Why NodeJS

This technology eliminates the waiting when handling file requests as it uses asynchronous programming which means that it doesn't have to wait for one task to be fully carried out before starting the next which makes it very time and memory efficient.


# JavaScript vs JSP

As a group we decided that using JavaScript with NodeJS would be a better option than JSP due to a better understanding and experience of the JavaScript in the development and also due to it's many advantages from a technology point of view. 

One of the main advantages of JavaScript is the simplicity and ease when developing large complex web applications. JavaScript is historically inherently fast as it can be used to build high-performance applications that can handle complex calculations and operations. As well as this, its ability to execute code on the client side also makes it faster than server-side languages such as JSP, reducing the time required for data transfer. 

One disadvantage of JSP that swayed us from using it is the difficulty for developers to perform database connectivity. After doing some research we found out that there were a range of issues faced when trying to use a database ranging from connection to missing data issues which lead us away from using JSP as we had databases at the heart of our project.

# MySQL

## What is MySQL
MySQL is the most popular open source database that is used world wide by many of the most used world applications such as Facebook, Twitter, Netflix and Uber. MySQL uses relational databases which makes use of separate tables within a database to store different data making the database more organized and structured. These factors offer a flexible programming environment when integrating with other technologies.

## How we have used Databases
We have used database in out project to store a range of data from points of interest data to user data. We have two databases: one to store the points  of interest, users data and review data (future development) and one to store the session data. The first table that stored the points of interest data  has 10 columns that store the point of interests': the ID, Name, Type, Country, Region, Longitude, Latitude, Description, Recommendations and image reference. The reviews table has three columns: review ID, POI ID and the review. The users table has four columns: the ID, username, password and admin status. The sessions database includes a sessions table which includes three columns: the session ID, expiry date and session data. 

These databases form a crucial component of the backend for our application as without them we would not be able to perform many of the key functionality and requirements.





