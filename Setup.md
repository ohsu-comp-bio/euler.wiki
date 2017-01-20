
```
# ssh to target host ...

# install from git
git clone https://github.com/ohsu-computational-biology/euler.git
cd euler 
git checkout master
git submodule init
git submodule update
# verify correct submodule branch
cd services/dcc-portal/
git status
# ... On branch ohsu-proxy


# update docker and docker compose
sudo apt-get upgrade docker-engine
sudo curl -L "https://github.com/docker/compose/releases/download/1.9.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# set kernel param for elastic
sudo sysctl -w vm.max_map_count=262144

# setup useful aliases ... (see euler/README) 

# setup .env file 
# ... (see euler README)


# start all
docker-compose -f docker-compose.yml -f docker-compose-development.yml -f docker-compose-openstack.yml -f docker-compose-dcc.yml up

# setup users in keystone
# exec keystone ... (see euler/services/keystone README)

# run tests
# exec api ... (see euler/services/api README)

```

