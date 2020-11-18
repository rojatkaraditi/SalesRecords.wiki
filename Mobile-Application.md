# Database

We are using [Room](https://developer.android.com/jetpack/androidx/releases/room) for our on-device database.
- In the below document "database" and "on-device database" are used interchangeably.
### `Short description for Room`
- It is a layer over [SQLite](https://developer.android.com/training/data-storage/sqlite) database, Room help for use SQLite with less boilerplate.
- Room helps us to create a small(but great functionalities) on-device database.
- We can perform CRUD operations on the database using the room.

## Using Room
1. To use Database we need to create a table, using Room we can do that using a class(called as **"Entity"**) with attributes(variables ) are as a column and datatype of variables as a column datatype.
 - This app is about storing Orders which are favorite to the user, hence we are storing Order with user id and user-id and Order-id combinedly is a composite key.
 ### Entity Class
```
@Entity(primaryKeys = {"_id","user_id"})
public class Order {

    @NonNull
    String _id;

    @NonNull
    String item_type;

    @NonNull
    String order_date;

    @NonNull
    double unit_cost;

    @NonNull
    int units_sold;

    @NonNull
    double total;

    @NonNull
    String user_id;
}
```
2. Second we need a **DAO**(data access object) class. It will be used for querying the database. In this class, we need to write every possible query that we need to run the app. (Every Insert, Update, and Delete queries).
 - We need 4 queries for this app. 
  1. Insert an Order.
  2. Delete an Order.
  3. Every Order for a Specific user (we have used **LiveData** for that)
  4. Find a Specific Order for User (to check if a specific order is there for a specific user)
 ### DAO class
```
@Dao
public interface OrderDAO {

    @Insert
    void insert(Order order);

    @Delete
    int delete(Order o);

    @Query("Select * from `Order` where _id=:oId and user_id=:uid")
    Order findOrderWhereIdAndUserId(String oId, String uid);

    @Query("Select * from `Order` where user_id=:uid")
    LiveData<List<Order>> FindAllOrderForUser(String uid);
    
}
```

3. Third we need Database Class, which will provide you database instance on which we can query(using DAO). It is best practice to have one instance of Database in use for the whole app.
 - As suggested before there should be only one Database instance for the whole app, we are returning the same instance if it is present in the app.
  ### Database Constructor
```
    static RoomDataBase getDatabase(final Context ctx){
        if (instance == null){
            synchronized (RoomDataBase.class){
                if (instance == null){
                    instance = Room.databaseBuilder(ctx.getApplicationContext(), RoomDataBase.class,"room_database")
                            // wipes and rebuilds instead of migrating
                            // if no migration object
                            .fallbackToDestructiveMigration()
                            .addCallback(roomCallback)
                            .build();
                }
            }
        }
        return instance;
    }

```
## `Note: every query should not be performed on UI Thread`
## Use of ViewModel
This app also uses [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel), a class used for storing Data for Activity, and Activity can get Data back if gets destroyed for some reasons(like the rotation of device).<br>
For this app ViewModel Class is used As Mediator(as suggested by documentation) between Room and Activities and Fragments.

## **Mobile Application**

### 1. Login Screen

The screenshot as shown above is the login screen and we have two buttons in the screen which is the sign in and the sign up button

<img src="https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/LogIn_screen.jpg" width="200" height="395"><br>
[Login Screen](https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/LogIn_screen.jpg)

`Design`

In the login screen, there are four components. One is for entering the username and the other is for entering the password. If the user clicks on the login button then the user will be logged in after checking the credentials. This screen has a signup component where the user will be redirected to the signup screen explained in the next section.

`Implementation`

> * The user can enter his/her username and password and login from this screen.
> * Clicking on the signup button will redirect the user to the signup screen as shown in the screenshot below
> * If the username and password are incorrect, then incorrect username and password error will be thrown.

### 2. SignUp Screen

The screenshot as shown above is the sign up screen.

<img src="https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/sign_up_screen.jpg" width="200" height="395"><br>
[Sign Up Screen](https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/sign_up_screen.jpg)

`Design`

In the sign-up screen, the user has to enter their details using which new user login will be created.

`Implementation`

1. Password length should be min 6 and max of 20 letters.
2. The email id provide should be unique, if the user enters an id that already exists in the database then a "duplicate email id error" will be thrown. 

When the user clicks on sign up then all the above validations will be done and if all the information is then the user information will be saved in the database and the user will be redirected to the users list page.

### 3. Orders

<img src="https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/app.jpeg" width="200" height="395"><br>

The above image displays the UI of the app.

`Designa and Implementation`

> * List of all orders from the database is displayed in this activity.
> * At a time only 100 records will be displayed in the recycler view.
> * When the user scrolls to the end of the recycler view then the load more button will be displayed at the end. Clicking on the load more button will get another 50 records from the server.
> * If the recycler view already has 100 records then the first 50 records will be deleted and then the retrieved 50 records will be added in the recycler view

The load more button is displayed as shown below.

<img src="https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/loadmore.jpeg" width="200" height="395"><be>

> * There is a favorite button in every record. Clicking on the favorite button in the record will add the record to the room. And those records will be displayed in the Favorites fragment. Deselecting it will delete the favorite record from the room database. These changes can be seen in the Favorites tab screen.
> * There are sort by and filter by option available for all the records.

### 4. Filters

<img src="https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/filter.jpeg" width="200" height="395"><br>

The above image displays the UI of the app.

`Design and Implementation`

> * User can filter by Item type, Order date, Units sold, total, Unit cost.
> * Selecting the item type or order date, the user has to enter the item type or order date value correspondingly.
> * By Selecting the units sold, total, or unit cost the user has to specify the condition whether the value is equal to or greater than or less than the searching value.

After sorting the page is displayed as shown.

<img src="https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/filtername.jpeg" width="200" height="395"><br>

> * There is a favorite button in every record. Clicking on the favorite button in the record will add the record to the room. And those records will be displayed in the Favorites fragment. Deselecting it will delete the favorite record from the room database. These changes can be seen in the Favorites tab screen.
> * There are sort by and filter by option available for all the records.

### 5. Sort

<img src="https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/filterex.jpeg" width="200" height="395"><be>

An example of sorted records screen after applying the filter is as shown above

`Design and Implementation`

> * User can sort by Item type, Order date, Units sold, total, Unit cost as shown in the below screenshot

<img src="https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/filtertype.jpeg" width="200" height="395"><be>
