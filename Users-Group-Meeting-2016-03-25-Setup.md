# Overview
This contains admin setup instructions for the [March 2016 Loom Users Group meeting](https://github.com/StanfordBioinformatics/loom/wiki/Users-Group-Meeting-2016-03-25).

# Instructions
1. Create a Google Bucket where files will be stored. You must be able to grant write access to everyone participating in the User Group Meeting.
2. Launch a VM under the same project. Select "Debian 8.3", "Allow HTTP traffic", and "Allow API access to all services in the same project".
3. Connect by SSH and follow [these instructions](https://docs.docker.com/engine/installation/linux/debian/) to install Docker and add yourself to the docker group. (logout and login again for group settings to take effect.
4. Install Loom
```
sudo apt-get install build-essential libssl-dev libffi-dev python-dev
wget https://bootstrap.pypa.io/get-pip.py
sudo python get-pip.py
sudo pip install virtualenv
virtualenv loom-env
source loom-env/bin/activate
git clone https://github.com/StanfordBioinformatics/loom.git -b branch
pip install -e loom/
loom test
```
5. Start the Nginx server

Configure and enable the nginx site as described [here](https://github.com/StanfordBioinformatics/loom/wiki/Installation#nginx-web-server)

Test the site in your browser with the public IP for the VM.


