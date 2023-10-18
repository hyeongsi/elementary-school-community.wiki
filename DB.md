
![캡처](https://github.com/hyeongsi/elementary-school-community/assets/71202869/dcf0c313-d0e9-4926-90bb-996fae15cb41)



```sql

DROP SEQUENCE seq_post;
DROP SEQUENCE seq_member;
DROP SEQUENCE seq_comments;
DROP SEQUENCE seq_office_of_education;
DROP SEQUENCE seq_board;
DROP SEQUENCE seq_post_content;

CREATE SEQUENCE seq_post;
CREATE SEQUENCE seq_member;
CREATE SEQUENCE seq_comments;
CREATE SEQUENCE seq_office_of_education;
CREATE SEQUENCE seq_board;
CREATE SEQUENCE seq_post_content;

DROP TABLE post_content;
DROP TABLE comments;
DROP TABLE post;﻿
DROP TABLE member;
DROP TABLE office_of_education;
DROP TABLE board;

CREATE TABLE post (
	post_id	number	PRIMARY KEY,
	title	varchar2(200)	NOT NULL,
	announcement_yn	varchar2(1)	DEFAULT '0'NOT NULL,
	comments_yn	varchar2(1)	DEFAULT '1' NOT NULL,
	view_cnt	number	DEFAULT 0 NOT NULL	,
	good	number	DEFAULT 0 NOT NULL	,
	write_time	date DEFAULT sysdate NOT NULL,
	board_id	number	NOT NULL,
  CONSTRAINT ck_announcement_yn CHECK(announcement_yn IN ('0', '1')),
  CONSTRAINT ck_comments_yn CHECK(comments_yn IN ('0', '1'))
);

CREATE TABLE member (
	member_id	number	PRIMARY KEY,
	userid	varchar2(20)	NOT NULL CONSTRAINT uq_member_userid UNIQUE,
	passwd	varchar2(20)	NOT NULL,
	name	varchar2(30)	NOT NULL,
	email	VARCHAR(255)	NOT NULL CONSTRAINT uq_member_email UNIQUE,
	SD_SCHUL_CODE	varchar2(20)	NOT NULL,
	SCHUL_NM	varchar2(100)	NOT NULL,
  grade number NOT NULL,
  class number,
	ATPT_OFCDC_SC_CODE	varchar2(3)	NOT NULL
);

CREATE TABLE comments (
	comment_id	number	PRIMARY KEY,
	parent_comment_id	number	NULL,
	member_id	number	NOT NULL,
	post_id	number	NOT NULL
);

CREATE TABLE office_of_education (
	ATPT_OFCDC_SC_CODE	varchar2(3)	PRIMARY KEY,
	ATPT_OFCDC_SC_NM	varchar2(50)	NOT NULL
);

CREATE TABLE board (
	board_id	number	PRIMARY KEY,
	board_name	varchar2(100)	NOT NULL,
	board_category	varchar2(3)	NOT NULL,
	parent_board_id	number	NULL
);

CREATE TABLE post_content (
	post_id	number NOT NULL,
	content	varchar2(4000)	NOT NULL
);

ALTER TABLE post_content
DROP CONSTRAINT fk_post_content_post_id;
ALTER TABLE post
DROP CONSTRAINT fk_post_board_id;
ALTER TABLE board
DROP CONSTRAINT fk_board_parent_board_id;
ALTER TABLE member
DROP CONSTRAINT fk_member_ATPT_OFCDC_SC_CODE;
ALTER TABLE comments
DROP CONSTRAINT fk_comments_member_id;
ALTER TABLE comments
DROP CONSTRAINT fk_comments_post_id;

ALTER TABLE post_content
ADD CONSTRAINT fk_post_content_post_id FOREIGN KEY(post_id) REFERENCES post (post_id) ON DELETE CASCADE;
ALTER TABLE post 
ADD CONSTRAINT fk_post_board_id foreign KEY(board_id) references board (board_id) ON DELETE CASCADE;
ALTER TABLE board 
ADD CONSTRAINT fk_board_parent_board_id foreign KEY(parent_board_id) references board (board_id) ON DELETE CASCADE;
ALTER TABLE member 
ADD CONSTRAINT fk_member_ATPT_OFCDC_SC_CODE foreign KEY(ATPT_OFCDC_SC_CODE) references office_of_education (ATPT_OFCDC_SC_CODE);
ALTER TABLE comments 
ADD CONSTRAINT fk_comments_member_id foreign KEY(member_id) references member (member_id) ON DELETE CASCADE;
ALTER TABLE comments 
ADD CONSTRAINT fk_comments_post_id foreign KEY(post_id) references post (post_id) ON DELETE CASCADE;


```