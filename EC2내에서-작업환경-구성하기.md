# 과정
1. ec2에 접속합니다.
`ssh -i <ec2.pem> ec2-user@<ec2 ip address>`
2. ec2에서 추천해주는 대로 명령어를 실행합니다.
```bash
sudo yum update
```
2. git을 설치합니다.
```
sudo yum install git
```
3. node를 설치합니다. 그리고 $PATH에 등록해줍니다.

[node 공식사이트](https://nodejs.org/ko/download/)에서 linux binary file의 링크를 복사합니다.
```
wget https://nodejs.org/dist/v14.17.0/node-v14.17.0-linux-x64.tar.xz
tar xvf node-v14.17.0-linux-x64.tar.xz
cd node-v14.17.0-linux-x64.tar.xz
```
pwd로 현재 경로를 알아둔 뒤 복사해둡니다.
```
vi ~/.bash_profile

PATH=$PATH:<자신의 node 설치 경로>/node-v14.17.0-linux-x64/bin 붙여넣기
source ~/.bash_profile
node -v가 동작하는지 확인합시다.
```
4. Time Zone을 우리나라 시간으로 맞춰줍니다.
```
vi ~/.bash_profile
TZ='Asia/Seoul'; export TZ

source ~/.bash_profile

ls -alrt에서 디렉토리나 파일의 생성시간이 대한민국 시간과 맞으면 된겁니다.
```
5. 데이터베이스를 생성합니다.
허광남 멘토님의 [okdevty](https://okdevtv.com/mib/mariadb)의 방식을 따라서 만들면 됩니다.
```
# /etc/yum.repos.d/MariaDB.repo
# MariaDB 10.4 CentOS repository list
# http://mariadb.org/mariadb/repositories/
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.4/centos7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
```
mariadb repo파일을 생성해줍니다.
```
sudo yum install MariaDB-server MariaDB-client
sudo systemctl start mariadb
sudo mysql_secure_installation
```

```
mysql -uroot -p
create database <database name>
create user '<username>'@'localhost' identified by '<password>';
grant all privileges on <database name>.* to <아이디>@'localhost' identified by <패스워드>
flush privileges;
```
6. 레포지토리를 클론합니다.
```
git clone https://github.com/innovationacademy-kr/slaps-saver.git
```
7. 패키지를 설치합니다.
```
cd slaps-saver;
cd slaps-saver;
npm install

npm install -g pm2
```
8. nginx를 설치합니다.

허광남 멘토님의 [okdevty](https://okdevtv.com/mib/nginx)의 방식을 따라서 만들면 됩니다.

```
sudo amazon-linux-extras install nginx1.12
sudo systemctl start nginx
sudo su

vi /etc/nginx/nginx.conf

location / {
        sendfile off;
        proxy_pass         http://127.0.0.1:<어플리케이션 포트>;
        proxy_redirect     default;
        proxy_http_version 1.1;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
        proxy_max_temp_file_size 0;
    }

붙여넣습니다.

```
9. ssl적용하기
허광남 멘토님의 [okdevty](https://okdevtv.com/mib/letsencrypt)의 방식을 따라서 만들면 됩니다.

# 주의할 점 

.env.sample을 참고하여 .env를 직접 설정해줘야 합니다.