                                           LAB ASSIGNMENT-10

Question:

   1.Create REST services for CRUD operation in MongoDB
   2. Use this REST services and create Web Application which should have following features:
          User can sign up or login
          After signup/login, in next page display all the users and details of user
          Provide options for update or delete user data 3.Deploy your application on to Amazon instance and share the URL.

Pages:

1. Login/Signup Page:
  
    Login/Signup are included in the same page. Login form consists of two buttons namely username and password where as sign up form consists of first name, last name, email, password, and confirm password fields. User can register by entering the details and after clicking n sign up button, page gets redirected to home page.

Login/signup page id displayed as below:

![](https://raw.githubusercontent.com/PranathiGopidi/ASE_spring-17/master/Lab-10/Documentation/login.GIF)

Entering details in order to register:

![](https://raw.githubusercontent.com/PranathiGopidi/ASE_spring-17/master/Lab-10/Documentation/signupdetails.GIF)
 
Entering username and password in order to login:

![](https://raw.githubusercontent.com/PranathiGopidi/ASE_spring-17/master/Lab-10/Documentation/login1.GIF)

2. Home Page:
    
    Home page consists of user details that are created during registration and these details are fetched from the data base. It also allows user to update and delete the details.


Home page which displays user details after signup:

![](https://raw.githubusercontent.com/PranathiGopidi/ASE_spring-17/master/Lab-10/Documentation/Homepage.GIF)

The below picture depicts the screenshot of the database before signing up:

![](https://raw.githubusercontent.com/PranathiGopidi/ASE_spring-17/master/Lab-10/Documentation/db.GIF)

Screenshot of the database after user signs up:

![](https://raw.githubusercontent.com/PranathiGopidi/ASE_spring-17/master/Lab-10/Documentation/dbinsert.GIF) 

User enters ID, first name last name and email to update the changes:

![](https://raw.githubusercontent.com/PranathiGopidi/ASE_spring-17/master/Lab-10/Documentation/update.GIF)

Here I have updated the email ID field.

The updated details are displayed in the below manner:

![](https://raw.githubusercontent.com/PranathiGopidi/ASE_spring-17/master/Lab-10/Documentation/updatedetails.GIF)

User enters ID in order to delete particular details:

![](https://raw.githubusercontent.com/PranathiGopidi/ASE_spring-17/master/Lab-10/Documentation/delete.GIF)

Here I have entered the first row details to delete.

Updated User details after deleting the first row:

![](https://raw.githubusercontent.com/PranathiGopidi/ASE_spring-17/master/Lab-10/Documentation/deteledetails.GIF)

Screenshot of database after deleting the details in the first row:

![](https://raw.githubusercontent.com/PranathiGopidi/ASE_spring-17/master/Lab-10/Documentation/dbdelete.GIF)

The application has been deployed into AWS:

![](https://raw.githubusercontent.com/PranathiGopidi/ASE_spring-17/master/Lab-10/Documentation/AWS.GIF)

URL: http://sample-env.y3xcqupzqv.us-west-2.elasticbeanstalk.com/






