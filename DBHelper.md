#DBHelper()

DBHelper is a class which allows for the execution of predefined SQL statements using java method calls.

To use DBHelper in a class or method, instantiate it its constructor:

    public DBHelper(Context context)

like so:

    DBHelper db = new DBHelper(getContext());

DBHelper maps model objects to the database and performs writes, reads, adds, deletes, etc.  Helper methods for each model type are listed below:


## Categories

   public void addCategory(Category category)

   
    public Category fetchCategory(int id)

Used to retrieve a Category object from the database by id.  Dates the id of the Category as a parameter

    public List<Category> getAllCategories()



    public int getCategoriesCount()
 

    public int updateCategory(Category category)


    public void deleteCategory(Category category)


## Expenses

## Reports

