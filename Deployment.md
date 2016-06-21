Tasks

- [ ] Install Ruby
- [ ] Install Redis
- [ ] Install PostgreSQL
- [ ] Install Passenger
- [ ] Deploy App

__ruby__

```bash
puppet module install --modulepath /etc/puppet/modules jdowning-rbenv
```

A manifest would be

```puppet

node "server01.domain.com" {
  class { 'rbenv':
    install_dir => '/opt/rbenv',
    latest      => true
  }
  rbenv::plugin { ['sstephenson/rbenv-vars', 'sstephenson/ruby-build']:
    latest => true
  }
  rbenv::build { ['2.3.1']:
    global => true
  }
}
```

__nodenv__

installing node is pretty much the same as install ruby with rbenv, any _latest_ node version is ok

__redis__

install package version 3 from dotdeb

__postgresql__

install usual package (no tricks here)

__passenger__

```bash
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7
apt-get install apt-transport-https ca-certificates
echo 'deb https://oss-binaries.phusionpassenger.com/apt/passenger jessie main' > /etc/apt/sources.list.d/passenger.list
apt-get install nginx-extras passenger
```

we must avoid conflict between nginx from passenger and nginx from dotdeb

__app__

```bash
apt-get install libsqlite3-dev libpq-dev
adduser app
mkdir -p /var/www/app
chown app: /var/www/app
sudo -u app -H git clone https://github.com/example42/tp-web.git code
cd /var/www/app/code
bundle install --binstubs --shebang ruby-local-exec --deployment
```

Create vhost for nginx

```
server {
    listen 80;
    server_name tpweb.com;

    # Tell Nginx and Passenger where your app's 'public' directory is
    root /var/www/app/code/public;

    # Turn on Passenger
    passenger_enabled on;
    passenger_ruby /opt/rbenv/shims/ruby;
    passenger_env_var SECRET_KEY_BASE KEY_VALUE;
}
```