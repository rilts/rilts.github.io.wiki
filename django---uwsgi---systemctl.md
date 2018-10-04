1. static 파일을 수집한다.
   ```
   python manage collectstatic
   ```

1. 개발 서버가 작동하는 지 확인한다.
   ```
   python manage runserver 0.0.0.0:8000
   ```

1. uWSGI 설치하기

   1. uWSGI 와 의존성이 있는 Python Development 설치
      ```
      sudo apt-get install python-dev
      ```
   1. pip 를 통해서 전체시스템에 uWSGI 설치
      ```
      sudo pip install uwsgi
      ```
   1. 설치 후 uWSGI 테스트
      ```
      uwsgi --http :8080 --home /home/user/Env/firstsite --chdir /home/user/firstsite -w firstsite.wsgi
      ```
1. 설정파일 생성
   1. /etc/uwsgi/sites 디렉토리 생성
      ```
      sudo mkdir -p /etc/uwsgi/sites
      cd /etc/uwsgi/sites
      ```
   1. 설정파일 생성
      ```
      [uwsgi]
      uid = www-data
      gid = www-data
      
      project = firstsite
      base = /home/user
      
      chdir = %(base)/%(project)
      #home = %(base)/Env/%(project) #가상환경설정(?)
      module = %(project).wsgi:application
      
      master = true
      processes = 5
      
      socket = %(base)/%(project)/%(project).sock
      logto = /var/log/nginx/uwsgi.log
      chmod-socket = 664
      vacuum = true
      ```

1. uWSGI 자동 시작 스크립트 생성
   1. 시작 스크립트 작성
      /etc/systemd/system/uwsgi.service
      ```
      [Unit]
      Description=uWSGI Emperor service
      After=syslog.target
      
      [Service]
      ExecStart=/usr/local/bin/uwsgi --emperor /etc/uwsgi/sites
      Restart=always
      KillSignal=SIGQUIT
      Type=notify
      StandardError=syslog
      NotifyAccess=all
      
      [Install]
      WantedBy=multi-user.target
      ```
   1. 새 uWSGI 서비스를 systemd에 올리기
      ```
      sudo systemctl daemon-reload
      ```
   1. 새 uWSGI 서비스 시작
      ```
      sudo systemctl start uwsgi
      ```
   1. 서버 재부팅 후에도 uWSGI 서비스 시작하도록 설정
      ```
      sudo systemctl enable uwsgi
      ```
   1. uWSGI 상태 확인
      ```
      systemctl status uwsgi
      ```
1. Nginx 설치하기
   ```
   sudo apt-get install nginx
   ```
   서버블록 설정파일
   ```
   sudo vi /etc/nginx/sites-avaliable/firstsite
   server {
       listen 80;
       server_name firstsite.com www.firstsite.com;
   
       location = /favicon.ico { access_log off; log_not_found off; }
       location /static/ {
           root /home/user/firstsite;
       }
       location /media/ {
           root /home/user/firstsite;
       }
   
       location / {
           include         uwsgi_params;
           uwsgi_pass      unix:/home/user/firstsite/firstsite.sock;
       }
   }
   ```
   sites-enabled 디렉토리에 링크 생성
   ```
   sudo ln -s /etc/nginx/sites-available/firstsite /etc/nginx/sites-enabled
   ```
   Nginx 설정파일 체크
   ```
   sudo service nginx configtest
   ```
   Nginx 재시작
   ```
   sudo service nginx restart
   ```