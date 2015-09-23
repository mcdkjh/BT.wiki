## P2XT 서버 개발 환경 셋업 

### 기본 정보 

- OS : Ubuntu 12.04.5 LTS 64bit 
- Memory : 8 GB 
- HDD : 60 GB 
- host : monster2/p2 (192.168.0.128)
- account : p2xt (with nomos, p2x)
 - p2xt, nomos 계정은 sudoer

### 서버 데몬 

- name : p2xt_main 
- MTERM_ALM : P2XT 
- meticSV port : 4885 
- mterm port : 9387 
- webHub port : 5034
- mrpDriver port : 42725
- DB : Maria DB 
- install path : /opt/p2xt/bin 
- 데몬 인스턴스 크기 : 약 2 GB 

### 계정 생성 이슈 

- p2x에서 account를 복사해서 p2xt를 만든다. 

 - [VCS 3.7 Linux전용 Account 복사해서 만들기 1.0.pdf] (http://intra.novonetworks.com:8073/p2x/P2XT/uploads/cc6e430a73786efed8b9e35309028150/VCS_3.7_Linux전용_Account_복사해서_만들기_1.0.pdf)
 - .cshrc 및 .vimrc 는 SVN 관리 대상이 아니므로 적절히 복사해서 수정해서 사용한다. 

- nomos -> p2xt 로긴시 password 생략하는 방법 
 - [SSH Password 없이 로긴 방법 1.3.pdf](http://intra.novonetworks.com:8073/p2x/P2XT/uploads/6aa59575aa036c422d7b6b6bdbc9d6cf/SSH_Password_없이_로긴_방법_1.3.pdf)

- p2x에서 복사한 소스를 p2xt svn에 commit하는 방법 
 - [svn 사용하기 1.4.doc](http://intra.novonetworks.com:8073/p2x/P2XT/uploads/4d91745d4ea182682ca66b71e59f9e6e/svn_사용하기_1.4.doc)

- p2xt 계정을 sudoer로 등록하는 방법 
 - [우분투 일반 사용자 sudo 권한 주기](http://south10.tistory.com/entry/%EC%9A%B0%EB%B6%84%ED%88%AC-%EC%9D%BC%EB%B0%98-%EC%82%AC%EC%9A%A9%EC%9E%90-sudo-%EA%B6%8C%ED%95%9C-%EC%A3%BC%EA%B8%B0)


### VCS 이슈  

- 최초에 반드시 "vcs_reconfig4 current" 명령어를 수행해야 한다. 
- 로그 아웃하고 다시 로그인 한다.
- 이후부터 v, p, lib, module 등의 명령어를 사용할 수 있게 된다. 
- p2xt의 /home/p2xt/versions/current/module.cfg에서 metisON 실행 파일명을 p2xt_main으로 수정한다. 

```
*MODULE8106 (metisON)
SOURCE:   $(LINUX_LIB)/metisON/src
INCLUDE:  $(LINUX_LIB)/metisON/include         oni
MAKEFILE: $(LINUX_LIB)/metisON/src      LINUX  on,all   <p2xt_main>
```

### 서버 포트 이슈 

- /opt/ICR/include/mterm_user.h 에 상세한 포트 정보가 있음 
- P2XT는 P2X보다 순서상 2개 뒤므로 MeticSV Port는 4885, mterm Port는 9387이 된다. 

```c
struct mterm_project_type mterm_project[] = {
    /* NOTE : it's OK to reuse ALT */
    /* Project   ALT */
    { "GP",        0 },
    { "REDMON",    0 },   /* 20141020 giy added. */
    { "RO",        1 },   /* port 9374 */ /* 2011.1104.John : added */
    { "PTS",       2 },   /* port 9375 */ /* 2011.1104.John : added */
    { "ON",        3 },   /* port 9376 */ /* 2012.0801.Sunny : added */
    // 중략 
    { "P2X",       12 },  /* port 9385 */ /* 20141117 brian */
    { "AM2",       13 },  /* port 9386 */ /* 20150612 james : added */
    { "P2XT",      14 },  /* port 9387 */ /* 20150812 john : added */
    // 중략 
    /* end of table */
    { 0, 0 }
};
```

- 위의 헤더 파일이 수정되면 관련 lib 및 실행 파일을 recomile해야 한다.
 - mterm_user.h가 수정되면 mterm, mtermlib, watchdogL, watchdog, watchdogd 를 recompile한다. 
 - mterm은 /usr/local/core 에 복사한다.
 - 위 작업은 nomos 계정에서 수행한다. 

- p2xt의 경우에는 WEBHUB_PORT, MRP_UDP_PORT도 수정한다. 
 - WEBHUB_PORT : 5034 (/home/p2xt/lib/webHub/include/config.h) 
 - MRP_UDP_PORT : 42725 (/home/p2xt/include/mrpDriver_type.h) 
 - 이 작업은 p2xt 계정에서 수행한다. 

### DB 이슈 

- 아래 명령어를 입력하여 P2XT DB를 추가한다. 

```
$ mysql -u root -p 
Enter password: f6aduReff  

MariaDB [(none)]> CREATE DATABASE P2XT DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci; 
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> CREATE USER 'p2xt'@'localhost' IDENTIFIED BY 'tiger'; 
Query OK, 1 row affected (0.00 sec)  

MariaDB [(none)]> GRANT ALL PRIVILEGES ON P2XT.* TO 'p2xt'@'localhost'; 
Query OK, 0 rows affected (0.00 sec)  

MariaDB [(none)]> FLUSH PRIVILEGES; 
Query OK, 0 rows affected (0.00 sec)  
```

- 추가된 P2XT DB 확인 

```
$ mysql -u p2xt -p -D P2XT 
Enter password: tiger  

MariaDB [P2XT]>  
MariaDB [P2XT]> show databases; 
+--------------------+ 
| Database           | 
+--------------------+ 
| P2XT               | 
| information_schema | 
| mysql              | 
| performance_schema | 
+--------------------+ 
4 rows in set (0.00 sec)   
```

- 만약 Maria DB를 최초 설치하는 경우라면 아래 문서를 참고한다. 
 - [P2NMS 서버 설치 가이드 1.1.pdf](http://intra.novonetworks.com:8073/p2x/P2XT/uploads/a5e13edeb082dddf89c41c9ed609337b/P2NMS_서버_설치_가이드_1.1.pdf)


### Compile 방법  

##### 1. nomos lib   
 - nomos 계정에서 makeall 실행 

##### 2. p2xt lib 
 - p2xt 계정에서 makeall 실행 
 - appGlobal 같은 모듈의 "p2x" 문자열을 "p2xt"로 변경해야 한다.
 - 다른 app 모듈도 ggg로 검색해서 변경한다. 
 
##### 3. p2xt metisON 
 - /home/p2xt/lib/metisON/include/cofig.h의 METICSV_SERVER_PORT 값을 4885로 수정한다. 
 - /home/p2xt/lib/metisON/src에서 make하면 아래와 같이 링크 실패 발생한다. 

```
/usr/bin/ld: cannot find -lixml
/usr/bin/ld: cannot find -licurl
/usr/bin/ld: cannot find -lmeticSV_proxy
/usr/bin/ld: cannot find -lcrypto
/usr/bin/ld: cannot find -ltoi_mariadb10
/usr/bin/ld: cannot find -ltoipak_kai_mariadb10
/usr/bin/ld: cannot find -ltoipak_dump_mariadb10
/usr/bin/ld: cannot find -lted_null
/usr/bin/ld: cannot find -lsqlite3
/usr/bin/ld: cannot find -lmeticSVHub
collect2: ld returned 1 exit status
nm --print-file-name --line-numbers --numeric-sort p2_main > p2_main.map &
map file being generated
```

##### 4. 다시 nomos lib 

- nomos 계정에서 위 lib들을 하나씩 찾아가서 make 한다. 
- 만약 compile이 실패하면 module.cfg를 확인한다. 
 - 특정 모듈이 주석처리되었을 수도 있고,  
 - #if defined(host명)으로 막아둔 경우도 있다. 

##### 5. 다시 metisON 

- /home/p2xt/lib/metisON/src에서 make 실행 
 - p2xt_main 실행 파일 생성 완료 !!! 
- p2xt_main app 으로 실행해본다. 
 - 주의 : /opt/p2xt/data 디렉토리가 반드시 생성되어 있어야 한다. 
 
##### 6. p2xt_main이 수행 실패할 경우 

- 먼저 limer를 돌려서 log를 확인해본다.

- log가 없으면 GDB를 돌려서 crash 지점을 확인한다.
  - [브레이크 거는 방법] (http://www.unknownroad.com/rtfm/gdbtut/gdbbreak.html)
  - [Next, StepInto, Continue] (http://www.unknownroad.com/rtfm/gdbtut/gdbstep.html)

- 시작은 되는데 잠시후에 죽는 경우에는 valgrind를 돌려보면 도움이 된다.
  - 실행 예) valgrind p2xt_main app 
  - [메모리 누수 Valgrind로 막아 보자] (http://forum.falinux.com/zbxe/index.php?document_srl=528619&amp;mid=lecture_tip&mid=lecture_tip)

- 수행 실패 사례 
  - WEBHUB 포트, MRPDRIVER 포트 충돌로 시작 못하는 경우가 있었다. 
  - appGlobal의 p2x 문자열을 p2xt로 변경하지 않아서 죽는 경우가 있었다. 
  - matrix table에 중복된 이름이 있어서 실행이 중단되는 경우가 있었다. 

### 패키지 생성 이슈 

- TODO
