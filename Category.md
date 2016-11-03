The Category Class is a model for creating, utilizing, and storing category data in the application.  It is also used to interact more seamlessly with the database.

to include a Category object in a class, first import it from its library:

    import umbf16cs443.extrack.db.models.Category

Category objects have an id parameter for use in the database, and a String attribute to store the category name.

### Constructors

There are three constructors for instantiating Category objects

    public Category() 
    
Generates an empty Category object.  You probably will not use this one.

    public Category(String name)

Generates a Category object based on a string name. 

    public Category(int id, String name)

Generates a Category object with it's database id and String value.  This is primarily for returning data from the database for DBHelper.

### Methods

The Category methods are pretty straight forward:

    public int getId()

Returns the id of this Category in the Database.  Takes no arguments.

    public void setId(int id)

Resets the id of the Category item.  This might not be necessary.  Takes an int as an argument.

    public String getCatName()

Returns the string representation of the Category object.  Takes no arguments.

    public void setCatName(String catName)

Sets the name of a Category object.  Takes a String as an argument.

    public String toString()

Probably a superfluous method.