# Lab 03

## Instructions to Perform this Lab

## Problem Statement 1

1. Using your server perform cloud auditing on an AWS Cloud account and analyze the report.

Scout Suite is an open source multi-cloud security-auditing tool, which enables security posture assessment of cloud environments


Step 1

First we need to clone repository and install required packages

Clone this repository

```
git clone https://github.com/nccgroup/ScoutSuite.git
cd ScoutSuite
```

[[images/lab3/1.png]]

In order to run it we need python3 or python, pip and virtualenv.

For this demo we will use python3 .


```
sudo apt-get install python3
```

[[images/lab3/2.png]]

Let's install pip which install packages or libraries for python

```
sudo apt-get install python3-pip
```
[[images/lab3/3.png]]

Type y


Then we need to install virtualenv
virtualenv is a tool to create isolated Python environments


```
sudo pip3 install virtualenv 
```

[[images/lab3/4.png]]


Step  2: Setup Scout suite

We need to create a virtualenv venv
all dependency of scout suite will be installed in this venv.

```
virtualenv -p python3 venv
```

[[images/lab3/5.png]]

Activate the venv and install scoutsuite

```
source venv/bin/activate
pip install scoutsuite
```

[[images/lab3/6.png]]

Let's check the scout suite version and help page to see attributes it support

```
scout --version
```

[[images/lab3/7.png]]


```
scout --help
```

[[images/lab3/8.png]]


Also as you can see it supports multiple cloud.

Step 2: 

Execute scout suite on AWS or other cloud.

We will be using AWS.

We need to have access keys of a user. Either you can use existing one and create a new one:
    -> AWS Access Key 
    -> AWS Secret Key 

In AWS Console, select IAM.
Under IAM User and select User which you will use.
Click Create Access Key.

[[images/lab3/9.png]]


[[images/lab3/10.png]]

And store the credentials.



Now let's execute scout suite

Replace ACCESS and SECRET Keys

```
scout aws --access-key-id YOUR_ACCESS_KEY  --secret-access-key YOUR_SECRET_KEY 
```

[[images/lab3/11.png]]

You can see the report in chrome automatically once the process is completed.

Also report is stored in  directory scoutsuite-report in current location.


[[images/lab3/12.png]]



Now let's check the report.

Let's see the EC2


[[images/lab3/13.png]]


You can see many checks like:-
    EBS Snapshot Not Encrypted
    Security Group Opens All Ports to All
    Security Group Opens MySQL Port to All

Let's click on Security Group Opens MySQL Port to All

It means that their are some security groups where we have allowed 0.0.0.0/0 for port 3306.


[[images/lab3/21.png]]



[[images/lab3/14.png]]



So you can see all details related to flagged security group.

Let's check if this is attached to any instance.

So when you scroll down you see EC2 Network interfaces

So if it is attached to any interface you can see the attached eni id.

Example:- 

[[images/lab3/15.png]]


Also by looking at details it looks like it also has a public ip.

[[images/lab3/16.png]]


So now you should explore other checks as well


## Problem Statement 2

2. Execute OS auditing on your server and analyze the report for the same.


Step 1:

We need to install it.

```
git clone https://github.com/trimstray/otseca.git
cd otseca/ 
```

Install it by executing script

```
sudo ./setup.sh install
```
[[images/lab3/17.png]]


Step 2:

Let's execute this script

```
sudo otseca --ignore-failed --tasks system,network --output /tmp/report
```

[[images/lab3/18.png]]



[[images/lab3/19.png]]

You can see the report on console and it is save to /tmp/report as well

[[images/lab3/20.png]]


## Problem Statement 4

4. Execute CIS benchmarks on the MySQL setup created by you.

Chef InSpec is an open-source framework for testing and auditing your applications and infrastructure. Chef InSpec works by comparing the actual state of your system with the desired state that you express in easy-to-read and easy-to-write Chef InSpec code.


Step 1:

First we need a mysql

Using this tool we check the configuration of mysql, if it is set up with all security concerns or not.

You can use any existing mysql , or you can set it up using docker or AWS RDS.

Points to consider.

1. We need mysql hostname or ip address of mysql
    -> Target mysql needs to be reachble from where you will execute chef inspec.

2. We need mysql username and mysql password

You can skip this step if you already have a mysql running.

Set up mysql using docker

Execute 

```
docker run -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password mysql
```

[[images/lab3/26.png]]

now let's try to connect our mysql manually.

host    :- 127.0.0.1
username:- root
password:- password

Now in order to check our credentials, we will try to log using mysql client

Install mysql client using 

```
sudo apt-get install mysql-client
```

[[images/lab3/27.png]]


Replace username and  hostname value with yours.
Add password.

See if can login

```
mysql -h 127.0.0.1 -u root -p
```

[[images/lab3/28.png]]


Step 2:

Install chef inspec cli
Clone  mysql-baseline repository

Chef Inspec provides a script to install it's cli using.

```
curl https://omnitruck.chef.io/install.sh | sudo bash -s -- -P inspec
```

[[images/lab3/29.png]]


Let's clone mysql-baseline repository


```
git clone https://github.com/opstree-security/mysql-baseline.git
```

[[images/lab3/30.png]]


Step 3:

Execute chef inspec 

To execute chef inspec execute following command:-

```
inspec exec mysql-baseline/ --input=mysqlUser=root mysqlPassword=password host=127.0.0.1 --reporter html2:mysql.html
```

[[images/lab3/30.png]]


Type yes to accept chef licence


[[images/lab3/32.png]]

Our checks is executed and created a html report with name mysql.html


[[images/lab3/33.png]]


Open the file in any web browser

In browser type absolute the location of file

like:- /home/opstree/mysql.html


[[images/lab3/34.png]]



[[images/lab3/35.png]]


We can get how many checks it executed.
All statictics

[[images/lab3/36.png]]

It support other format as well
    json. yaml, documentation, xml


Example 

To get report in yaml 
Execute 

```
inspec exec mysql-baseline/ --input=mysqlUser=root mysqlPassword=password host=127.0.0.1 --reporter yaml:mysql.yaml
```

[[images/lab3/37.png]]



[[images/lab3/38.png]]




## Problem Statement 4

4. Execute Nmap from your local system and scan all the open ports for your given servers.

Nmap allows you to scan your network and discover not only everything connected to it, but also a wide variety of information about what's connected, what services each host is operating



Step 1:

First we need to install nmap

```
sudo apt-get install nmap -y
```

[[images/lab3/22.png]]

Now let's execute nmap in our local machine

```
nmap 192.168.1.73
```

We can specify it to port scan only for specific port ranges.

Like 0-2000

```
nmap -p 0-2000 192.168.1.73

```

[[images/lab3/25.png]]

Replace ip address

[[images/lab3/23.png]]

Nmap can be used to port scan on target of machines.

Create a file target

```
vim target
```

Add list of ips in file

Like this

```
192.168.1.73
8.8.8.8
2.2.2.2
```

```
nmap -iL target
```


[[images/lab3/24.png]]

