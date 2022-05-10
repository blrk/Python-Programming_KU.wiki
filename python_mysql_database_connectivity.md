### Install Xampp
* [https://www.c-sharpcorner.com/article/how-to-install-and-configure-xampp-in-windows-10/](https://www.c-sharpcorner.com/article/how-to-install-and-configure-xampp-in-windows-10/)

### start Xampp
* Open Xampp
* start Xampp servers
* In a browser tab enter this address : [http://localhost/](http://localhost/)
* click on the phpMyAdmin menu
* **Mac M1 users try this**
  * [https://dev.mysql.com/doc/workbench/en/wb-installing-mac.html](https://dev.mysql.com/doc/workbench/en/wb-installing-mac.html)
* **Those who have issues in installing Xampp in windows try this**
  * [https://www.simplilearn.com/tutorials/mysql-tutorial/mysql-workbench-installation](https://www.simplilearn.com/tutorials/mysql-tutorial/mysql-workbench-installation)

### Install mysql data base connecter 
* run the following command in the cmd line

```bash
conda install -c anaconda mysql-connector-python
```
* **Note: Those who are using stand-alone Python instead of anaconda use this**

``` bash
pip install mysql-connector-python 
```
* **Note:** Those who face installation error in mysql-connector-python, run this command in the console of spyder editor as given below

![https://github.com/blrk/18CS2068-20CS1002-Python-Programming-Batch4/blob/master/screen_sh/install_pip-mysql.jpeg](https://github.com/blrk/18CS2068-20CS1002-Python-Programming-Batch4/blob/master/screen_sh/install_pip-mysql.jpeg)

### Create a database
* Click on the database menu
* create database form appears
* enter the name of the database as "students" and click on the **create** button

### create a table
* Enter the name as "stu_details"
* Number of columns: 3
* Click the **Go** button
* The table structure form appears
* Enter the values as per the following screenshot
![https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/screen_sh/table.png](https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/screen_sh/table.png)
* Once all the details are entered, click the **Save** button

### Insert data into the database
* Select the insert option 
![https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/screen_sh/insert1.png](https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/screen_sh/insert1.png)
* After entering the details press the **Go** button
* Repeat the above steps to insert one more record

### verify the data
* Select the database and select the stu_details table
* you will see the data inserted.
![https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/screen_sh/screen2.png](https://github.com/blrk/18CS2068-Python-Programming-Batch4/blob/master/screen_sh/screen2.png)

### Create a python code to connect with the MySQL database
* Python is a high-level and general-purpose programming language. 
* We can also use Python with SQL. 
* In this tutorial, we will learn how to connect SQL with Python using the ‘MySQL Connector Python module. 
* The Figure given below illustrates how a connection request is sent to MySQL connector Python, how it gets accepted from the database and how the cursor is executed with result data.
![https://github.com/blrk/18CS2068-20CS1002-Python-Programming-Batch4/blob/master/screen_sh/SQLConnectionpython-660x432.jpg](https://github.com/blrk/18CS2068-20CS1002-Python-Programming-Batch4/blob/master/screen_sh/SQLConnectionpython-660x432.jpg)

### Reset or change MySQL password
* In Xampp environment MySQL uses a blank password for root
* You can refer to the following tutorial to learn, how to change the root password (if needed)
  * [https://kinsta.com/knowledgebase/xampp-mysql-password/](https://kinsta.com/knowledgebase/xampp-mysql-password/)

### Connecting to the Database
* In this example we will be connecting to the MySQL database using connect()

``` python
# Python program to connect
# to mysql database
import mysql.connector
 
# Connecting from the server
conn = mysql.connector.connect(user = 'username',
                               host = 'localhost',
                              database = 'database_name')
print(conn)

# Disconnecting from the server
conn.close()
```
* Also for the same, we can use connection.MySQLConnection() class instead of connect():

``` python 
# Python program to connect
# to mysql database

from mysql.connector import connection
 
# Connecting to the server
conn = connection.MySQLConnection(user = 'username',
                              host = 'localhost',
                              database = 'database_name')
print(conn)
 
# Disconnecting from the server
conn.close()
```

### Run Select Query 
#### cursor():
* A cursor is an object which helps to execute the query and fetch the records from the database. 
* The cursor plays a very important role in executing the query. 
* Create a cursor

```python 
mycursor = conn.cursor()
```
#### cursor.execute ():
* The execute () method helps us to execute the query and return records according to the query. 
* The syntax of the execute () function is:

```python
execute (query, args = None)
```
* Parameters :
  * query: This should be a string type.
  * Arguments: By default, the arguments are None because sometimes we can pass only a query like a SELECT query which fetches the records and does not require any values. 
  * So that’s the reason for the args=None by default. 
  * But if we want to pass the values in the case of the INSERT query, then the type of the arguments must be a tuple, list, or dict only.
* Returns:
  * It will return the count of the numbers of rows affected during the query.
* Return Type:
  * The return type will be an integer (int).
#### Fetch data -- using fetch methods
* fetchall() :arrow_right: Returns the all or remaining rows from the result set.
* fetchone() :arrow_right: This will return the single row from the result, and if there is no record to return, then it will return as None.
* fetchmany([size]) :arrow_right: This will return the number of rows as size specified from the result sets, and if there is no record to return, then it will return []. The default size is 1.

* Example code

``` python
import mysql.connector
 
# Connecting from the server
conn = mysql.connector.connect(user = 'root',
                               host = 'localhost',
                              database = 'student')
print(conn)

# preparing a cursor object
mycursor = conn.cursor()

# run a query 
mycursor.execute("SELECT * FROM stu_details")

# fetch the data from the table 
myresult = mycursor.fetchall()

# iterate through the records and print 
for x in myresult:
  print(x)

# Disconnecting from the server
conn.close()
```
* Output

```python
(101, 'Kabilan', 95)
(102, 'Sowrav', 90)
```

### Insert data into the table

```python
import mysql.connector

# Connecting from the server
conn = mysql.connector.connect(user = 'root',
                               host = 'localhost',
                              database = 'student')

# preparing a cursor object
mycursor = conn.cursor()

# get the values from the user
roll_no = int(input("Enter the register No:"))
name = input("Enter the name:")
mark = int(input("Enter the marks:"))

# prepare the query
myquery = "INSERT INTO stu_details (rollno, name, marks) VALUES (%s, %s, %s)"
val = (roll_no, name, mark)

# run the query
mycursor.execute(myquery, val)

# make the db chnages permenent
conn.commit()

# print the number of records inserted
print(mycursor.rowcount, "records inserted")

# fetch the details from the database and verify

# run a query 
mycursor.execute("SELECT * FROM stu_details")


# fetch the data from the table 
myresult = mycursor.fetchall()

#print(type(myresult))

# iterate through the records and print 
for x in myresult:
  print(x)

conn.close()
```
* Output

```python
Enter the register No:103

Enter the name:Kevin

Enter the marks:99
1 records inserted
(101, 'Kabilan', 95)
(102, 'Sowrav', 90)
(103, 'Kevin', 99)
```
