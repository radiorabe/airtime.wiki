Just some docs on how I'm hacking on airtime.

## virtualbox

### setup machine
```
mkdir airtime-vagrant
cd airtime-vagrant
vagrant init ubuntu/trusty64
git clone https://github.com/radiorabe/airtime.git --depth=5
vagrant up --provider virtualbox
```

### install airtime

```
cd /vagrant/airtime
sudo ./install
```

## docker

I usually use docker as my main work horse and am basing most of my work on the ubuntu image.

**Don't use this** airtime won't really run on docker right...

### start dev container

```
docker run --name=airtime-dev -p 80:8000 -v `pwd`:/airtime -ti ubuntu bash
```

If I need to restart the container (maybe after rebooting) I can do the following.

```
docker start airtime-dev
docker exec -ti airtime-dev bash
```

### full install of airtime in container

Due to the fact that I mounted my airtime working copy at ``/airtime``, I change there and use ``-I`` to make the install use ``/airtime`` as webroot.

```
apt-get update
#echo 'deb http://www.rabbitmq.com/debian/ testing main' >> /etc/apt/sources.list
#curl -O https://www.rabbitmq.com/rabbitmq-signing-key-public.asc
#apt-key add rabbitmq-signing-key-public.asc
#apt-get install -y rabbitmq-server apache2 curl
#echo "[{localhost, [{loopback_users, []}]}]." > /etc/rabbitmq/rabbitmq.config
cd /airtime
./install -I -f
pg_createcluster 9.3 main --start
```


## Links

* https://github.com/okvic77/docker-airtime