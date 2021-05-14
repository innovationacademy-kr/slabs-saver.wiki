# 과정
1. 최신 상태의 깃 main 브랜치를 받아줍니다.
2. npm install
3. 데이터베이스를 설치합니다.
    - `sudo yum install mariadb-server`
    - 데이터베이스에 접속합니다.
    - `mysql -uroot -p`
    - slap이라는 이름의 데이터베이스를 생성합니다.
    - `create database slap;`
    - slap 데이터베이스를 사용할 유저를 생성합니다.
    - `create user 'savar'@'localhost' identified by 'saver';`
    - `grant all privileges on slap.* to 'saver'@'localhost'`
    - `flush privileges`