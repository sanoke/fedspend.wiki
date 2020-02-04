Flask was set up on a dedicated [m5.large](https://aws.amazon.com/ec2/instance-types/m5/) EC2 instance (2 vCPUs, 8GB memory), and served with Apache Server. 

## 1 - Installation of dependencies
```bash
sudo apt update
sudo apt install apache2
sudo apt install libapache2-mod-wsgi-py3
sudo apt install python3-pip
sudo pip3 install flask
```
