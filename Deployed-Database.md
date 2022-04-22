# Accessing the database 

Heroku hosts our database via AWS. To view the data in there, you can use Heroku's Data Tool. 

To go there, press the squares or apps button, and you can check the database details yourself 

![image](https://user-images.githubusercontent.com/31828869/164576903-0a9f5ef7-a3ca-444f-a979-1196a2e0152b.png)

Once you arrive there and choose the postgres instance, you will see the following details

![image](https://user-images.githubusercontent.com/31828869/164576960-8694567c-0e15-4762-894c-dbcc46728be4.png)

From here you can choose to view the schema and view the data inside. However, you cannot change data through this or run any elaborate SQL scripts. 
For this, you must open the Database through a database tool. 

# Pinging the Database with a Database Tool 

Once you get your database visualizer of choice (I recommend HeidiSQL, it's free and open source), you can open a connection to the database. 
To get the database connection details, go to the database instance in Heroku Data and open the settings tab. 

![image](https://user-images.githubusercontent.com/31828869/164577217-1744b97a-f9fe-4d00-9907-da03606c8f92.png)

Once a connection is successful you can now modify the database as needed. 

# Updating the database after a schema change 

Sometimes schemas change or get added. To re-migrate all the tables, on the Heroku console run `php artisan migrate:fresh`. This will run all migrations once again, however the database is wiped clean. Before you run this command back up any data you want to preserve and add it back in. 
