Instructions for installing, configuring and launching [CouchDB](couchdb.apache.org/) as a service on Raspberry Pi.

# Installation

These instructions are based on Andy Felong's blog post [CouchDB 2.1 on Raspberry Pi (Raspbian Stretch)](http://andyfelong.com/2017/09/couchdb-2-1-on-raspberry-pi-raspbian-stretch/). They were modified for the latest version of CouchDB (2.1.1 as of this writing) and they assume you are installing on a Raspberry Pi 3 Model B with Raspbian Stretch.

Execute the following commands on the Raspberry Pi itself:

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
sudo mkdir -p /home/couchdb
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

# create the application log file and make sure its contents are not accessible to other users
sudo mkdir -p /var/log/couchdb
sudo touch /var/log/couchdb/couch.log
sudo chown -R couchdb:couchdb /var/log/couchdb
sudo chmod go-rx /var/log/couchdb

# clean up
cd ..
rm -rf apache-couchdb-2.1.1/
rm apache-couchdb-2.1.1.tar.gz
rm erlang_solutions.asc
```

# Configuration

This section outlines the baseline CouchDB configuration instructions. Read the official [Configuring CouchDB](http://docs.couchdb.org/en/latest/config/index.html) documentation for more advanced options.

To configure the application to allow external HTTP access, add the following line to the `[chttpd]` section of `/opt/couchdb/etc/local.ini` (**NOTE**: this option may not be necessary or desirable in production since Hoodie will likely run on the same host and act as a middle man for all interactions with CouchDB):

```
bind_address = 0.0.0.0
```

Set the application log file by adding the following lines to `/opt/couchdb/etc/local.ini`:

```
[log]
writer = file
file = /var/log/couchdb/couch.log
```

Specify the application's data directory by adding the following to the `[couchdb]` section of `/opt/couchdb/etc/local.ini`:

```
database_dir = /var/lib/couchdb
```

Increase the durability of document writes by adding the following line to the `[couchdb]` section of `/opt/couchdb/etc/local.ini`:

```
delayed_commits = false
```

# Logging

It is best practice to rotate log files on a regular basis to prevent them from ballooning out of control over time. This section describes how to configure logrotate to do so periodically (once a week) to a maximum of eight times each.

Create the file `/etc/logrotate.d/couchdb` and add the following lines to it (e.g. `sudo vi /etc/logrotate.d/couchdb`:

```
/var/log/couchdb/couch.log {
  weekly
  rotate 8
  compress
  notifempty
  missingok
}
```

# Service

This section describes how to ensure that CouchDB starts automatically whenever the Raspberry Pi boots up. It is based on James Coyle's blog post [Add systemd Startup Script For CouchDB](https://www.jamescoyle.net/how-to/2527-add-systemd-startup-script-for-couchdb).

Create the file `/etc/systemd/system/couchdb.service` and add the following lines to it (e.g. `sudo vi /etc/systemd/system/couchdb.service`):

```bash
[Unit]
Description=Apache CouchDB
After=network.target

[Service]
Type=simple
User=couchdb
ExecStart=/opt/couchdb/bin/couchdb
Restart=always

[Install]
WantedBy=multi-user.target
```

Execute the following statements to enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable couchdb.service
sudo systemctl start couchdb.service
```

# Cluster Setup

Follow the instructions from the official [First-Time Setup](http://docs.couchdb.org/en/latest/install/setup.html#install-setup) documentation to configure CouchDB as a single-node cluster. Since the bind address was already configured in a previous step of this guide, be sure to leave that field of the setup tab blank.

# Conclusion

CouchDB should now be up and running and configured to start automatically as a system service with log files automatically rotated on a weekly basis. You can manage the application in a web browser with CouchDB's Fauxton UI (e.g. http://192.168.0.48:5984/_utils/).