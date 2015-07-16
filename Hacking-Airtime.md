Just some docs on how I'm hacking on airtime.

I use docker as my main work horse and am basing most of my work on th ubuntu image.

## start dev container

```
docker run --name=airtime-dev -p 80:8000 -v `pwd`:/airtime -ti ubuntu bash
```

If I need to restart the container (maybe after rebooting) I can do the following.

```
docker start airtime-dev
docker exec -ti airtime-dev bash
```

## full install of airtime in container

Due to the fact that I mounted my airtime working copy at ``/airtime``, I change there and use ``-I`` to make the install use ``/airtime`` as webroot.

```
cd /airtime
./install -I
```
