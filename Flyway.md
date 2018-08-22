# Flyway를 위한 SQL 작성법
1. `@Entity` 업데이트 후 서버 실행해서 테이블 골격 생성 
2. **MySQL Workbench**에서 생성된 테이블을 전체 선택한 뒤 우클릭
3. `Copy to clipboard -> Create statement` 클릭 후 복사하면 **CREATE SQL**문을 만들 수 있음 
4. 새로운 버전의 SQL 파일에 붙여넣기하면 된다
5. 각 Create statement 마다 `ENGINE=InnoDB;` 로 끝나도록 뒷부분을 지운다.
---
# Flyway SQL FileName Convention
* `V_(Major version).(Minor version)__(이름).sql` 으로 통일한다.
> 예시 : V_1.08__table_schema.sql 
