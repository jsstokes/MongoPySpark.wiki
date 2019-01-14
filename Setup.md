Setting up the demo image

## Steps
1. Create an EC2 instance to use to host both MongoDB and the Spark Connector. <BR>
I typically setup an t2.medium instance (using Amazon Linux 2 as the OS/AMI) and modify the default storage to 100GB instead of the default 8GB.
1. Download MongoDB
* Setup the MongoDB Repo <BR> - the following directions were taken from [the MongoDB Documentation page](https://docs.mongodb.com/manual/tutorial/install-mongodb-enterprise-on-amazon/) and are only included here to make things concise<BR>
Create the file `/etc/yum.repos.d/mongodb-enterprise.repo` with the following content...
```properties
[mongodb-enterprise]
name=MongoDB Enterprise Repository
baseurl=https://repo.mongodb.com/yum/amazon/2/mongodb-enterprise/4.0/$basearch/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.0.asc
```
1. Install MongoDB<BR>
`sudo yum install -y mongodb-enterprise`
1. Start MongoDB using the defaults<BR>
`sudo service mongod start`