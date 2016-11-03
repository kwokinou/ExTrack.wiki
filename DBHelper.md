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

Returns a Category object from the database.  Takes the id of the Category as a parameter

    public List<Category> getAllCategories()

Returns a List object containing all of the Categories in the database.  Does not take parameters

    public int getCategoriesCount()
 
Returns an integer value equal to the number of Categories in the database.  Takes no parameters.

    public int updateCategory(Category category)

Updates the corresponding Category in the database based on changes to a Category object in memory.  Takes the category object as a parameter.

    public void deleteCategory(Category category)

Deletes a Category in the database corresponding to a Category object in memory.


## Expenses

## Reports

