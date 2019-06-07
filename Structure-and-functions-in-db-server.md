You can access the server with 

ssh -i ~/.ssh/Amazon-server.pem ubuntu@ec2-18-216-203-6.us-east-2.compute.amazonaws.com

You can get Amazon-server.pem from Slack. The external ip for this server is 18.216.203.6

This server contains a MySQL-database which you can access on 18.216.203.6/phpmyadmin
The inlogdata can be found in the .env file which can be found in Slack. The file is also in ~/db-server/.env which is used by the scripts to access the database.

A PrometheusDB monitoring server runs on 18.216.203.6:9090 and PrometheusDB scraper is running on 18.216.203.6:8000. You can view incoming data here.

The main part of this server is in ~/db-server/app, which is a clone of this repo. If pulled to master, you still need to go into the server and do git pull in ~/db-server. Need to look into automatic hook later, but this has low priority.

The script that runs is in ~/db-server/app/main.py and runs on a Flask Server, which listens on port 5000. Currently it has 3 endpoints: 

* 18.216.203.6:5000/insert-metrics - a POST-request endpoint. https://github.com/psovea/api-backend uses this endpoint to insert metrics into the PrometheusDB.
* 18.216.203.6:5000/insert-static - a POST-request endpoint. https://github.com/psovea/api-backend uses this endpoint to insert static data (lines, stops etc.) into the MySQL database.
* 18.216.203.6:5000/get-line-mapping - a GET-request endpoint. https://github.com/psovea/api-backend uses this to match line-numbers to transportation types. This is needed because this data is not available to the API. This returns a list of mappings from line number to type - so for example {"2":"TRAM, "22":"BUS"} etc.

An endpoint for the frontend to retrieve an overview of static data will be added later.

The Flask-server on port 5000 runs indefinitely on a https://en.wikipedia.org/wiki/Nohup command. This is a bit hacky but works for now.