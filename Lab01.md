# Lab 01

## Instructions to Perform this Lab

## Problem Statement 1

1. On the provided server, download the provided application binary and run it as a service.

Step 1

Once you have downloaded the binary **directory-traversal**

You need to change the mode of this file.


Execute
```
chmod +x directory-traversal
./directory-traversal
```

[[images/4.png]]


## Problem Statement 2


2.Try to list out the directory content if we are able to list it or not.

Step 1

Execute
```
./directory-traversal
```

[[images/5.png]]

Step 2

Execute command to check /etc/passwd file

```
curl localhost:3000/../../etc/passwd
```

[[images/8.png]]


Execute command to check /etc/login.defs file


```
curl localhost:3000/../../etc/login.defs
```

[[images/9.png]]

## Problem Statement 3

3.Setup nginx as webserver and customize the configuration to stop directory traversal.


## Problem Statement 4
4.Deploy the patched version of the application and remove nginx from in-between

Step 1

Download the new pacthed version.

```
chmod +x directory-traversal-patched
./directory-traversal-patched
```


[[images/12.png]]

Step 2

Then lets execute the previous curl command.


```
curl localhost:3000/../../etc/passwd
```

Now it won't show the /etc/passwd file

Use -v to see more details 

```
curl -v localhost:3000/../../etc/passwd
```

[[images/13.png]]

Then lets another command

```
curl localhost:3000/../../etc/login.defs
curl -v localhost:3000/../../etc/login.defs
```

[[images/14.png]]

Let's check the application response

[[images/15.png]]


## Problem Statement 5


5. Install MySQL on the same server for SQL-based applications.

Step 1: Setup mysql using docker

```
docker run --name -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password mysql
```

[[images/17.png]]

Then login to mysql using

```
mysql -h 127.0.0.1  -u root -p
```
Then enter your password

[[images/19.png]]

Then create a database

```
create database login;
```

Create a table user

```
CREATE TABLE users(
    id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50),
    password VARCHAR(120)
);
```
[[images/20.png]]

Insert few entries.

```
INSERT INTO users ( username, password )
VALUES ("opstree", "password");

INSERT INTO users ( username, password )
VALUES ("admin", "root");
```
[[images/21.png]]

You have set up the mysql


## Problem Statement 6


6. Setup SQL-based application and try to inject SQL query.

Step1

Download the application and change permission .

```
chmod +x sql-app
```

Create a login.html in current directory.

```
vim login.html
```

Add following html content in file

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title></title>
</head>
<body>
    <h1>Login Page</h1>
    <form method="POST" action="/login">
        <input type="text" name="username" placeholder="username">
        <input type="password" name="password" placeholder="password">
        <input type="submit" value="Submit">
    </form>
</body>
</html>
```

Save the file and run the application

[[images/18.png]]

```
./sql-app
```

Step 2

In your browser hit 

localhost:8080/login

[[images/22.png]]

Use your username and password

[[images/23.png]]


Step 3 

Now try to login with username=opstree password=pass1' or 1=1

You will be able to login

[[images/24.png]]


## Problem Statement 7


7. To remediate SQL injection-based application, deploy the patch version of it.

Step 1

Download the pached application

Change its permission.

```
chmod +x sql-app-patched
./sql-app-patched
```

[[images/25.png]]

Now try to login with username opstree and password=pass1' or 1=1

You won't be able to login

[[images/26.png]]