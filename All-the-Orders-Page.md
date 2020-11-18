## **Mobile Application**

### 1. Orders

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

### 2. Filters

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

### 3. Sort

<img src="https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/filterex.jpeg" width="200" height="395"><be>

An example of sorted records screen after applying the filter is as shown above

`Design and Implementation`

> * User can sort by Item type, Order date, Units sold, total, Unit cost as shown in the below screenshot

<img src="https://github.com/rojatkaraditi/SalesRecords/blob/master/Images/filtertype.jpeg" width="200" height="395"><be>
