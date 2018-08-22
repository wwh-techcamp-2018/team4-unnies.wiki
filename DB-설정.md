
## AWS RDS

DB 엔진 : MySQL 5.7.22

DB 식별자 : team4-unnies

***

## 로컬 개발시 mysql 설정 방법 _(OS: macOS)_
### (1) 아래 링크에서 패키지(mysql-5.7.23) 다운로드

https://dev.mysql.com/downloads/mysql/5.7.html#downloads

### (2) 설치하면 임시로 발급되는 비밀번호는 반드시 기억해두자 (비밀번호 재설정시 필요)

### (3) 아래 링크를 따라 비밀번호 재설정

http://googry.tistory.com/31

### (4) DB character-set을 utf-8로 설정

`$ source .bash_profile`

`$ sudo -i`

`# mkdir /etc/mysql`

`# vi /etc/mysql/my.cnf //에디터 열리면 아래 내용 붙여넣기`

```
# for utf8 characterset
[client]
default-character-set = utf8

[mysqld]
init_connect = SET collation_connection = utf8_general_ci
init_connect = SET NAMES utf8
character-set-server = utf8
collation-server = utf8_general_ci
lower_case_table_names = 1

[mysqldump]
default-character-set = utf8

[mysql]
default-character-set = utf8
```

`esc 누르고 :wq`

`# mysql -p //명령 실행 후 db root 계정 pw 입력`

`> status //출력된 결과에서 characterset: utf-8 확인`

### (5) DB 생성, 사용자 생성 및 권한 부여

````> CREATE DATABASE IF NOT EXISTS `baemin-nanumchan` CHARACTER SET utf8 COLLATE utf8_general_ci; //DB 생성````

`> CREATE USER 'unnies'@'%' IDENTIFIED BY 'unnies'; //새로운 유저 생성`

````> GRANT ALL PRIVILEGES ON `baemin-nanumchan`.* TO `unnies`@`%`; FLUSH PRIVILEGES; //새로운 유저에게 생성한 DB에 대한 권한 부여````

### (6) 로컬에서 서버를 실행한 후 Hibernate 로그를 확인한다.

확인할 부분: DB에 접속이 잘 되는지, Entity에 해당하는 table이 생성됐는지, import.sql 쿼리문이 실행됐는지

서버에서 DB 설정 관련해서 application.yml 파일을 참고한다.

GUI 환경이 필요하다면 Sequel Pro나 MySQL Workbranch를 활용한다.