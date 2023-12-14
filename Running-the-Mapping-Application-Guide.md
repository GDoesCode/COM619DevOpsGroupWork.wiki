## How to run the application locally

### Prerequisite software required to run this application locally 
* [Download NodeJS](https://nodejs.org/en/download/)
* [Download XAMPP](https://www.apachefriends.org/download.html)
* Choice of IDE is up to personal preference but here at NodeNinjas we utilised [Visual Studio Code](https://code.visualstudio.com/download) for development
### Running the application
1. Open Visual Studio Code and clone the repository:
    - In the terminal run the following command -> git clone https://github.com/GDoesCode/COM619DevOpsGroupWork.git
2. Change to the newly cloned directory:
    - cd COM619DevOpsGroupWork
3. Install all the package dependencies by running the following command in the terminal -> npm install  
4. Open the XAMPP control panel and click start on both MySQL and Apache
5. Click the Admin button next to MySQL on the control panel and this will take you to PHPMYADMIN and use the two sql files in the database folder from our cloned repository to create two databases.
6. Run the application using the terminal -> node app.mjs




## How to run the application on Azure
* All below packages must first be installed and correctly set up. The commands are to be run on the azure command line.

* Install git and clone the repository:
    - sudo yum install git
    - git clone https://github.com/GDoesCode/COM619DevOpsGroupWork.git

* Change to the newly cloned directory:
    - cd COM619DevOpsGroupWork

* Install Node.js:
    - sudo yum install npm

* To set up Open SSL:
    - Run 'sudo yum install libssl-dev' to install the OpenSSL software
    - Generate a private key with 'openssl genrsa -out key.pem'
    - Generate a Certificate Service Request (CSR) with 'openssl req -new -key key.pem -out csr.pem'
    - Generate Certificate with 'openssl x509 -req -days 9999 -in csr.pem -signkey key.pem -out cert.pem'
    - With the .pem files in the main project directory, the webapp can be run. Access with https:// prefix on port 8080

* To Set up MySQL:
    - Run the following commands in the command line to install and enable MySQL:
        - sudo yum install mysql-shell
        - sudo dnf install mysql-server
        - sudo system start mysql
        - sudo systemctl enable mysqld
    - Check mysql is running:
        - service mysqld status
    - Run the install script and create a high level password:
        - sudo mysql_secure_installation
    - MySQL must now be set up further by following these steps:
        - sudo mysql -p
        - [Enter password]
        - ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY <password>
    - Once MySQL is set up, follow the next steps to set up the database:
        - sudo mysql -p
        - [Enter password]
        - CREATE DATABASE IF NOT EXISTS pointsofinterest;
        - USE pointsofinterest;
        - ALTER TABLE pointsofinterest MODIFY COLUMN lat varchar(32);
        - ALTER TABLE pointsofinterest MODIFY COLUMN lon varchar(32);
        - ALTER TABLE poi_users MODIFY COLUMN username varchar(32);
        - ALTER TABLE poi_users MODIFY COLUMN password varchar(32);
        - ALTER TABLE poi_users ADD isAdmin varchar(32);
        - FLUSH PRIVILEGES;
        - CREATE DATABASE IF NOT EXISTS sessions;
        - USE sessions;
        - SHOW DATABASES; (points of interest and sessions database should appear here)
        - FLUSH PRIVILEGES;
    - To add the pointsofinterest and sessions databases to MySql go to the <project>/database directory and run:
        - sudo mysql -u root -p pointsofinterest < pointsofinterest.sql
        - sudo mysql -u root -p sessions < session.sql
* Once the setup is complete, run 'node app.mjs'

You will be prompted with a message stating that the server and the MySQL database are working successfully.

![image](https://github.com/GDoesCode/COM619DevOpsGroupWork/assets/91552769/7141946e-b4e7-429c-93a4-c49d3c5a4808)

After the server and database have been successfully setup and running on your Azure Virtual Machine you can then view the application by going to your Azure DNS Name on port :8080. "Your Azure DNS Name:8080"

![Home Page showcasing running application](https://github.com/GDoesCode/COM619DevOpsGroupWork/assets/91552769/c169f7bd-bde8-40d4-922d-2ac6a598180b)
**SUCCESS** You have successfully launched the application and can now use the Mapping Application made by us 

## How to run the application in Docker
* Follow the steps to run the application within Azure

* Initialise MySql in Docker:
    - sudo docker pull mysql/mysql-server:latest

* Build the docker application:
    - docker build . -t com619 --network=host

* Run the docker application:
    - sudo docker run -p 8080:8080 -d com619

After the server and database have been successfully setup and running on your Azure Virtual Machine you can then view the application by going to your Azure DNS Name on port :8080. **"Your Azure DNS Name:8080"**