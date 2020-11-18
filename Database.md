# Database

We are using [Room](https://developer.android.com/jetpack/androidx/releases/room) for our on-device database.
- In the below document "database" and "on-device database" are used interchangeably.
### `Short description of Room`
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
```
@Database(entities = {Order.class}, version = 1, exportSchema = false)
public abstract class RoomDataBase extends RoomDatabase {

    private static final String TAG = "okay";

    public abstract OrderDAO orderDAO();

    private static RoomDataBase instance;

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

    private static RoomDatabase.Callback roomCallback =  new RoomDatabase.Callback(){
        @Override
        public void onOpen(@NonNull SupportSQLiteDatabase db) {
            super.onOpen(db);
            Log.d(TAG, "onOpen: Room database is opened");
        }
    };

}
```

