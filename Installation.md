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