First we will go through basic setup, and configuration of the TICK stack. We will also take a few additional steps to better secure the setup.  

# Influxdb Server

### First lets install a few basics: 

`apt update && apt install sudo gnupg2 apt-transport-https net-tools lsb-release -y`

### Installing Influxdb
Influx is very straightforward to install, the installation instruction can be found [HERE](https://docs.influxdata.com/influxdb/v1.8/introduction/install). The short is:

`
wget -qO- https://repos.influxdata.com/influxdb.key | sudo apt-key add -
source /etc/os-release
echo "deb https://repos.influxdata.com/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
apt update && apt install influxdb
`

The next step is configuring TLS certs. There are a few options for this: letsencrypt, self-signed, and of course a purchased cert
For this tutorial I'll go through Self-Signed and a basic lets encrypt config using rfc2136(dynamic dns updates)
### Create Self Signed TLS Certificates

### Create a TLS Certificate using Letsencryt and rfc2136

### Configure Influx to use TLS 
Edit `/etc/influx/influxdb.conf` with your favorite editor. I will be using nano as its simple and pre-installed.

`nano /etc/influx/influxdb.conf`

Press Ctrl + w (where) and search for [http]

Uncomment `enabled = true`

Scroll down until you see  

`auth-enabled = false`

Uncomment 

`auth-enabled = false`

Change false to true  

`auth-enabled = true`

Search for or scroll down until you see

 `https-certificate=`

Uncomment

 `https-certificate=`

Change `https-certificate = "/etc/ssl/influxdb.pem"` to your certificate location. If you are following the tutorial use 

`https-certificate = "/etc/ssl/influx/chain.pem"`

Uncomment ` https-private-key = ""`

Change ` https-private-key = ""` to the location of your private key. If you are following the tutorial use

 `https-certificate = "/etc/ssl/influx/key.pem"`

Jump all the way to the bottom (Ctrl + V scrolls quickly) 
Uncomment
 `min-version = "tls1.2"`
save your changes and exit the configuration (Ctrl + x then y then enter)

## Start InfluxDB:

`systemctl start influxdb`
Connect to the database: 
`influx -ssl -unsafeSsl`
using the `-unsafeSsl` option allows you to connect using localhost, which is not covered by the ssl certificate
Issue the auth command to set up the admin user 
`auth
username: admin(or whatever username you would like to use)
password: <your secure password>
`

### Creating a database

### Adding users for services
Now we will create users for the various applications

`create user telegraf with password <secure password>
create user kapacitor with password <secure password>
create user chrongraf with password <secure password>   ##If you are choosing to use grafana this user can be replaced with grafana`

Next we need to assign them appropriate database permissions

`grant write on <database> to telegraf
grant All on <database> to kapacitor
grant read on <database> to chronograf ##(or grafana)`

we can exit influxdb now - we are done with this serve for now

`exit`


# Telegraf Server

# Kapacitor Server

# Chronograf / Grafana Server

