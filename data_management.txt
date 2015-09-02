First, we need to make the database table classes (the models) uniform. 

This can be done to make a base dbobject class with all the needed function to Create Read Update Delete (CRUD) the data from the used table. This class uses the ShopDB class as second bridge between the real database and the model classes. 

Using the ShopDB allow us to switch databases in the future. The database has all the needed functions to talk to the database; So, there is no need to call the database directly from within other classes(already implemented in Beta4). 
