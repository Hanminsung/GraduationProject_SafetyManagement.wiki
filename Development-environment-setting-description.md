### Server Setting

Access https://www.cafe24.com. Register and purchase a hosting server for your needs.
![server1](https://user-images.githubusercontent.com/23092226/41221642-ad1579a4-6d9f-11e8-9808-77205722de0d.PNG)


I bought it to make the database available to all real users. <br>
The server php file is uploaded to the server using the web ftp located on the left break. (The php file must be in the www folder on the server.) <br>
database can use mysqladmin to create a table for the structure on the server. <br>
(For the sake of study, you can install php on your own computer and then use database to access localhost)

### Add Lib

![server2](https://user-images.githubusercontent.com/23092226/41221643-ad4b6622-6d9f-11e8-8fa2-ca65a3f8d2fd.png)

After you create an Android project, you need to add one library. The volley library is a library related to http or network communication. Add it because it is needed when connecting to the server database. After adding sync, sync will be synchronized.

### Beacon Setting
![beacon3](https://user-images.githubusercontent.com/23092226/41221997-c7be0d24-6da0-11e8-8bcb-1557acd8a1e9.png)


Produce simple beacon using hm-10 Bluetooth chip. The hm-10 module is a chip that is Bluetooth communication. We need to do some work to change the chip to a beacon that shoots periodic signals. Use Aruduino to check the connection and use a serial monitor to set the beacon. The equipment identification ID uses a specific part in the ID number of the beacon.