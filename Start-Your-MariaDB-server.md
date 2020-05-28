# Setting up your DataBase

* A database is a collection of information that is organized so that it can be easily accessed, managed and updated. Computer databases typically contain aggregations of data records or files, containing information about sales transactions or interactions with specific customers.
* In Our Project we are going to use MariaDB as database. [MariaDB](https://mariadb.org/download/) is an open-source relational database technology. It is a great alternative or drop-in replacement for MySQL.
* We are creating Microservices, so we need to run our MariaDB server inside docker container. You can read more about [Docker](https://docs.docker.com/) from here.
* To use docker on your system, you can use a virtual machine on your system like [Virtual Box](https://www.virtualbox.org/) or if you have MAC or Linux you can directly install docker in your system.
  
* After installing Docker, we will be using a Docker image of MariaDB Database to run the MariaDB server.
 
# Setting up your Docker Image

To setup your database using the [MariaDB image from Dockerhub](https://hub.docker.com/_/mariadb/). Run this command:

`> docker run --name db_Name -p 3306:3306 -v {PATH_TO_STORE_DATA_FROM_DATABASE_SERVER}:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=password -d mariadb:latest`

This will create a Docker container of name db_Name on your system which you can use to connect with your database. The database server is running on **Port: 3306** as defined in the docker run command.

Now, every time you want to start your database server, run docker command 

`> $ docker start db_Name`

And your Server is ready to use

**Note:** This details for MariaDB server in project is inside `/src/main/resources/application.properties` and after you clone your project successfully, then you may have to change the port number and the server IPAddress according to your MariaDB Server.
