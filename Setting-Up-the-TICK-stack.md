We will install The Tick stack on dedicated Containers/VMs

# Influxdb Server

### First lets install a few basics: 

`apt update && apt install sudo gnupg2 apt-transport-https net-tools lsb-release -y`

### Installing Influxdb
Influx is very straightforward to install, the installation instruction can be found [url=https://docs.influxdata.com/influxdb/v1.8/introduction/install/] here[/url]. The short is:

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

## Start InfluxDB:## 

`systemctl start influxdb`
Connect to the database: 
`influx -ssl -unsafeSsl`
using the [i]-unsafeSsl[/i] option allows you to connect using localhost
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

# Pmacct Server

`apt update && apt install git libtool m4 automake pkg-config make libpcap-dev \
default-libmysqlclient-dev librabbitmq-dev libmaxminddb-dev \
libjansson-dev clang lsb-release locate gcc g++ -y && \
git clone https://github.com/pmacct/pmacct.git && \
cd pmacct && \
./autogen.sh && \
./configure --enable-ndpi --enable-geoip --enable-geoipv2 \
--enable-jansson --enable-gnutls && \
make
make install`


Optional Features:
  --disable-option-checking        ignore unrecognized --enable/--with options
  --disable-FEATURE                do not include FEATURE (same as --enable-FEATURE=no)
  --enable-FEATURE[=ARG]           include FEATURE [ARG=yes]
  --enable-silent-rules            less verbose build output (undo: "make V=1")
  --disable-silent-rules           verbose build output (undo: "make V=0")
  --enable-shared[=PKGS]           build shared libraries [default=yes]
  --enable-static[=PKGS]           build static libraries [default=yes]
  --enable-fast-install[=PKGS]     optimize for fast installation [default=yes]
  --enable-dependency-tracking     do not reject slow dependency extractors
  --disable-dependency-tracking    speeds up one-time build
  --disable-libtool-lock  		   Avoid locking (might break parallel builds)
  --disable-so                     Disable linking against shared objects (default: no)
  --enable-l2                      Enable Layer-2 features and support (default: yes)
  --enable-mysql                   Enable MySQL support (default: no)
  --enable-pgsql                   Enable PostgreSQL support (default: no)
  --enable-mongodb                 Enable MongoDB support (default: no)
  --enable-sqlite3                 Enable SQLite3 support (default: no)
  --enable-rabbitmq                Enable RabbitMQ/AMQP support (default: no)
  --enable-zmq                     Enable ZeroMQ support (default: no)
  --enable-kafka                   Enable Kafka support (default: no)
  --enable-redis                   Enable Redis support (default: no)
  --enable-gnutls                  Enable GnuTLS support (default: no)
  --enable-geoip                   Enable GeoIP support (default: no)
  --enable-geoipv2                 Enable GeoIPv2 (libmaxminddb) support (default: no)
  --enable-jansson                 Enable Jansson support (default: no)
  --enable-avro                    Enable Apache Avro support (default: no)
  --enable-serdes                  Enable Confluent schema-registry support (default: no)
  --enable-ndpi                    Enable nDPI support (default: no)
  --enable-nflog                   Enable NFLOG support (default: no)
  --enable-traffic-bins            Link IPv4/IPv6 traffic accounting binaries (default: yes)
  --enable-bgp-bins                Link BGP daemon binaries (default: yes)
  --enable-bmp-bins                Link BMP daemon binaries (default: yes)
  --enable-st-bins                 Link Streaming Telemetry daemon binaries (default: yes)
  --enable-debug                   Enable debugging compiler options (default: no)