DBHelper is a class which allows for the execution of predefined SQL statements using java method calls.

To use DBHelper in a class or method, first import it 

    import umbf16cs443.extrack.db.DBHelper

then instantiate it with its constructor:

    public DBHelper(Context context)

like so:

    DBHelper db = new DBHelper(getContext());

DBHelper maps model objects to the database and performs writes, reads, adds, deletes, etc.  Helper methods for each model type are listed below:


## Categories

   public void addCategory(Category category)

Inserts a Category into the database.  Takes a Category object as an argument.
   
    public Category fetchCategory(int id)

Returns a Category object from the database.  Takes the id of the Category as an argument.

    public List<Category> getAllCategories()

Returns a List object containing all of the Categories in the database.  Does not take arguments.

    public int getCategoriesCount()
 
Returns an integer value equal to the number of Categories in the database.  Does not take arguments.

    public int updateCategory(Category category)

Updates the corresponding Category in the database based on changes to a Category object in memory.  Takes the category object as an argument.

    public void deleteCategory(Category category)

Deletes a Category in the database corresponding to a Category object in memory.  Takes a category as an argument.


## Reports

Check back later when this is done.

## Expenses

Check back even later when this is done.