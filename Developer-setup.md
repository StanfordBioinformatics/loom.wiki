## Requirements:
* python >= 2.7 < 3.x
* pip # http://pip.readthedocs.org/en/latest/installing.html
* virtualenv # use 'pip install virtualenv' to install

## Virtualenv setup instructions
    mkdir xppf
    cd xppf
    virtualenv env
    source env/bin/activate
    git clone https://github.com/StanfordBioinformatics/xppf.git
    pip install -r xppf/requirements.txt

## XPPF configuration instructions
* Set RACK_ENV=development in your bash initialization script.