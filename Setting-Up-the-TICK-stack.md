We will install The Tick stack on dedicated Containers/VMs

[b][u][size=150]Influxdb Server[/size][/u][/b]

[b]First lets install a few basics: [/b]

[code]apt update && apt install sudo gnupg2 apt-transport-https net-tools lsb-release -y[/code]

[b]Installing Influxdb[/b]
Influx is very straightforward to install, the installation instruction can be found [url=https://docs.influxdata.com/influxdb/v1.8/introduction/install/] here[/url]. The short is:

[code]
wget -qO- https://repos.influxdata.com/influxdb.key | sudo apt-key add -
source /etc/os-release
echo "deb https://repos.influxdata.com/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
apt update && apt install influxdb
[/code]

The next step is configuring TLS certs. There are a few options for this: letsencrypt, self-signed, and of course a purchased cert
For this tutorial I'll go through Self-Signed and a basic lets encrypt config using rfc2136(dynamic dns updates)
[b]Create Self Signed TLS Certificates[/b]

[b]Create a TLS Certificate using Letsencryt and rfc2136[/b]

[b]Configure Influx to use TLS [/b]
Edit [b][i]/etc/influx/influxdb.conf[/i][/b] with your favorite editor. I will be using nano as its simple and pre-installed.

[code]nano /etc/influx/influxdb.conf[/code]

Press Ctrl + w (where) and search for [http]

Uncomment [code]enabled = true[/code]

Scroll down until you see  

[code]auth-enabled = false[/code]

Uncomment 

[code]auth-enabled = false[/code]

Change false to true  

[code]auth-enabled = true[/code]

Search for or scroll down until you see

 [code]https-certificate=[/code]

Uncomment

 [code]https-certificate=[/code]

Change [code]https-certificate = "/etc/ssl/influxdb.pem"[/code] to your certificate location. If you are following the tutorial use 

[code]https-certificate = "/etc/ssl/influx/chain.pem"[/code]

Uncomment [code] https-private-key = ""[/code]

Change [code] https-private-key = ""[/code] to the location of your private key. If you are following the tutorial use

 [code]https-certificate = "/etc/ssl/influx/key.pem"[/code]

Jump all the way to the bottom (Ctrl + V scrolls quickly) 
Uncomment
 [code]min-version = "tls1.2"[/code]
save your changes and exit the configuration (Ctrl + x then y then enter)

[b][u]Start InfluxDB:[/u][/b] 

[code]systemctl start influxdb[/code]
Connect to the database: 
[code]influx -ssl -unsafeSsl[/code]
using the [i]-unsafeSsl[/i] option allows you to connect using localhost
Issue the auth command to set up the admin user 
[code]auth
username: admin(or whatever username you would like to use)
password: <your secure password>
[/code]

[b]Creating a database[/b]

[b]Adding users for services[/b]
Now we will create users for the various applications

[code]create user telegraf with password <secure password>
create user kapacitor with password <secure password>
create user chrongraf with password <secure password>   ## If you are choosing to use grafana this user can be replaced with grafana[/code]

Next we need to assign them appropriate database permissions

[code]grant write on <database> to telegraf
grant All on <database> to kapacitor
grant read on <database> to chronograf ##(or grafana)[/code]

we can exit influxdb now - we are done with this serve for now

[code]exit[/code]


[b][u][size=150]Telegraf Server[/size][/u][/b]

[b][u][size=150]Kapacitor Server[/size][/u][/b]

[b][u][size=150]Chronograf / Grafana Server[/size][/u][/b]

[b][u][size=150]Pmacct Server[/size][/u][/b]

[code]apt update && apt install git libtool m4 automake pkg-config make libpcap-dev \
default-libmysqlclient-dev librabbitmq-dev libmaxminddb-dev \
libjansson-dev clang lsb-release locate gcc g++ -y && \
git clone https://github.com/pmacct/pmacct.git && \
cd pmacct && \
./autogen.sh && \
./configure --enable-ndpi --enable-geoip --enable-geoipv2 \
--enable-jansson --enable-gnutls && \
make
make install[/code]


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