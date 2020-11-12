Keepy is a Nodejs application that uses Express to mount endpoints and MySQL as a database. Have a look at the code and pay special attention to the **routes.js** file, it contains most of the application logic. You will see that no ORM is used, which will probably be the subject to criticism on behalf of many developers. Keep(y) in mind that this is a tool designed for IoT developers, and that -usually- they are not that used to backend development. 

Keepy is named after "Gate Keeper" and the [KISS Principle](https://en.wikipedia.org/wiki/KISS_principle). That should tell you something.

## Preparing the system

You can run Keepy on any OS that can handle Nodejs and Mysql. This guide assumes you are on a fresh VPS, so you will need to install Git, Nodejs, NPM, and Mysql. Feel free to skip the ones that are already installed on your system.

```
sudo apt update
sudo apt install git nodejs npm mysql-server
```

Next, we will secure our Mysql Server. Here you will be able to define your user password, which will be needed later.
You should answer "Yes" to most of the questions asked by the script to get a secure/clean Mysql Server.

```
sudo mysql_secure_installation
```

By default, Keepy runs on the port 3002. We found that some Raspberries do not have that port available, so if you are going to be using the default port you may want to make sure it is open. Install **ufw**, enable it and allow traffic on port 3002.
If you are installing Keepy on a VPS, this step is not needed.

```
sudo apt-get install ufw
sudo ufw enable 
sudo ufw allow 3002
```

## Keepy Installation

Get the Keepy repository from the I2T Hub

```
git clone https://github.com/iot2tangle/Keepy.git
```

Head to the Keepy directory and edit the **_keepy.sql_** file to setup your mysql user and password.
By default, the user is **keepy** but you can change this.

```
CREATE USER 'keepy'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON * . * TO 'keepy'@'localhost';
ALTER USER 'keepy'@localhost IDENTIFIED WITH mysql_native_password BY 'your_password';
```

Once all the mysql related changes are done, run this command to import the database and tables needed by Keepy (it will ask for the mysql root password you set during the **_mysql_secure_installation_** configuration)

```
sudo mysql -u root -p < keepy.sql
```

Edit the **_database-config.js_** to provide the correct database name (by default, "keepy"), mysql user and password.

```
nano database-config.js
```

Run npm install to get all the needed Nodejs modules.

```
npm install 
```

Edit the .env.example file and set your Streams Gateway URL, port and endpoint. 
```
# Rename this file to .env
GATEWAY_URL=http://YOUR_GW_IP:8080/sensor_data
```

Then rename `.env.example` to `.env` to launch Keepy with the necessary ENV variables.

```
mv .env.example .env
```

Finally, run Keepy!

```
node keepy.js
```

You can now send POST/GET requests with your sensors data formatted with the I2T Standard to Keepy. Check the Endpoints section coming next to learn more about it. 

```
http://YOUR_KEEPY_HOST:3002/messages
```



## Endpoints

By default, Keepy runs on the port 3002. You can change that on the ***keepy.js*** file.

### POST `/messages`

Before pointing your sensors to Keepy, you can test it with Postman or using the following payload.

`curl --location --request POST 'YOUR_KEEPY_HOST:3002/messages' --header 'Content-Type: application/json' --data-raw '{ "iot2tangle": [ { "sensor": "Gyroscope", "data": [ { "x": "4514" }, { "y": "244" }, { "z": "-1830" } ] }, { "sensor": "Acoustic", "data": [ { "mp": "1" } ] } ], "device": "DEVICE_ID_1", "timestamp": 1558511111 }'`

[Note: When using Postman, send the data in the Body using the raw tab, and don't forget to specify the body as JSON(application/json)]

If the data is valid (validation is performed in the Streams HTTP Gateway, the validation messages are re-routed), the resulting data will be inserted into the database.

### GET `/messages`

Returns all the available messages stored in the database, sorted by descending order. It accepts the filters `limit`, which takes a number of elements, and `channelId`, which filters by Channel ID.

### GET `/messages?limit=20`

Returns the last 20 messages stored in the database, sorted by descending order. You can specify the limit parameter to the number of messages you wish to retrieve.

### GET `/messages?channelId=YOUR_CHANNEL_ID`

Returns the last 20 messages stored in the database, sorted by descending order. You can specify the limit parameter to the number of messages you wish to retrieve.

### GET `/messages?channelId=YOUR_CHANNEL_ID&limit=5`

Returns the last 5 messages that match the specified channelId, sorted by descending order.

### GET `/messages/last`

Returns the last message saved to the database.

## Tweak it!

Keepy has been coded in an as easy as possible fashion to perform a very specific task. Initially, our intention was to code it in Rust but instead, we went with Nodejs to allow users to easily adapt it to their needs.

Have fun!
