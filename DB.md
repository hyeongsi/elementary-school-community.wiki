
![캡처](https://github.com/hyeongsi/elementary-school-community/assets/71202869/ce23261f-8cda-4ddc-89e0-7b052552e977)



```sql

CREATE SEQUENCE SEQ_BOARD
CREATE SEQUENCE SEQ_CATEGORY
CREATE SEQUENCE SEQ_COMMENTS
CREATE SEQUENCE SEQ_MEMBER
CREATE SEQUENCE SEQ_OFFICE_OF_EDUCATION
CREATE SEQUENCE SEQ_POST

--------------------------------------------------------
--  DDL for Table SCHOOL
--------------------------------------------------------

CREATE TABLE "SCHOOL" 
(	
    "SD_SCHUL_CODE" VARCHAR2(10 BYTE), 
    "ATPT_OFCDC_SC_CODE" VARCHAR2(6 BYTE), 
    "SCHUL_NM" VARCHAR2(160 BYTE), 
    "ORG_RDNMA" VARCHAR2(200 BYTE), 
    "ORG_TELNO" VARCHAR2(20 BYTE), 
    "HMPG_ADRES" VARCHAR2(300 BYTE), 
    "FOAS_MEMRD" VARCHAR2(30 BYTE), 
    "WRITE_DATE" DATE, 
    "SCHUL_KND_SC_NM" VARCHAR2(200 BYTE), 
    "LCTN_SC_NM" VARCHAR2(200 BYTE), 
    "FOND_SC_NM" VARCHAR2(200 BYTE), 
    "ATPT_OFCDC_SC_NM" VARCHAR2(100 BYTE)
) ;

--------------------------------------------------------
--  DDL for Table POST
--------------------------------------------------------

CREATE TABLE "POST" 
(	"POST_ID" NUMBER, 
  "TITLE" VARCHAR2(200 BYTE), 
  "ANNOUNCEMENT_YN" VARCHAR2(1 BYTE) DEFAULT '0', 
  "COMMENTS_YN" VARCHAR2(1 BYTE) DEFAULT '1', 
  "VIEW_CNT" NUMBER DEFAULT 0, 
  "WRITE_TIME" DATE DEFAULT sysdate, 
  "CATEGORY_ID" NUMBER, 
  "CONTENT" VARCHAR2(4000 BYTE), 
  "MEMBER_ID" VARCHAR2(50 BYTE), 
  "GOOD" NUMBER DEFAULT 0
) ;

--------------------------------------------------------
--  DDL for Table OFFICE_OF_EDUCATION
--------------------------------------------------------

CREATE TABLE "OFFICE_OF_EDUCATION" 
(	"ATPT_OFCDC_SC_CODE" VARCHAR2(3 BYTE), 
  "ATPT_OFCDC_SC_NM" VARCHAR2(50 BYTE)
) ;

--------------------------------------------------------
--  DDL for Table MEMBER_DATA
--------------------------------------------------------

CREATE TABLE "MEMBER_DATA" 
(	"ID" VARCHAR2(50 BYTE), 
  "PWD" VARCHAR2(70 BYTE), 
  "NAME" VARCHAR2(50 BYTE), 
  "EMAIL" VARCHAR2(150 BYTE), 
  "EDUCATION" VARCHAR2(200 BYTE), 
  "SCHOOL" VARCHAR2(200 BYTE), 
  "EDUCATION_CODE" VARCHAR2(50 BYTE), 
  "SCHOOL_CODE" VARCHAR2(50 BYTE), 
  "USERGRADE" VARCHAR2(50 BYTE), 
  "USERCLASS" VARCHAR2(50 BYTE), 
  "ROLE" VARCHAR2(100 BYTE) DEFAULT 'ROLE_USER'
) ;

--------------------------------------------------------
--  DDL for Table LIKETABLE
--------------------------------------------------------

CREATE TABLE "LIKETABLE" 
(	"MEMBER_ID" VARCHAR2(50 BYTE), 
  "POST_ID" NUMBER, 
  "GOOD" NUMBER DEFAULT 0
) ;

--------------------------------------------------------
--  DDL for Table COMMENTS
--------------------------------------------------------

CREATE TABLE "COMMENTS" 
(	"COMMENT_ID" NUMBER, 
  "POST_ID" NUMBER, 
  "COMMENT_CONTENTS" VARCHAR2(200 BYTE), 
  "MEMBER_ID" VARCHAR2(50 BYTE), 
  "PARENT_COMMENT_ID" NUMBER, 
  "DEL_CHECK" NUMBER DEFAULT 0, 
  "REPLY_TIME" DATE DEFAULT SYSDATE
) ;

--------------------------------------------------------
--  DDL for Table CATEGORY
--------------------------------------------------------

CREATE TABLE "CATEGORY" 
(	"CATEGORY_ID" NUMBER, 
  "CATEGORY_NAME" VARCHAR2(80 BYTE), 
  "BOARD_ID" NUMBER
) ;

--------------------------------------------------------
--  DDL for Table BOARD
--------------------------------------------------------

CREATE TABLE "BOARD" 
(	"BOARD_ID" NUMBER, 
  "BOARD_NAME" VARCHAR2(100 BYTE)
) ;

--------------------------------------------------------
--  Ref Constraints for Table POST
--------------------------------------------------------

ALTER TABLE "POST" ADD CONSTRAINT "FK_POST_CATEGORY_ID" FOREIGN KEY ("CATEGORY_ID")
  REFERENCES "CATEGORY" ("CATEGORY_ID") ON DELETE CASCADE ENABLE;
ALTER TABLE "POST" ADD CONSTRAINT "FK_POST_MEMBER_ID" FOREIGN KEY ("MEMBER_ID")
  REFERENCES "MEMBER_DATA" ("ID") ON DELETE CASCADE ENABLE;
  
--------------------------------------------------------
--  Ref Constraints for Table LIKETABLE
--------------------------------------------------------

ALTER TABLE "LIKETABLE" ADD CONSTRAINT "FK_LIKE_MEMBER_ID" FOREIGN KEY ("MEMBER_ID")
  REFERENCES "MEMBER_DATA" ("ID") ON DELETE CASCADE ENABLE;
ALTER TABLE "LIKETABLE" ADD CONSTRAINT "FK_LIKE_POST_ID" FOREIGN KEY ("POST_ID")
  REFERENCES "POST" ("POST_ID") ON DELETE CASCADE ENABLE;
  
--------------------------------------------------------
--  Ref Constraints for Table COMMENTS
--------------------------------------------------------

ALTER TABLE "COMMENTS" ADD CONSTRAINT "FK_COMMENTS_PARENT_MEMBER_ID" FOREIGN KEY ("PARENT_COMMENT_ID")
  REFERENCES "COMMENTS" ("COMMENT_ID") ON DELETE CASCADE ENABLE;
ALTER TABLE "COMMENTS" ADD CONSTRAINT "FK_COMMENTS_POST_ID" FOREIGN KEY ("POST_ID")
  REFERENCES "POST" ("POST_ID") ON DELETE CASCADE ENABLE;
  
--------------------------------------------------------
--  Ref Constraints for Table CATEGORY
--------------------------------------------------------

ALTER TABLE "CATEGORY" ADD CONSTRAINT "FK_CATEGORY_BOARD_ID" FOREIGN KEY ("BOARD_ID")
  REFERENCES "BOARD" ("BOARD_ID") ENABLE;

--------------------------------------------------------
--  Constraints for Table BOARD
--------------------------------------------------------

ALTER TABLE "BOARD" ADD PRIMARY KEY ("BOARD_ID") ENABLE;
ALTER TABLE "BOARD" MODIFY ("BOARD_NAME" NOT NULL ENABLE);

--------------------------------------------------------
--  Constraints for Table CATEGORY
--------------------------------------------------------

ALTER TABLE "CATEGORY" ADD PRIMARY KEY ("CATEGORY_ID") ENABLE;
ALTER TABLE "CATEGORY" MODIFY ("BOARD_ID" NOT NULL ENABLE);
ALTER TABLE "CATEGORY" MODIFY ("CATEGORY_NAME" NOT NULL ENABLE);

--------------------------------------------------------
--  Constraints for Table COMMENTS
--------------------------------------------------------

ALTER TABLE "COMMENTS" MODIFY ("COMMENT_CONTENTS" NOT NULL ENABLE);
ALTER TABLE "COMMENTS" ADD PRIMARY KEY ("COMMENT_ID") ENABLE;
ALTER TABLE "COMMENTS" MODIFY ("POST_ID" NOT NULL ENABLE);
ALTER TABLE "COMMENTS" ADD CONSTRAINT "BOOLEAN_DEL_CK" CHECK (del_check in(0, 1)) ENABLE;

--------------------------------------------------------
--  Constraints for Table LIKETABLE
--------------------------------------------------------

ALTER TABLE "LIKETABLE" ADD UNIQUE ("MEMBER_ID", "POST_ID") ENABLE;
ALTER TABLE "LIKETABLE" ADD CHECK (good in(0,1)) ENABLE;
ALTER TABLE "LIKETABLE" MODIFY ("GOOD" NOT NULL ENABLE);
ALTER TABLE "LIKETABLE" MODIFY ("POST_ID" NOT NULL ENABLE);
ALTER TABLE "LIKETABLE" MODIFY ("MEMBER_ID" NOT NULL ENABLE);

--------------------------------------------------------
--  Constraints for Table MEMBER_DATA
--------------------------------------------------------

ALTER TABLE "MEMBER_DATA" ADD UNIQUE ("EMAIL") ENABLE;
ALTER TABLE "MEMBER_DATA" ADD PRIMARY KEY ("ID") ENABLE;
ALTER TABLE "MEMBER_DATA" MODIFY ("USERCLASS" NOT NULL ENABLE);
ALTER TABLE "MEMBER_DATA" MODIFY ("USERGRADE" NOT NULL ENABLE);
ALTER TABLE "MEMBER_DATA" MODIFY ("SCHOOL_CODE" NOT NULL ENABLE);
ALTER TABLE "MEMBER_DATA" MODIFY ("EDUCATION_CODE" NOT NULL ENABLE);
ALTER TABLE "MEMBER_DATA" MODIFY ("SCHOOL" NOT NULL ENABLE);
ALTER TABLE "MEMBER_DATA" MODIFY ("EDUCATION" NOT NULL ENABLE);
ALTER TABLE "MEMBER_DATA" MODIFY ("NAME" NOT NULL ENABLE);
ALTER TABLE "MEMBER_DATA" MODIFY ("PWD" NOT NULL ENABLE);

--------------------------------------------------------
--  Constraints for Table OFFICE_OF_EDUCATION
--------------------------------------------------------

ALTER TABLE "OFFICE_OF_EDUCATION" ADD PRIMARY KEY ("ATPT_OFCDC_SC_CODE") ENABLE;
ALTER TABLE "OFFICE_OF_EDUCATION" MODIFY ("ATPT_OFCDC_SC_NM" NOT NULL ENABLE);

--------------------------------------------------------
--  Constraints for Table POST
--------------------------------------------------------

ALTER TABLE "POST" ADD PRIMARY KEY ("POST_ID") ENABLE;
ALTER TABLE "POST" ADD CONSTRAINT "CK_COMMENTS_YN" CHECK (comments_yn IN ('0', '1')) ENABLE;
ALTER TABLE "POST" ADD CONSTRAINT "CK_ANNOUNCEMENT_YN" CHECK (announcement_yn IN ('0', '1')) ENABLE;
ALTER TABLE "POST" MODIFY ("CONTENT" NOT NULL ENABLE);
ALTER TABLE "POST" MODIFY ("CATEGORY_ID" NOT NULL ENABLE);
ALTER TABLE "POST" MODIFY ("WRITE_TIME" NOT NULL ENABLE);
ALTER TABLE "POST" MODIFY ("GOOD" NOT NULL ENABLE);
ALTER TABLE "POST" MODIFY ("VIEW_CNT" NOT NULL ENABLE);
ALTER TABLE "POST" MODIFY ("COMMENTS_YN" NOT NULL ENABLE);
ALTER TABLE "POST" MODIFY ("ANNOUNCEMENT_YN" NOT NULL ENABLE);
ALTER TABLE "POST" MODIFY ("TITLE" NOT NULL ENABLE);



```