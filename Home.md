Python API using Flask & SQLite Database!!

The program crud.py is used to perform CRUD operation using Python's Flask module that has the capabilities to fetch, insert, update and delete data from a table in SQLite database.
First we create a Model User having columns as id, username & email which will be the underlying table used for these operations. Then we create the structure of response of our endpoint which in our case is JSON and create instances of it.
Now, we define our methods to POST(Insert), GET(fetch), PUT(Update) and DELETE (delete) by setting route methods. For Fetch operation, there are two methods defined -

a. Get all the id's data
b. Get individual id data

Finally we call application's run method to execute the process.
API's can be run using development tools like curl, postman to access the endpoints.

Further details can be found in below article -
https://medium.com/python-pandemonium/build-simple-restful-api-with-python-and-flask-part-2-724ebf04d12