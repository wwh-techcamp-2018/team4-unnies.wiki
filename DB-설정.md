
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

[mysqldump]
default-character-set = utf8

[mysql]
default-character-set = utf8
```

`esc 누르고 :wq`

`# mysql -p`

`> status //출력된 결과에서 characterset: utf-8 확인`

### (5) root 계정을 통해 사용자 추가

Sequel Pro 실행 후 DB접속

name | host | username | password
--- | --- | --- | ---
연결정보이름 | localhost | root | (root비번)

추가할 계정 정보는 application.yml 파일에서 spring.profiles(development) datasource.username/password를 참고한다.

User 추가 : Users 버튼 통해서 새로운 계정 추가(username, password) + 권한(PRIVILEGES) 설정

### (6) 로컬에서 서버를 실행한 후 Hibernate 로그를 확인한다.

확인할 부분: DB에 접속이 잘 되는지, Entity에 해당하는 table이 정상적으로 생성됐는지, import.sql 쿼리문이 실행됐는지

서버에서 DB 설정 관련해서 application.yml 파일을 참고한다.

GUI 환경이 필요하다면 Sequel Pro나 MySQL Workbranch를 활용한다.