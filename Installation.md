# Installation instructions   
## System-wide installation (not recommended)
    git clone https://github.com/StanfordBioinformatics/xppf.git
    pip install -r xppf/requirements.txt # may require sudo

## Using virtualenv (recommended)
    mkdir xppf
    cd xppf
    virtualenv --no-site-packages env
    source env/bin/activate
    git clone https://github.com/StanfordBioinformatics/xppf.git
    pip install -r xppf/requirements.txt

## To test installation, run tests
    xppf/bin/testsrunall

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
    pip install -r xppf/requirements.txt
    export RACK_ENV=development # For testing only! Not safe for production
    xppf/server/manage.py syncdb
    xppf/bin/testsrunall
