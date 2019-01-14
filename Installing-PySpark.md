# Installing PySpark
At the date this document was created(1/14/2019), the latest version of PySpark was 2.4.  Please check the PySpark download page for the latest.

Download the file with `wget http://mirror.metrocast.net/apache/spark/spark-2.4.0/spark-2.4.0-bin-hadoop2.7.tgz`
<BR>
**Notes** 
* You will need to have Java V8+ installed as per the Spark Download page.  _I used Oracle JDK 8 Update 191_<BR>
Given the way Oracle currently distributes Java, I had to download it to my local workstation first, then `scp` it to my ec2 instance.
* I also had to install glib6 using `sudo yum -y install glibc.i686` to get rid of the `/lib/ld-linux.so.2: bad ELF interpreter: No such file or directory` message
* The Java installation instructions at [Installing Java 8 on AWS EC2 Amazon Linux instance @ Dzone](https://dzone.com/articles/installing-java-8-on-aws-ec2-amazon-linux-instance) helped configure it in a proper fashion so that > 1 version of Java can be installed at the same time.  Quite handy if you install this on a VM that supports more than just this simple demo