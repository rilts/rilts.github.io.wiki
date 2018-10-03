```
$ sudo apt-get update
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository ppa:certbot/certbot
$ sudo apt-get update
$ sudo apt-get install certbot
```

python3.6 버전때문에 설치가 불가능할 경우,
```
sudo -H pip2 install letsencrypt --ignore-installed six
```

```
sudo service haproxy stop
sudo certbot certonly
sudo service haproxy start
sudo mkdir -p /etc/haproxy/certs
sudo -E bash -c 'cat /etc/letsencrypt/live/panmago.com/fullchain.pem /etc/letsencrypt/live/panmago.com/privkey.pem > /etc/haproxy/certs/ssl.pem'
```
