The Category Class

to include a Category object in a class, first import it from its library:

    import umbf16cs443.extrack.db.models.Category

Category objects have an id parameter for use in the database, and a String attribute to store the category name.

There are three constructors for instantiating Category objects

    public Category() 
    
Generates an empty Category object.  You probably will not use this one.

    public Category(String name)

Generates a Category object based on a string name. 

    public Category(int id, String name)

Generates a Category object with it's database id and String value.  This is primarily for returning data from the database for DBHelper.

### Methods