
![캡처](https://github.com/hyeongsi/elementary-school-community/assets/71202869/ce23261f-8cda-4ddc-89e0-7b052552e977)



```sql


DROP SEQUENCE seq_post;
DROP SEQUENCE seq_member;
DROP SEQUENCE seq_comments;
DROP SEQUENCE seq_office_of_education;
DROP SEQUENCE seq_board;
DROP SEQUENCE seq_category;

CREATE SEQUENCE seq_post;
CREATE SEQUENCE seq_member;
CREATE SEQUENCE seq_comments;
CREATE SEQUENCE seq_office_of_education;
CREATE SEQUENCE seq_board;
CREATE SEQUENCE seq_category;

DROP TABLE comments;
DROP TABLE post;
DROP TABLE category;﻿
DROP TABLE board;
DROP TABLE member;
DROP TABLE office_of_education;

CREATE TABLE office_of_education (
	ATPT_OFCDC_SC_CODE	varchar2(3)	PRIMARY KEY,
	ATPT_OFCDC_SC_NM	varchar2(50)	NOT NULL
);

CREATE TABLE member (
	member_id	number	PRIMARY KEY,
	userid	varchar2(20)	NOT NULL CONSTRAINT uq_member_userid UNIQUE,
	passwd	varchar2(20)	NOT NULL,
	name	varchar2(30)	NOT NULL,
	email	VARCHAR(100)	NOT NULL CONSTRAINT uq_member_email UNIQUE,
	SD_SCHUL_CODE	varchar2(20)	NOT NULL,
	SCHUL_NM	varchar2(100)	NOT NULL,
  grade number,
  class number,
	ATPT_OFCDC_SC_CODE	varchar2(3)	NOT NULL,
  CONSTRAINT fk_member_ATPT_OFCDC_SC_CODE foreign KEY(ATPT_OFCDC_SC_CODE) references office_of_education (ATPT_OFCDC_SC_CODE);
);

CREATE TABLE board (
	board_id	number	PRIMARY KEY,
	board_name	varchar2(100)	NOT NULL
);

CREATE TABLE category (
	category_id	number	PRIMARY KEY,
	category_name	varchar2(80)	NOT NULL,
  board_id number NOT NULL,
  CONSTRAINT fk_category_board_id foreign key(board_id) references board(board_id)
);

CREATE TABLE post (
	post_id	number	PRIMARY KEY,
	title	varchar2(200)	NOT NULL,
	announcement_yn	varchar2(1)	DEFAULT '0'NOT NULL,
	comments_yn	varchar2(1)	DEFAULT '1' NOT NULL,
	view_cnt	number	DEFAULT 0 NOT NULL	,
	good	number	DEFAULT 0 NOT NULL	,
	write_time	date DEFAULT sysdate NOT NULL,
	category_id	number	NOT NULL,
  content varchar2(4000) NOT NULL,
  member_id number NOT NULL,
  CONSTRAINT ck_announcement_yn CHECK(announcement_yn IN ('0', '1')),
  CONSTRAINT ck_comments_yn CHECK(comments_yn IN ('0', '1')),
  CONSTRAINT fk_post_category_id foreign KEY(category_id) references category(category_id) ON DELETE CASCADE,
  CONSTRAINT fk_member_member_id foreign KEY(member_id) references member (member_id) ON DELETE CASCADE
);

CREATE TABLE comments (
	comment_id	number	PRIMARY KEY,
	parent_comment_id	number	NULL,
	member_id	number	NOT NULL,
	post_id	number	NOT NULL,
  CONSTRAINT fk_comments_parent_member_id foreign KEY(parent_comment_id) references comments (comment_id) ON DELETE CASCADE,
  CONSTRAINT fk_comments_member_id foreign KEY(member_id) references member (member_id) ON DELETE CASCADE,
  CONSTRAINT fk_comments_post_id foreign KEY(post_id) references post (post_id) ON DELETE CASCADE
);

DROP TABLE school;
CREATE TABLE school (
   SD_SCHUL_CODE   number   primary key,
   ATPT_OFCDC_SC_CODE   varchar2(3)   NOT NULL,
   SCHUL_NM   varchar2(100)   NOT NULL,
   ORG_RDNMA   varchar2(200)   NOT NULL,
   ORG_TELNO   varchar2(14)   NULL,
   HMPG_ADRES   varchar2(200)   NULL,
   FOAS_MEMRD   date   NOT NULL,
   version   number   NULL
);

DROP TABLE school_schedule;
CREATE TABLE school_schedule (
   SD_SCHUL_CODE   number   NOT NULL,
   AY   date   NULL,
   AA_YMD   date   NULL,
   EVENT_NM   varchar2(200)   NULL,
   SBTR_DD_SC_NM   varchar2(100)   NULL,
   version   number   NOT NULL
);

DROP TABLE school_meal;
CREATE TABLE school_meal (
   SD_SCHUL_CODE   number   NOT NULL,
   MLSV_YMD   date   NOT NULL,
   DDISH_NM   varchar2(2000)   NULL,
   ORPLC_INFO   varchar2(1000)   NULL,
   CAL_INFO   varchar2(50)   NULL,
   NTR_INFO   varchar2(1000)   NULL,
   version   number   NULL
);

DROP TABLE shcool_timetable;
CREATE TABLE shcool_timetable (
   SD_SCHUL_CODE   number   NOT NULL,
   AY   number   NULL,
   CLRM_NM   varchar2(10)   NULL,
   CLASS_NM   varchar2(10)   NULL,
   PERIO   number   NULL,
   Field4   varchar2(50)   NULL,
   ALL_TI_YMD   date   NOT NULL,
   version   number   NOT NULL
);

ALTER TABLE board
ADD CONSTRAINT uq_board_board_category UNIQUE (board_category);
   
DELETE FROM office_of_education;
INSERT INTO office_of_education(ATPT_OFCDC_SC_CODE, ATPT_OFCDC_SC_NM )
  SELECT 'B10', '서울특별시' FROM DUAL UNION ALL 
  SELECT 'C10', '부산광역시' FROM DUAL UNION ALL 
  SELECT 'D10', '대구광역시' FROM DUAL UNION ALL 
  SELECT 'E10', '인천광역시' FROM DUAL UNION ALL 
  SELECT 'F10', '광주광역시' FROM DUAL UNION ALL 
  SELECT 'G10', '대전광역시' FROM DUAL UNION ALL 
  SELECT 'H10', '울산광역시' FROM DUAL UNION ALL 
  SELECT 'I10', '세종특별자치도' FROM DUAL UNION ALL 
  SELECT 'J10', '경기도' FROM DUAL UNION ALL 
  SELECT 'K10', '강원특별자치도' FROM DUAL UNION ALL 
  SELECT 'M10', '충청북도' FROM DUAL UNION ALL
  SELECT 'N10', '충청남도' FROM DUAL UNION ALL
  SELECT 'P10', '전라북도' FROM DUAL UNION ALL
  SELECT 'Q10', '전라남도' FROM DUAL UNION ALL
  SELECT 'R10', '경상북도' FROM DUAL UNION ALL
  SELECT 'S10', '경상남도' FROM DUAL UNION ALL
  SELECT 'T10', '제주특별자치도' FROM DUAL;
SELECT * FROM office_of_education;

DELETE FROM board;
DELETE FROM category;
INSERT INTO board VALUES (seq_board.nextval, '서울특별시');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '부산광역시');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '대구광역시');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '인천광역시');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '광주광역시');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '대전광역시');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '울산광역시');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '세종특별자치도');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '경기도');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '강원특별자치도');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '충청북도');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '충청남도');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '전라북도');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '전라남도');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '경상북도');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '경상남도');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
INSERT INTO board VALUES (seq_board.nextval, '제주특별자치도');
INSERT INTO category VALUES (seq_category.nextval, '자유게시판', seq_board.currval);
SELECT * FROM board;
SELECT * FROM category;

desc post;

commit;
```