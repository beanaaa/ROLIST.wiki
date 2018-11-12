# Welcome to the ROLIST wiki!

## 설치하기
### 웹서버
웹서버는 APM을 설치하거나 사용 NAS를 사용하는것을 추천한다.
추천하는 조합은
1. NAS (시놀로지등)
2. Windows + Auto Setup
3. Mac + MAMP
웹서버 설치에 관한 지식이 있다면 자체적으로 설치해도 되겠다. 데이터베이스는 MySQL또는 MariaDB를 서버단 코드는 PHP 7.0 이상을 사용한다.

### MySQL, MariaDB
 - MAMP, Autoset등을 사용하면 MySQL이 자동으로 설치된다.
 - 데이터베이스 생성. 먼저 메인데이터베이스를 다음 명령어로 생성한다.
`Create database 'test';`
`Source TableStructure.sql`
 - 접속권한 확인용 데이터베이스를 다음 명령어로 생성한다.
`Create database 'login';`
`Source member.sql';`

### 설치