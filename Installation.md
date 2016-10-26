# Installation instructions   

## Installing from pip using virtualenv (recommended)

### Dependencies

* python >= 2.7 < 3.x
* pip # http://pip.readthedocs.org/en/stable/installing/
* virtualenv # use 'pip install virtualenv' to install
* Docker
* gcc (Comes with XCode on Mac)
* MySQL

### Installation steps

    unset PYTHONPATH
    virtualenv loom-env
    source loom-env/bin/activate
    pip install git+git://github.com/ansible/ansible.git@v2.2.0.0-0.1.rc1
    pip install loomengine
    loom server set local
    loom server create
    loom server start

## Installation with editable git repository
### Dependencies

* python >= 2.7 < 3.x
* pip # http://pip.readthedocs.org/en/stable/installing/
* virtualenv # use 'pip install virtualenv' to install
* Docker
* gcc (Comes with XCode on Mac)
* MySQL
* git

```
unset PYTHONPATH
git clone -b development https://github.com/StanfordBioinformatics/loom.git
virtualenv loom-env
source loom-env/bin/activate
pip install git+git://github.com/ansible/ansible.git@v2.2.0.0-0.1.rc1
pip install -e loom/
loom server set local
loom server create
loom server start
```

## System-wide installation (not recommended)

### Dependencies
* python >= 2.7 < 3.x
* pip
* Docker
* gcc (Comes with XCode on Mac)

### Installation instructions
    pip install loomengine
    loom server set local
    loom server create
    loom server start

## Tests

Run tests to verify installation:

    loom test

## Ubuntu setup of loom

    bash
    sudo apt-get install build-essential libssl-dev libffi-dev python-dev # Dependencies for gcloud
    wget --no-check-certificate https://pypi.python.org/packages/source/s/setuptools/setuptools-1.4.2.tar.gz
    tar -xf setuptools-1.4.2.tar.gz 
    sudo python setuptools-1.4.2/setup.py install
    wget https://raw.githubusercontent.com/pypa/pip/master/contrib/get-pip.py
    sudo python get-pip.py
    sudo pip install virtualenv

    # Then follow setup instructions above    

## CentOS installation of Loom client
```
# Add EPEL repo and update yum
sudo yum install -y epel-release
sudo yum update -y

# Install OS-level dependencies
sudo yum install -y gcc python-devel openssl-devel libffi-devel mysql-devel python-pip git

# Install and activate virtualenv
sudo pip install virtualenv
virtualenv loom-env
source loom-env/bin/activate

# Install google_compute_engine for gsutil
pip install google_compute_engine

# Install Ansible 2.2
pip install git+git://github.com/ansible/ansible.git@v2.2.0.0-0.1.rc1

# Pull development branch of Loom (replace with other branch name as needed)
git clone -b development https://github.com/StanfordBioinformatics/loom.git

# Install Loom dependencies
pip install -e loom
```
## nginx web server

Loosely following this guide:

http://epicserve-docs.readthedocs.org/en/latest/django/ubuntu-server-django-guide.html

After installing loom, start it (on gunicorn) like this:

    loomserver start

Then set up nginx:

    sudo aptitude install nginx

Create the following content in your nginx conf file. (This will probably be ~/default.conf or /etc/nginx/sites-available/loom.conf).

    server {
        listen       80;
        server_name  localhost;
        access_log   /var/log/nginx/loom.access.log;
        error_log    /var/log/nginx/loom.error.log;
    
        location  / {
            proxy_pass            http://127.0.0.1:8000/;
            proxy_redirect        off;
            proxy_set_header      Host             $host;
            proxy_set_header      X-Real-IP        $remote_addr;
            proxy_set_header      X-Forwarded-For  $proxy_add_x_forwarded_for;
            client_max_body_size  10m;
        }
    }    

Enable the site:

    cd /etc/nginx/sites-enabled/
    sudo unlink default
    sudo ln -s ../sites-available/loom.conf
    sudo /etc/init.d/nginx restart

## Production installation

Review the [Django deployment checklist](https://docs.djangoproject.com/en/1.8/howto/deployment/checklist/).

## High-memory docker machine on mac

When running on a mac, the the docker machine uses a default memory size of 2024 MB for the VirtualBox. When you run out of memory, you will see "Killed" in the program output. If you need docker containers with higher memory, create it like this:

    docker-machine create -d virtualbox --virtualbox-memory 8192 highmem

Then you can load the necessary environment variables like this:

    eval "$(docker-machine env highmem)"

After this the docker client should be able to connect to the high memory machine. Launch the Loom server from a terminal where the highmem env settings are set.