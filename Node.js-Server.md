# **SalesRecords**

## **API Design**

The API for this project allows a user to create a new account, login to the application, view sales records in the system using various filters and sort the data using various attributes. The API uses MongoDB Atlas cloud database and Digital Ocean Ubuntu droplet for hosting our API.

The end points are as follows:
1. POST: http://64.227.27.167:3000/api/v1/signup
2. GET: http://64.227.27.167:3000/api/v1/login
3. GET: http://64.227.27.167:3000/api/v1/sales
4. GET: http://64.227.27.167:3000/api/v1/profile

Before any or some of this functionality is provided, this API will execute some custom middleware as discussed below:

### `Middleware`
**1. Connecting to Database:**

Before hitting any of the above listed endpoints our API needs to connect to our MongoDB Atlas database to retrieve/save/update data. This middleware will establish this connection with the database using a database URL before processing any request. If the connection is established, the request will forward to the intended endpoint, otherwise an error response will be returned the users specifying that the database connection cannot be established.

**2. Authenticating user:**

This middleware will execute only for users who are logged into the system using either login or signup functionality. Whenever a user tries to get sales records or his/her personal profile information a JWT bearer token needs to be specified in the Authorization header in the request along with other endpoint specific data. This middleware will check for this token. If the token is not found in the request or has elapsed the duration of 1 hour since its issuance then an error response will be sent to the users with an appropriate response, otherwise on successful validation of the token the API will then proceed to fulfill the request using the appropriate endpoint. The JWT is created and validated in the API using jsonwebtoken library of node. Every issued token has 60 minutes time to live after which the token will be treated as invalid. 

Let's now discuss the API end points in details:

### `API Endpoints`

**1. POST: http://64.227.27.167:3000/api/v1/signup**

    Body:
    {
        "firstName":"robert",
        "lastName":"stark",
        "gender":"Male",
        "email":"robert@gmail.com",
        "password":"password"
    }
This endpoint is used to create and login a new user into the system. A user needs to sign up with application in order to access any functionality it offers. In order to sign in, they need to provide user first name, last name, gender, email id and password in the POST body of the request. The user will be created only if the first name and last name are alphabetic values, email id is of the correct format, gender is either Male or Female, password has length between 6 to 20 characters and all the fields specified earlier are part of the body of the request, otherwise an appropriate error response will be sent to the user. Before creating the user in our database, the password will be hashed and salted using bcryptjs library of node and this user with the hashed and salted password will be created and saved on our database. Upon successful creation of the user, the information of unique ID created automatically on our database, first name, last name, gender and email id along with a newly created and issued JWT will returned to the user. This token now can be used to use any other end point of the API (token has a time to live of 60 minutes, hence can be used to make API calls only for one hour). Email is marked as a unique field on our mongoDB database as it will be the value used for login. Hence if while creating a user a duplicate email id is provided, an error response with an appropriate message will be sent back to the user. 

**2. GET: http://64.227.27.167:3000/api/v1/login**

    Header:
    {Authorization:Basic <base64encoded_email:password>}
This end point is used to login an existing user into the API using email id and password. This is a get request, hence it will have no body. The email id and password required for login need to provided in the authorization header of the request (basic authentication). In order to provide the necessary login details the string of the format email_id:password which is base 64 encoded needs to be provided in the Authorization header. The API will then check for this header. If the header is not found, then an appropriate error response is provided sent back to the user, otherwise this header value is decoded and split the separate the email id and password. If all necessary information is not found an error response if sent, else a user with this email id is looked for in the database. If the email id is not found in the database, or the email id and provided password for it don't match to its entry in the database, an error response is sent, otherwise a successful response with logged in user information of user id, first name, last name, gender, email id along with a newly created JWT having a time to live of 60 minutes is returned to the user. This JWT can now be used to access any other endpoints of the API for up to one hour. In order the compare passwords, the incoming password is hashed and salted and compared to the hashed and salted password stored in the database.

**3. GET: http://64.227.27.167:3000/api/v1/sales**

    Header:
    {Authorization:Bearer <token>}
This endpoint will allow users to fetch the sales records in our database. At one time, user can get only 50 records. There are various query parameters that accompany this request. Let's discuss them below: 

| Query Params | Description |
| ------------ | ----------- |
| page (required) | This is a required query param. User needs to specify the page number of data which they intend to fetch from the database. 50 records will be returned with each page at a time. Eg: Page 1 will return first 50 records (index 1 to 50) in the DB and Page 2 will return next 50 records (index 51 to 100). |
| filter (optional) | User can specify a filtering key to filter the records fetched. Filter keys can only be one of the following: item_type, order_date, units_sold, unit_cost or total. These are the attributes present for every sales record in our DB. | 
| filterValue (optional) | This parameter is mandatory is a filter value is provided. Filter value is any value by which you want to search the records using the filter attribute. Here, every record having value specified in filterValue param as the value for attribute specified in filter param will be returned. Eg: if the filter is item_type and the filterValue is vege, then the endpoint will return all records having the value vege as a substring in the item_type attribute.|
| filterComparator (optional) | If the filter param specified is units_sold, unit_cost or total, then a filter comparator is mandatory. Filter comparator can be greater than, less than, greater than equal to, less than equal to and equal to. The acceptable values for this filterComparator and lt, gt, lte, gte and eq. Eg : if units_sold it the filter, 50 is the filterValue and filterComparator is lt, then the endpoint will return all records having units_sold value less than 50. 
| sortBy (optional) | User can specify a sorting key to sort the fetched records. Sorting keys can only be one of the following: item_type, order_date, units_sold, unit_cost or total. Fetched items will be sorted by the specified attribute if this option is specified. Eg: If the sortBy key is item_type, all the returned records will be sorted by their item_type. |
| sortOrder (optional) | This parameter is mandatory if a sortBy value is provided. Here, you can specify if you want your records to be sorted by ascending or descending order. This param has only 2 permissible values: asc (ascending) and desc (descending). The records will get sorted by the sortBy key in the order specified by sortOrder param. Eg: if the sortBy param has value item_type and sortOrder param has value asc, then the records will be sorted by their item_type values in ascending order. 

This endpoint will return records based on what query params are selected (50 records at a time). 

**4. GET: http://64.227.27.167:3000/api/v1/profile**

    Header:
    {Authorization:Bearer <token>}
This end point is used to fetch information of a specific user who is logged in currently. Since this is a get request, not request body is needed for this endpoint. However, as discussed earlier the token issued while login/signup needs to be provided in the Authorization header of the request if you wish to fetch the information you are requesting. If a token is found in the request, the server will decode the token and extract the user id from the token payload and check whether the user with the user id is present in the database. If either of the conditions are violated an appropriate error response will be returned to user, else a successful response having user id, first name, last name, gender and email id will be sent back to the user. 

### `Database Schema`

We have used MongoDB database for our application. The database resides on an Atlas cloud cluster. 

**1. The database has a users collection which will store the following fields when a user is created.**

<img src="https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/usersDB.png" width="1000" height="500"><br>
[Database schema](https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/usersDB.png)

- _id : This is the unique id generated by mongoDB automatically for the record entry. 
- firstName : First name of user
- lastName : Last Name of user 
- gender : User gender
- email : Email ID of user. This is a unique field, hence no two records can have the same email id (since it is used for user login)
- password : Hashed and salted value of user password.

**1. The database has a sales collection which will store the following fields for a sales record:**

<img src="https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/salesDB.png" width="1000" height="500"><br>
[Database schema](https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/salesDB.png)

- _id : This is the unique id generated by mongoDB automatically for the record entry, which is treated as our unique order id. 
- item_type : items type sold in the sales record entry.
- order_date : date when the order was placed
- units_sold : units sold in this order
- unit_cost : cost of each unit
- total : total amount paid for the order

