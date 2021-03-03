Next we will setup the PMACCT server. It has many options for additional packages and configurations.
We will be enabling a handful of these additional packages: ndpi, geoip(v2), json, and tls
# Pmacct Server

First lets install all the required software:

`apt update && apt install git libtool m4 automake pkg-config make libpcap-dev \  
default-libmysqlclient-dev librabbitmq-dev libmaxminddb-dev \  
libjansson-dev clang lsb-release locate gcc g++ -y && \  
git clone https://github.com/pmacct/pmacct.git && \  
cd pmacct && \  
./autogen.sh && \  
./configure --enable-ndpi --enable-geoipv2 \  
--enable-jansson --enable-gnutls && \  
make \  
make install`

Below are some of the additional configuration options you may want to enable. there is a good amount of database plugins, but unfortunately none for influxdb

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