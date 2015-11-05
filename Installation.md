# Installation instructions   
## Using virtualenv (recommended)
### Requirements
    python >= 2.7 < 3.x
    pip # http://pip.readthedocs.org/en/stable/installing/
    virtualenv # use 'pip install virtualenv' to install
    Docker

### Installation steps
    mkdir loom
    cd loom
    virtualenv env
    source env/bin/activate
    git clone -b development https://github.com/StanfordBioinformatics/loom.git
    pip install -r loom/master/requirements.txt
    add these settings to your .bash_profile (or other startup script):
        export RACK_ENV=development
        export PYTHONPATH={path to loom, e.g. ~/repos/loom}:$PYTHONPATH
    loom/master/manage.py migrate

## System-wide installation (not recommended)
    git clone -b development https://github.com/StanfordBioinformatics/loom.git
    pip install -r loom/master/requirements.txt # may require sudo

## loom configuration
### Development environment
* Set RACK_ENV=development in your bash initialization script.

## Tests
To test installation, run tests
    loom/bin/run_all_tests

## Ubuntu setup of loom
    bash
    wget --no-check-certificate https://pypi.python.org/packages/source/s/setuptools/setuptools-1.4.2.tar.gz
    tar -xf setuptools-1.4.2.tar.gz 
    sudo python setuptools-1.4.2/setup.py install
    wget https://raw.githubusercontent.com/pypa/pip/master/contrib/get-pip.py
    sudo python get-pip.py
    sudo pip install virtualenv
    
    sudo mkdir /usr/local/lib/loom
    cd /usr/local/lib/loom
    git clone https://github.com/StanfordBioinformatics/loom.git
    
    virtualenv --no-site-packages env
    source env/bin/activate
    pip install -r loom/master/requirements.txt
    export RACK_ENV=development # For testing only! Not safe for production
    loom/master/manage.py migrate
    loom/bin/run_all_tests

## non-default settings
To write the default settings to file, run:

    bin/loomserver savesettings

Then edit the file ~/.loom/settings.json. Any changes you make there will be used when the server starts.

For example, you may wish to change the LOG_LEVEL to 'DEBUG'.

## nginx web server
Loosely following this guide:

http://epicserve-docs.readthedocs.org/en/latest/django/ubuntu-server-django-guide.html

After installing loom, start it (on gunicorn) like this:

    cd /usr/local/lib/loom/loom/bin
    ./loomserver start

Through the Azure user portal, enable the HTTP endpoint on the VM (HTTP, port 80, TCP protocol).

Then set up nginx:

    sudo aptitude install nginx

Edit this file as follows:

    /etc/nginx/sites-available/loom.conf:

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