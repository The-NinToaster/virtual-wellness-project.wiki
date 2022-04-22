# Using Heroku 

We use Heroku as our main hosting platform. 

Heroku does 3 things for us: 

1. It hosts our project
2. It hosts our databases 
3. It hosts our redis cache 

Using another hosting solution will require you to figure out where to host your databases and REDIS. 


# Environment Variables, the Heroku Console and Logs 

## Environment Variables

Heroku stores their environment variables under the settings tab of the application 

![image](https://user-images.githubusercontent.com/31828869/164576301-9dd41526-7b5b-47ee-bec9-95967bf28868.png)

NEVER COMMIT YOUR LOCAL `.env` FILE. EVER. This is usually covered in our `.gitignore`. Any enviroment variables Heroku needs to use must be done within that tab. It's for security purposes. 

## Heroku Console and Logs  

Heroku has a console you can access, from here you can pipe commands such as `php artisan migrate:fresh` 

![image](https://user-images.githubusercontent.com/31828869/164576550-ccaf818e-62c7-419a-be15-87f3182c4371.png)

Opening the console tab opens this tab where you can do one command at a time. 
This console will prove useful for running any command line tasks you would normally run locally within the Heroku instance. 

Similarly, you can find the application log in the same tab. 
