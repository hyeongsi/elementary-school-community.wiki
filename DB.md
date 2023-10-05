![image](https://github.com/hyeongsi/elementary-school-community/assets/71202869/6712f2df-52f7-481b-9294-72bfbbf37806)


```sql

DROP TABLE board;
DROP TABLE member;
DROP TABLE board_type;
DROP TABLE school;
DROP TABLE comments;

CREATE SEQUENCE seq_board;
CREATE SEQUENCE seq_school;
CREATE SEQUENCE seq_member;
CREATE SEQUENCE seq_comments;
CREATE SEQUENCE seq_board_type;

CREATE TABLE board (
	board_id number primary key,
	title	varchar2(200) NOT NULL,
	content	varchar2(4000)	NOT NULL,
	write_time	date	DEFAULT sysdate,
	view_cnt	number	DEFAULT 0,
	good	number DEFAULT 0,
	member_id	number	NOT NULL,
	board_type_id	number	NOT NULL
);

CREATE TABLE school (
	school_id	number	primary key,
	ATPT_OFCDC_SC_CODE	varchar2(3)	NOT NULL,
	SD_SCHUL_CODE number NOT NULL,
	ATPT_OFCDC_SC_NM	varchar2(100)	NOT NULL,
	SCHUL_NM	varchar2(100)	NOT NULL,
	HMPG_ADRES	varchar2(100)	NULL,
	FOAS_MEMRD	date	NOT NULL
);

CREATE TABLE member (
	member_id	number	primary key,
	userid varchar2(20) NOT NULL,
	passwd	varchar2(20)	NOT NULL,
	name	varchar2(30) NOT NULL,
	email	VARCHAR(255) NOT NULL,
	school_id	number	NOT NULL,
  CONSTRAINT userid_uq UNIQUE(userid),
  CONSTRAINT name_uq UNIQUE(name),
  CONSTRAINT email_uq UNIQUE(email)
);

CREATE TABLE comments (
	comment_id	number primary key,
	parent_comment_id	number	NULL,
	member_id	number	NOT NULL,
	board_id	number	NOT NULL
);

CREATE TABLE board_type (
	board_type_id	number primary key,
	type	varchar2(100)	NULL,
	ATPT_OFCDC_SC_CODE	varchar2(3)	NULL
);

ALTER TABLE member 
ADD CONSTRAINT fk_member foreign KEY(school_id) references school (school_id);

ALTER TABLE board 
ADD CONSTRAINT fk_board_member foreign KEY(member_id) references member (member_id) ON DELETE CASCADE;

ALTER TABLE board 
ADD CONSTRAINT fk_board_type foreign KEY(board_type_id) references board_type (board_type_id) ON DELETE CASCADE;

ALTER TABLE comments 
ADD CONSTRAINT fk_comments foreign KEY(parent_comment_id) references comments (comment_id) ON DELETE CASCADE;

ALTER TABLE comments 
ADD CONSTRAINT fk_comments foreign KEY(parent_comment_id) references comments (comment_id) ON DELETE CASCADE;

ALTER TABLE comments 
ADD CONSTRAINT fk_comments_member foreign KEY(member_id) references member (member_id) ON DELETE CASCADE;

ALTER TABLE comments 
ADD CONSTRAINT fk_comments_board foreign KEY(board_id) references board (board_id) ON DELETE CASCADE;
```