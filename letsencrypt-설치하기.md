```
$ sudo apt-get update
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository ppa:certbot/certbot
$ sudo apt-get update
$ sudo apt-get install certbot
```

python3.6 버전때문에 certbot 설치가 불가능할 경우,
```
sudo -H pip2 install letsencrypt --ignore-installed six
```

```
sudo service haproxy stop
sudo certbot certonly
sudo service haproxy start
sudo mkdir -p /etc/haproxy/certs
sudo -E bash -c 'cat /etc/letsencrypt/live/panmago.com/fullchain.pem /etc/letsencrypt/live/example.com/privkey.pem > /etc/haproxy/certs/ssl.pem'
```

#### 도메인 설정
```
sudo letsencrypt certonly --standalone
```
순서에 따라 적절한 값을 입력
모든 작업이 성공적으로 완료되면, /etc/letsencrypt/live/도메인명/ 경로 밑에 다음 4개의 파일이 생성된다.
* cert.pem: 해당 도메인에 대한 공개키 인증서
* chain.pem: Let's Encrypt chain certificate
* fullchain.pem: cert.pem and chain.pem combined
* privkey.pem:  공개키 인증서의 private key

#### haproxy용 Let's Encrypt 인증서 생성
```
sudo -E bash -c 'cat /etc/letsencrypt/live/$DOMAIN/fullchain.pem /etc/letsencrypt/live/도메인/privkey.pem > /etc/haproxy/certs/ssl.pem'
```
Haproxy의 TLS(SSL) Termination 구성을 위해 fullchain.pem 과 privkey.pem 병합한다.

cat 명령을 사용하여 단순히 두 파일을 병합하고 pem 확장자를 지정한다.

#### Haproxy 설정
```
vi /etc/haproxy/haproxy.conf

frontend https-frontend
        bind *:443 ssl crt /etc/haproxy/certs/ssl.pem
        reqadd X-Forwarded-Proto:\ https

        acl letsencrypt-acl path_beg /.well-known/acme-challenge/
        use_backend letsencrypt-backend if letsencrypt-acl

        acl example_com hdr_end(host) -i www.example.com
        use_backend example_cluster if example_com

backend example_cluster
        redirect scheme https if !{ ssl_fc }
        balance roundrobin
        option forwardfor
        server example_test1 192.168.0.2:80 check

backend letsencrypt-backend
        server letsencrypt 127.0.0.1:54321
```

#### crontab 에 인증서 자동 갱신 등록
```
10 01 * * * git clone https://github.com/certbot/certbot /opt/cerbot
00 02 * * * /opt/certbot/certbot-auto renew >> /var/log/letsencrypt/le-renew.log
```