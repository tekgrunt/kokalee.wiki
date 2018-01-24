These instructions are based on Andy Felong's blog post [CouchDB 2.1 on Raspberry Pi (Raspbian Stretch)](http://andyfelong.com/2017/09/couchdb-2-1-on-raspberry-pi-raspbian-stretch/). They were modified for the latest version of CouchDB (2.1.1 as of this writing). They assume that you are installing on a Raspberry Pi 3 Model B with Raspbian Stretch installed.

# Installation

```bash
# update packages & OS
sudo apt update
sudo apt upgrade

# add Erlang Solutions repository and public key to apt
wget https://packages.erlang-solutions.com/debian/erlang_solutions.asc
sudo apt-key add erlang_solutions.asc
sudo apt update

# install all build dependencies
sudo apt --no-install-recommends -y install build-essential pkg-config erlang libicu-dev libmozjs185-dev libcurl4-openssl-dev

# add couchdb user and home
sudo useradd -d /home/couchdb couchdb
sudo mkdir /home/couchdb
sudo chown couchdb:couchdb /home/couchdb

# get CouchDB source
wget https://www.apache.org/dist/couchdb/source/2.1.1/apache-couchdb-2.1.1.tar.gz
tar zxvf apache-couchdb-2.1.1.tar.gz

# configure build and make executable(s)
cd apache-couchdb-2.1.1
./configure
make release

# copy built release to couchdb user home directory
sudo cp -Rp rel/couchdb /opt/couchdb
sudo chown -R couchdb:couchdb /opt/couchdb

# create the application data directory and make sure its contents are not accessible to other users
sudo mkdir -p /var/lib/couchdb
sudo chown -R couchdb:couchdb /var/lib/couchdb
sudo chmod go-rx /var/lib/couchdb

# clean up
cd ..
rm -rf apache-couchdb-2.1.1*
```

# Configuration

To configure the application to allow external HTTP access, add the following line to the `[chttpd]` section of `/opt/couchdb/etc/local.ini`:

```
bind_address = 0.0.0.0
```

Redirect application logs to the syslog daemon by adding the following lines to `/opt/couchdb/etc/local.ini`:

```
[log]
writer = syslog
```

Specify the application's data directory by adding the following to the `[couchdb]` section of `/opt/couchdb/etc/local.ini`:

```
database_dir = /var/lib/couchdb
```

Increase the durability of document writes by adding the following line to the `[couchdb]` section of `/opt/couchdb/etc/local.ini`:

```
delayed_commits = false
```