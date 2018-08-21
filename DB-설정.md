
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

### (4) utf-8 설정

`$ sudo -i`

`$ vi /etc/mysql/my.cnf #에디터 열리면 아래 내용 붙여넣기`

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

`$ mysql -p #root 비밀번호 입력`

`> status #출력된 결과에서 characterset: utf-8 확인`

### (5) root 계정을 통해 사용자 추가

Sequel Pro 실행 후 DB접속

name | host | username | password
--- | --- | --- | ---
연결정보이름 | localhost | root | (root비번)

User 추가 : Users 버튼 통해서 unnies 계정 추가(username, password) + 권한(PRIVILEGES) 설정

다른 계정명으로 사용하고 싶다면 application.yml 파일에서 spring.datasource.username/password를 참고해서 수정한다.



[아직 작성중...]