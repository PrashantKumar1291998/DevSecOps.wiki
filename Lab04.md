# Lab 04

## Instructions to Perform this Lab

## Problem Statement 1

1.Take a sample maven-based java application and try to compile it.

https://github.com/opstree/spring3hibernate.git

Spring3Hibernate - A OpsTree Sample Maven based Java Application

Step 1:

First install openjdk-11-jdk


```
sudo apt-get install openjdk-11-jdk -y
```

[[images/lab3/1.png]]



Then install maven

```
sudo apt-get install maven -y
```

[[images/lab3/2.png]]


Let's clone the repository spring3hibernate

```
git clone https://github.com/opstree/spring3hibernate.git
```


[[images/lab3/3.png]]

Step 2:

Let's compile it 

Execute 

```
mvn compile
```

It will start downloading all dependencies added in pom.xml

[[images/lab3/4.png]]


[[images/lab3/5.png]]



## Problem Statement 2

2. Execute OWASP dependency check to download the CVE database.

Step 1:

https://jeremylong.github.io/DependencyCheck/dependency-check-cli/index.html


For linux it can be installed using brew.

Install brew using script
Second command add its path to environment so you can execute it

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
```

[[images/lab3/6.png]]



[[images/lab3/7.png]]


Install owasp-dependency using command

```
brew install dependency-check
```


[[images/lab3/8.png]]


[[images/lab3/9.png]]


Execute to check help option of dependency-check

```
dependency-check -h
```

[[images/lab3/10.png]]


Dependency check always check for update with entral database until explicilty skipped it with --noupdate.


Their is no  direct option to download update only.

We can give execute the scan with minimal details

Like

```
dependency-check --project "Spring 3" --scan "spring3hibernate"

```

[[images/lab3/11.png]]



[[images/lab3/12.png]]


After database update is performed. 
It store the time and next update will be performed after 4 hours.

```
[INFO] Checking for updates
[INFO] Skipping NVD check since last check was within 4 hours.

```

## Problem Statement 3

3. Scan the application dependencies for vulnerabilities and create an HTML report for the same.


To start a scan and create a html report

We need to execute mvn package to create the spring3hibernate.war as well.

It has archive analyzer and jar analyzer.

i.e
    Archive Analyzer
        -> Zip archive format (*.zip, *.ear, *.war, *.jar, *.sar, *.apk, *.nupkg); 
        -> Tape Archive Format (*.tar); Gzip format (*.gz, *.tgz); 
        -> Bzip2 format (*.bz2, *.tbz2); RPM format (*.rpm)

    Jar Analyzer 
        -> Java archive files (*.jar); 

    It checks these files and check for any vulnerability

https://jeremylong.github.io/DependencyCheck/analyzers/index.html


```
mvn package
```

[[images/lab3/13.png]]




[[images/lab3/15.png]]



Artifact is create in target directory


[[images/lab3/14.png]]


Let's execute the scan

```
dependency-check --project "spring3hibernate" --scan  spring3hibernate/ --format HTML
```

[[images/lab3/16.png]]

As you can see it has picked archive analyzer to scan our war file

[[images/lab3/17.png]]


Let's see the html report


[[images/lab3/18.png]]



[[images/lab3/19.png]]
