# Lab01

## Instructions to Perform this Lab

## 1. On the provided server, download the provided application binary and run it as a service.

### Step 1

Once you have downloaded the binary **directory-traversal**

You need to change the mode of this directory.

For that get inside the directory where you have downloaded the file.

Execute
```
chmod +x directory-traversal
./directory-traversal
```

[[images/10.png]]

## 2.Try to list out the directory content if we are able to list it or not.

### Step 1

Execute
```
chmod +x directory-traversal
./directory-traversal
```

[[images/5.png]]

### Step 2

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


## 3.Setup nginx as webserver and customize the configuration to stop directory traversal.



## 4.Deploy the patched version of the application and remove nginx from in-between

### Step 1

Download the new pacthed version.

```
chmod +x directory-traversal-patched
./directory-traversal-patched
```


[[images/12.png]]

### Step 2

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






