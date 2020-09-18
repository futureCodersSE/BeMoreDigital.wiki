Any data that must be kept in between uses of an app will need to be stored in a database.  Being able to read data records from the database, to create new records, update existing record and to delete records is vital to app development.

The application that manages a database is called a DATABASE ENGINE.

SQLite is a simple DATABASE ENGINE that creates and manages a database in a file on your computer and so no usernames and passwords and no complicated set up is needed.  

Before getting started, read the introduction to SQLite [here](https://www.sqlitetutorial.net/what-is-sqlite/)  

In this section you will:
[Download and install SQLite on your computer](#Download-and-install-SQLite)  
[Download and use a practice database](#Download-and-use-a-practice-database)  
[]()

# Download and install SQLite
Before you can get started, you will need to install SQLite on your computer.  Follow the instructions, carefully, [here](https://www.sqlitetutorial.net/download-install-sqlite/)  

Your sqlite software should now be stored at C:/sqlite and you should know how to run it from the command line (sqlite3)  

# Download and use a practice database

So that you can get started on learning how to read from a database, add records to it, update and delete, you can download a database from the SQLTutorial site (called chinook) and practice on that.  You will learn how to connect to the database and look at its tables through the command line.

## To get ready to use the database
In Windows Explorer, open your Documents folder and **create a new folder called **DatabasePractice**.  You will add the database to this folder when you download it.

In Visual Studio Code, select Open Folder from the File menu and select the DatabasePractice folder.

Select **New Terminal** from the Terminal menu.  Now you are ready to download the database and start to use it.  Leave Visual Studio Code open while you go [here](https://cdn.sqlitetutorial.net/wp-content/uploads/2018/03/chinook.zip) to download and inspect the database. 

You will see that a zip file, called **chinook.zip** has downloaded and is in your Downloads folder.  Right-click on the folder, select Extract All... and browse to your DatabasePractice folder.  Click **Extract** to put the database into your folder.

Now go back to Visual Studio Code  
![chinook database](https://fc-workshop-resources.s3.eu-west-2.amazonaws.com/Python/chinook.png)


[Home](https://github.com/futureCodersSE/BeMoreDigital/wiki)  ||  [Next](https://github.com/futureCodersSE/BeMoreDigital/wiki/working-with-databases)



