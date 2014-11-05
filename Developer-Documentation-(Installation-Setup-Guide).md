## Installation/Setup Guide

These instructions and guides are written for the PESC CDS EdExchange development directory server. The OS for this server is CentOS 6.5.

**Pre-Install Software Requirements**
* Apache Web Server
* Java JDK 7 SE (OpenJDK 64-Bit)
* Tomcat 6
* ModJK Connectory for Apache Web Server
* MariaDB
* Ant
* Maven
* Git

### Pre-Install Software Guide

**Apache Web Server**

`sudo yum install httpd`


**Java JDK 7**

```
sudo yum install java-1.7.0-openjdk
sudo yum install java-1.7.0-openjdk-devel
```

Create /etc/profile.d/java.sh file and add the following:

```
export JRE_HOME=/usr/lib/jvm/jre-1.7.0-openjdk.x86_64
export JAVA_HOME=/usr/lib/jvm/java-1.7.0
```

**Tomcat 6**

`sudo yum install tomcat6`

**ModJK (mod_proxy_ajp) Pass-through for Apache Web Server**

create a ajp.conf file in /etc/httpd/conf.d/ and add the following:
```
ProxyRequests Off
<Proxy *>
	Order deny,allow
	Deny from all
	Allow from all
</Proxy>
ProxyPass /EdExchange ajp://localhost:8009/EdExchange
ProxyPassReverse /EdExchange ajp://localhost:8009/EdExchange
```

**MariaDB**

Create a file /etc/yum.repos.d/MariaDB.repo and add the following:
```
# MariaDB 10.1 CentOS repository list
# http://mariadb.org.mariadb/repositories/
[mariadb]
name=MariaDB
baseurl=http://yum.mariadb.org/10.1/centos6-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
```

`sudo yum install MariaDB-server MariaDB-client`

**Ant**
yum will install a really old version of ant (1.7). This might work, but it would be best to have a more recent version.
Download ant binary zip file (http://mirror.sdunix.com/apache//ant/binaries/apache-ant-1.9.4-bin.zip)
Extract the contents to /opt/

Create a symbolic link of the ant executable in /usr/bin/

`sudo ln -s /opt/apache-ant-1.9.4/bin/ant /usr/bin/ant`

Create a ant.sh file in /etc/profile.d/ and add the following:

```
export ANT_HOME=/opt/apache-ant-1.9.4
PATH=$ANT_HOME/bin:$PATH
```


**Maven**
Maven is not available to install with yum. So download the zipped binary from http://supergsego.com/apache/maven/maven-3/3.2.3/binaries/apache-maven-3.2.3-bin.zip
Extract the contents to /opt/

Create a symbolic link of the maven executable in /usr/bin/

`sudo ln -s /opt/apache-maven-3.2.3/bin/mvn /usr/bin/mvn`


Create a maven.sh file in /etc/profile.d/ and add the following:

```
export MAVEN_HOME=/opt/apache-maven-3.2.3
PATH=$MAVEN_HOME/bin:$PATH
```

**Git**

`sudo yum install git`


**Pre-Install Requirements**
* Create Database schema and tables
* Add Resource to context.xml
* copy mysql jdbc connector jar to /usr/share/tomcat6/lib

