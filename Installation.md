# Installation instructions   
## System-wide installation (not recommended)
    git clone https://github.com/StanfordBioinformatics/xppf.git
    pip install -r xppf/master/requirements.txt # may require sudo

## Using virtualenv (recommended)
### Requirements
    python >= 2.7 < 3.x
    pip # http://pip.readthedocs.org/en/latest/installing.html
    virtualenv # use 'pip install virtualenv' to install

### Installation steps
    mkdir xppf
    cd xppf
    virtualenv --no-site-packages env
    source env/bin/activate
    git clone https://github.com/StanfordBioinformatics/xppf.git
    pip install -r xppf/master/requirements.txt
    xppf/master/manage.py migrate

## XPPF configuration
### Development environment
* Set RACK_ENV=development in your bash initialization script.

## Tests
To test installation, run tests
    xppf/bin/run_all_tests

## Ubuntu setup of xppf
    bash
    wget --no-check-certificate https://pypi.python.org/packages/source/s/setuptools/setuptools-1.4.2.tar.gz
    tar -xf setuptools-1.4.2.tar.gz 
    sudo python setuptools-1.4.2/setup.py install
    wget https://raw.githubusercontent.com/pypa/pip/master/contrib/get-pip.py
    sudo python get-pip.py
    sudo pip install virtualenv
    
    sudo mkdir /usr/local/lib/xppf
    cd /usr/local/lib/xppf
    git clone https://github.com/StanfordBioinformatics/xppf.git
    
    virtualenv --no-site-packages env
    source env/bin/activate
    pip install -r xppf/master/requirements.txt
    export RACK_ENV=development # For testing only! Not safe for production
    xppf/master/manage.py migrate
    xppf/bin/run_all_tests

## non-default settings
To write the default settings to file, run:

    bin/xppfserver savesettings

Then edit the file ~/.xppf/settings.json. Any changes you make there will be used when the server starts.

For example, you may wish to change the LOG_LEVEL to 'DEBUG'.

## nginx web server
Loosely following this guide:

http://epicserve-docs.readthedocs.org/en/latest/django/ubuntu-server-django-guide.html

After installing xppf, start it (on gunicorn) like this:

    cd /usr/local/lib/xppf/xppf/bin
    ./xppfserver start

Through the Azure user portal, enable the HTTP endpoint on the VM (HTTP, port 80, TCP protocol).

Then set up nginx:

    sudo aptitude install nginx

Edit this file as follows:

    /etc/nginx/sites-available/xppf.conf:

    server {
        listen       80;
        server_name  localhost;
        access_log   /var/log/nginx/xppf.access.log;
        error_log    /var/log/nginx/xppf.error.log;
    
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
    sudo ln -s ../sites-available/xppf.conf
    sudo /etc/init.d/nginx restart

## Production installation
Review the [Django deployment checklist](https://docs.djangoproject.com/en/1.8/howto/deployment/checklist/).