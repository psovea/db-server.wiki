## Access

You can access the server with 

ssh -i ~/.ssh/Amazon-server.pem ubuntu@ec2-18-224-29-151.us-east-2.compute.amazonaws.com

You can get Amazon-server.pem from Slack. The external ip for this server is 18.224.29.151

## Functionality

This server contains a MySQL-database which you can access on 18.224.29.151/phpmyadmin
The inlogdata can be found in the .env file which can be found in Slack. The file is also in ~/db-server/.env which is used by the scripts to access the database.

A PrometheusDB monitoring server runs on 18.224.29.151:9090 and PrometheusDB scraper is running on 18.224.29.151:8000. You can view incoming data here.

The main part of this server is in ~/db-server/app, which is a clone of this repo. If pulled to master, you still need to go into the server and do git pull in ~/db-server. Need to look into automatic hook later, but this has low priority.

## Endpoints

The script that runs is in ~/db-server/app/main.py and runs on a Flask Server, which listens on port 5000. The Flask-server on port 5000 runs indefinitely on a https://en.wikipedia.org/wiki/Nohup command. This is a bit hacky but works for now. Currently it has 3 endpoints: 

* 18.224.29.151:5000/insert-metrics - a POST-request endpoint. https://github.com/psovea/api-backend uses this endpoint to insert metrics into the PrometheusDB.
* 18.224.29.151:5000/insert-static - a POST-request endpoint. https://github.com/psovea/api-backend uses this endpoint to insert static data (lines, stops etc.) into the MySQL database.
* 18.224.29.151:5000/get-line-mapping - a GET-request endpoint. https://github.com/psovea/api-backend uses this to match line-numbers to transportation types. This is needed because this data is not available to the API. This returns a list of mappings from line number to type - so for example {"2":"TRAM, "22":"BUS"} etc.

An endpoint for the frontend to retrieve an overview of static data will be added later.

## Run locally

If you want to run this locally to test follow the following steps:

1. Clone the repo wherever you want.
2. Add the .env file manually into /db-server/.env
3. Run the Flask server with the command 'FLASK_APP=app/main.py flask run'.
4. You might have to install a couple of python libraries (environs, MysqlConnector, json). Google how to do that, it's all pip.
5. If you want to test PrometheusDB things, you have to run Prometheus locally. Install it with https://prometheus.io/docs/prometheus/latest/getting_started/ and get the prometheus.yml file from the server with cat /etc/prometheus/prometheus.yml - After this you can run './prometheus --config.file=prometheus.yml' in the terminal, which will open localhost:9090. Then you can run the Flask server to make endpoints to localhost:8000, called by localhost:5000/<your-endpoint>
6. If you want to work with the mysql db and for some reason don't want to do it remotely, clone the db from the server and add it to your own machine, then point the .env to your own machine.