## Notes on creating vector tiles

### Installing postgis

Start with a fresh install of the LTS 14.04 Ubuntu

open a terminal 

```shell
sudo apt-get update
sudo apt-get install -y postgresql postgresql-contrib
```

Install the postgis extensions
```shell
sudo apt-get install -y postgis postgresql-9.3-postgis-2.1
```
for 18.04
```
sudo apt-get update
sudo apt-get install -y postgresql postgresql-contrib
sudo apt-get install postgis
sudo su postgres
psql
select version();
10.5 ....
```
Security 
Change to trust for local from peer authentication
`sudo gedit /etc/postgresql/9.3/main/pg_hba.conf`

Page down to the bottom section of the file and adjust all local access permissions to ‘trust’. This will allow you to access the PostgreSQL database from the same machine without a password. Your configuration should contain something like this:

```
local   all             postgres                                trust

# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     trust
# IPv4 local connections:
host    all             all             127.0.0.1/32            trust
# IPv6 local connections:
host    all             all             ::1/128                 trust
```

Save and exit from nano with Ctrl-O then Ctrl-X. In order for this new configuration to take effect you need to restart the PostgreSQL process:

```
sudo service postgresql stop
sudo service postgresql start
```




