# Installing RabbitMQ as a celery broker in Ubuntu
```
echo 'deb http://www.rabbitmq.com/debian/ testing main' |         sudo tee /etc/apt/sources.list.d/rabbitmq.list
wget -O- https://www.rabbitmq.com/rabbitmq-release-signing-key.asc |         sudo apt-key add -
sudo apt-get update
sudo apt-get -y install rabbitmq-server
sudo rabbitmqctl add_user loomuser mypassword
sudo rabbitmqctl add_vhost loomvhost
sudo rabbitmqctl set_user_tags loomuser loomtag
sudo rabbitmqctl set_permissions -p loomvhost loomuser ".*" ".*" ".*"
```