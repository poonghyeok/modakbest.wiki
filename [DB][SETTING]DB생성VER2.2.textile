




 

-- BOARD_QNA Table Create SQL
CREATE TABLE BOARD_QNA
(
board_id              INT               NOT NULL,
board_uid             INT               NOT NULL,
board_cateid          INT               NOT NULL,
board_title           VARCHAR2(255)     NULL,
board_content         VARCHAR2(4000)    NULL,
board_vote_cnt        INT               DEFAULT 0 NULL,
board_view_cnt        INT               DEFAULT 0 NULL,
board_cmt_cnt         INT               DEFAULT 0 NULL,
board_selected_ans    INT               DEFAULT 0 NOT NULL,
board_date_created     DATE              NULL,
PRIMARY KEY (board_id)
)
/

CREATE SEQUENCE BOARD_QNA_SEQ
START WITH 1
INCREMENT BY 1;
/

=========== 풍혁2220711 : 일단 트리거는 생성하지 않겠습니다. ===============
CREATE OR REPLACE TRIGGER BOARD_QNA_AI_TRG
BEFORE INSERT ON BOARD_QNA
REFERENCING NEW AS NEW FOR EACH ROW
BEGIN
SELECT BOARD_QNA_SEQ.NEXTVAL
INTO :NEW.board_id
FROM DUAL;
END;
/
=========== 풍혁2220711 : 일단 트리거는 생성하지 않겠습니다. ===============
--DROP TRIGGER BOARD_QNA_AI_TRG;
/

--DROP SEQUENCE BOARD_QNA_SEQ;
/

COMMENT ON TABLE BOARD_QNA IS '질문 게시판'
/

COMMENT ON COLUMN BOARD_QNA.board_id IS '게시글 고유키'
/

COMMENT ON COLUMN BOARD_QNA.board_uid IS '작성자 외래키'
/

COMMENT ON COLUMN BOARD_QNA.board_cateid IS '카테고리 외래키'
/

COMMENT ON COLUMN BOARD_QNA.board_title IS '제목'
/

COMMENT ON COLUMN BOARD_QNA.board_content IS '내용'
/

COMMENT ON COLUMN BOARD_QNA.board_vote_cnt IS '추천수'
/

COMMENT ON COLUMN BOARD_QNA.board_view_cnt IS '조회수'
/

COMMENT ON COLUMN BOARD_QNA.board_cmt_cnt IS '댓글수'
/

COMMENT ON COLUMN BOARD_QNA.board_selected_ans IS '0 = 채택 X'
/

COMMENT ON COLUMN BOARD_QNA.bqna_date_created IS '작성일'
/

-- BOARD_INFORM Table Create SQL
CREATE TABLE BOARD_INFORM
(
board_id              INT               NOT NULL,
board_uid             INT               NOT NULL,
board_cateid          INT               NOT NULL,
board_title           VARCHAR2(255)     NULL,
board_content         VARCHAR2(4000)    NULL,
board_vote_cnt        INT               DEFAULT 0 NULL,
board_view_cnt        INT               DEFAULT 0 NULL,
board_cmt_cnt         INT               DEFAULT 0 NULL,
board_date_created    DATE              NULL,
PRIMARY KEY (board_id)
)
/

CREATE SEQUENCE BOARD_INFORM_SEQ
START WITH 1
INCREMENT BY 1;
/

CREATE OR REPLACE TRIGGER BOARD_INFORM_AI_TRG
BEFORE INSERT ON BOARD_INFORM
REFERENCING NEW AS NEW FOR EACH ROW
BEGIN
SELECT BOARD_INFORM_SEQ.NEXTVAL
INTO :NEW.board_id
FROM DUAL;
END;
/

--DROP TRIGGER BOARD_INFORM_AI_TRG;
/

--DROP SEQUENCE BOARD_INFORM_SEQ;
/

COMMENT ON TABLE BOARD_INFORM IS '정보 게시판'
/

COMMENT ON COLUMN BOARD_INFORM.board_id IS '게시글 고유키'
/

COMMENT ON COLUMN BOARD_INFORM.board_uid IS '작성자 외래키'
/

COMMENT ON COLUMN BOARD_INFORM.board_cateid IS '카테고리 외래키'
/

COMMENT ON COLUMN BOARD_INFORM.board_title IS '제목'
/

COMMENT ON COLUMN BOARD_INFORM.board_content IS '내용'
/

COMMENT ON COLUMN BOARD_INFORM.board_vote_cnt IS '추천수'
/

COMMENT ON COLUMN BOARD_INFORM.board_view_cnt IS '조회수'
/

COMMENT ON COLUMN BOARD_INFORM.board_cmt_cnt IS '댓글수'
/

COMMENT ON COLUMN BOARD_INFORM.board_date_created IS '작성일'
/

-- BOARD_REVIEW Table Create SQL
CREATE TABLE BOARD_REVIEW
(
board_id              INT               NOT NULL,
board_uid             INT               NOT NULL,
board_cateid          INT               NOT NULL,
board_title           VARCHAR2(255)     NULL,
board_content         VARCHAR2(4000)    NULL,
board_vote_cnt        INT               DEFAULT 0 NULL,
board_view_cnt        INT               DEFAULT 0 NULL,
board_cmt_cnt         INT               DEFAULT 0 NULL,
board_date_created    DATE              NULL,
PRIMARY KEY (board_id)
)
/

CREATE SEQUENCE BOARD_REVIEW_SEQ
START WITH 1
INCREMENT BY 1;
/

CREATE OR REPLACE TRIGGER BOARD_REVIEW_AI_TRG
BEFORE INSERT ON BOARD_REVIEW
REFERENCING NEW AS NEW FOR EACH ROW
BEGIN
SELECT BOARD_REVIEW_SEQ.NEXTVAL
INTO :NEW.board_id
FROM DUAL;
END;
/

--DROP TRIGGER BOARD_REVIEW_AI_TRG;
/

--DROP SEQUENCE BOARD_REVIEW_SEQ;
/

COMMENT ON TABLE BOARD_REVIEW IS '후기 게시판'
/

COMMENT ON COLUMN BOARD_REVIEW.board_id IS '게시글 고유키'
/

COMMENT ON COLUMN BOARD_REVIEW.board_uid IS '작성자 외래키'
/

COMMENT ON COLUMN BOARD_REVIEW.board_cateid IS '카테고리 외래키'
/

COMMENT ON COLUMN BOARD_REVIEW.board_title IS '제목'
/

COMMENT ON COLUMN BOARD_REVIEW.board_content IS '내용'
/

COMMENT ON COLUMN BOARD_REVIEW.board_vote_cnt IS '추천수'
/

COMMENT ON COLUMN BOARD_REVIEW.board_view_cnt IS '조회수'
/

COMMENT ON COLUMN BOARD_REVIEW.board_cmt_cnt IS '댓글수'
/

COMMENT ON COLUMN BOARD_REVIEW.board_date_created IS '작성일'
/

-- BOARD_FREE Table Create SQL
CREATE TABLE BOARD_FREE
(
board_id              INT               NOT NULL,
board_uid             INT               NOT NULL,
board_cateid          INT               NOT NULL,
board_title           VARCHAR2(255)     NULL,
board_content         VARCHAR2(4000)    NULL,
board_vote_cnt        INT               DEFAULT 0 NULL,
board_view_cnt        INT               DEFAULT 0 NULL,
board_cmt_cnt         INT               DEFAULT 0 NULL,
board_date_created    DATE              NULL,
PRIMARY KEY (board_id)
)
/

CREATE SEQUENCE BOARD_FREE_SEQ
START WITH 1
INCREMENT BY 1;
/

CREATE OR REPLACE TRIGGER BOARD_FREE_AI_TRG
BEFORE INSERT ON BOARD_FREE
REFERENCING NEW AS NEW FOR EACH ROW
BEGIN
SELECT BOARD_FREE_SEQ.NEXTVAL
INTO :NEW.board_id
FROM DUAL;
END;
/

--DROP TRIGGER BOARD_FREE_AI_TRG;
/

--DROP SEQUENCE BOARD_FREE_SEQ;
/

COMMENT ON TABLE BOARD_FREE IS '자유 게시판 (공통)'
/

COMMENT ON COLUMN BOARD_FREE.board_id IS '게시글 고유키'
/

COMMENT ON COLUMN BOARD_FREE.board_uid IS '작성자 외래키'
/

COMMENT ON COLUMN BOARD_FREE.board_cateid IS '카테고리 외래키'
/

COMMENT ON COLUMN BOARD_FREE.board_title IS '제목'`
/

COMMENT ON COLUMN BOARD_FREE.board_content IS '내용'
/

COMMENT ON COLUMN BOARD_FREE.board_vote_cnt IS '추천수'
/

COMMENT ON COLUMN BOARD_FREE.board_view_cnt IS '조회수'
/

COMMENT ON COLUMN BOARD_FREE.board_cmt_cnt IS '댓글수'
/

COMMENT ON COLUMN BOARD_FREE.board_date_created IS '작성일'
/

-- user Table Create SQL
CREATE TABLE user2
(
user_id          INT              NOT NULL,
user_email       VARCHAR2(50)     NOT NULL,

user_name VARCHAR(50) NOTNULL,
user_pwd         VARCHAR2(50)     NULL,
user_nickname    VARCHAR2(30)     NULL,
user_tel         VARCHAR2(12)     NULL,
user_classid     INT              NULL,
user_img         VARCHAR2(100)    NULL,
user_logtime     DATE             NULL,
user_auth        VARCHAR2(2)      DEFAULT 'N' NULL,
user_grade       VARCHAR2(2)      DEFAULT 'U' NULL,
user_ip          VARCHAR2(50)     NULL,
user_salt        VARCHAR2(255)    NULL,
user_social      VARCHAR2(2)      DEFAULT 'X' NULL,
PRIMARY KEY (user_id)
)
/

CREATE SEQUENCE user2_SEQ
START WITH 1
INCREMENT BY 1;
/

CREATE OR REPLACE TRIGGER user_AI_TRG
BEFORE INSERT ON user
REFERENCING NEW AS NEW FOR EACH ROW
BEGIN
SELECT user_SEQ.NEXTVAL
INTO :NEW.user_id
FROM DUAL;
END;
/

--DROP TRIGGER user_AI_TRG;
/

--DROP SEQUENCE user_SEQ;
/

COMMENT ON TABLE user IS '사용자 테이블'
/

COMMENT ON COLUMN user.user_id IS '유저 고유키'
/

COMMENT ON COLUMN user.user_email IS '이메일'
/

COMMENT ON COLUMN user.user_pwd IS '비밀번호'
/

COMMENT ON COLUMN user.user_nickname IS '닉네임'
/

COMMENT ON COLUMN user.user_tel IS '전화번호'
/

COMMENT ON COLUMN user.user_classid IS '반 외래키'
/

COMMENT ON COLUMN user.user_img IS '프로필 사진 파일명'
/

COMMENT ON COLUMN user.user_logtime IS '가입일자'
/

COMMENT ON COLUMN user.user_auth IS 'Y/N'
/

COMMENT ON COLUMN user.user_grade IS 'A dmin / U ser'
/

COMMENT ON COLUMN user.user_ip IS '아이피'
/

COMMENT ON COLUMN user.user_salt IS '비밀번호 암호화 키'
/

COMMENT ON COLUMN user.user_social IS 'K akao / N aver / X'
/

 

-- VOTE Table Create SQL
CREATE TABLE VOTE
(
vote_id        INT    NOT NULL,
vote_uid       INT    NOT NULL,
vote_cateid    INT    NOT NULL,
vote_bid       INT    NOT NULL,
PRIMARY KEY (vote_id)
)
/

CREATE SEQUENCE VOTE_SEQ
START WITH 1
INCREMENT BY 1;
/

CREATE OR REPLACE TRIGGER VOTE_AI_TRG
BEFORE INSERT ON VOTE
REFERENCING NEW AS NEW FOR EACH ROW
BEGIN
SELECT VOTE_SEQ.NEXTVAL
INTO :NEW.vote_id
FROM DUAL;
END;
/

--DROP TRIGGER VOTE_AI_TRG;
/

--DROP SEQUENCE VOTE_SEQ;
/

COMMENT ON TABLE VOTE IS '추천 통합 테이블'
/

COMMENT ON COLUMN VOTE.vote_id IS '게시글 고유키'
/

COMMENT ON COLUMN VOTE.vote_uid IS '작성자 외래키'
/

COMMENT ON COLUMN VOTE.vote_cateid IS '카테고리 외래키'
/

COMMENT ON COLUMN VOTE.vote_bid IS '게시글 외래키'
/

-- CATEGORY Table Create SQL
CREATE TABLE CATEGORY
(
cate_id         INT             NOT NULL,
cate_academy    VARCHAR2(50)    NULL,
cate_class      INT             NOT NULL,
PRIMARY KEY (cate_id)
)
/

CREATE SEQUENCE CATEGORY_SEQ
START WITH 1
INCREMENT BY 1;
/

CREATE OR REPLACE TRIGGER CATEGORY_AI_TRG
BEFORE INSERT ON CATEGORY
REFERENCING NEW AS NEW FOR EACH ROW
BEGIN
SELECT CATEGORY_SEQ.NEXTVAL
INTO :NEW.cate_id
FROM DUAL;
END;
/

--DROP TRIGGER CATEGORY_AI_TRG;
/

--DROP SEQUENCE CATEGORY_SEQ;
/

COMMENT ON TABLE CATEGORY IS '카테고리 테이블'
/

COMMENT ON COLUMN CATEGORY.cate_id IS '카테고리 고유키'
/

COMMENT ON COLUMN CATEGORY.cate_academy IS '카테고리명'
/

COMMENT ON COLUMN CATEGORY.cate_class IS '반 외래키'
/

-- CLASS Table Create SQL
CREATE TABLE CLASS
(
class_id         INT             NOT NULL,
class_academy    VARCHAR2(50)    NULL,
class_class      VARCHAR2(50)    NULL,
PRIMARY KEY (class_id)
)
/

CREATE SEQUENCE CLASS_SEQ
START WITH 1
INCREMENT BY 1;
/

CREATE OR REPLACE TRIGGER CLASS_AI_TRG
BEFORE INSERT ON CLASS
REFERENCING NEW AS NEW FOR EACH ROW
BEGIN
SELECT CLASS_SEQ.NEXTVAL
INTO :NEW.class_id
FROM DUAL;
END;
/

--DROP TRIGGER CLASS_AI_TRG;
/

--DROP SEQUENCE CLASS_SEQ;
/

COMMENT ON TABLE CLASS IS '학원, 반 테이블 (반별로 아이디가 하나씩 증가됨)'
/

COMMENT ON COLUMN CLASS.class_id IS '게시글 고유키'
/

COMMENT ON COLUMN CLASS.class_academy IS '학원 이름'
/

COMMENT ON COLUMN CLASS.class_class IS '반 이름'
/

-- COMMENT Table Create SQL
CREATE TABLE COMMENT2
(
cmt_id              INT               NOT NULL,
cmt_uid             INT               NOT NULL,
cmt_cateid          INT               NOT NULL,
cmt_bid             INT               NOT NULL,
cmt_content         VARCHAR2(4000)    DEFAULT '0' NULL,
cmt_date_created    DATE NULL,
PRIMARY KEY (cmt_id)
)
/

CREATE SEQUENCE COMMENT2_SEQ
START WITH 1
INCREMENT BY 1;
/

CREATE OR REPLACE TRIGGER COMMENT_AI_TRG
BEFORE INSERT ON COMMENT
REFERENCING NEW AS NEW FOR EACH ROW
BEGIN
SELECT COMMENT_SEQ.NEXTVAL
INTO :NEW.cmt_id
FROM DUAL;
END;
/

--DROP TRIGGER COMMENT_AI_TRG;
/

--DROP SEQUENCE COMMENT_SEQ;
/

COMMENT ON TABLE COMMENT IS '댓글 통합 테이블'
/

COMMENT ON COLUMN COMMENT.cmt_id IS '게시글 고유키'
/

COMMENT ON COLUMN COMMENT.cmt_uid IS '작성자 외래키'
/

COMMENT ON COLUMN COMMENT.cmt_cateid IS '카테고리 외래키'
/

COMMENT ON COLUMN COMMENT.cmt_bid IS '게시글 외래키'
/

COMMENT ON COLUMN COMMENT.cmt_content IS '내용'
/

COMMENT ON COLUMN COMMENT.cmt_date_created IS '추천수'
/

-- BOARD_CLASS Table Create SQL
CREATE TABLE BOARD_CLASS
(
board_id              INT               NOT NULL,
board_uid             INT               NOT NULL,
board_classid         INT               NOT NULL,
board_title           VARCHAR2(255)     NULL,
board_content         VARCHAR2(4000)    NULL,
board_vote_cnt        INT               DEFAULT 0 NULL,
board_view_cnt        INT               DEFAULT 0 NULL,
board_cmt_cnt         INT               DEFAULT 0 NULL,
board_date_created    DATE              NULL,
PRIMARY KEY (board_id)
)
/

CREATE SEQUENCE BOARD_CLASS_SEQ
START WITH 1
INCREMENT BY 1;
/

CREATE OR REPLACE TRIGGER BOARD_CLASS_AI_TRG
BEFORE INSERT ON BOARD_CLASS
REFERENCING NEW AS NEW FOR EACH ROW
BEGIN
SELECT BOARD_CLASS_SEQ.NEXTVAL
INTO :NEW.board_id
FROM DUAL;
END;
/

--DROP TRIGGER BOARD_CLASS_AI_TRG;
/

--DROP SEQUENCE BOARD_CLASS_SEQ;
/

COMMENT ON TABLE BOARD_CLASS IS '자유 게시판 (공통)'
/

COMMENT ON COLUMN BOARD_CLASS.board_id IS '게시글 고유키'
/

COMMENT ON COLUMN BOARD_CLASS.board_uid IS '작성자 외래키'
/

COMMENT ON COLUMN BOARD_CLASS.board_classid IS '반 외래키'
/

COMMENT ON COLUMN BOARD_CLASS.board_title IS '제목'
/

COMMENT ON COLUMN BOARD_CLASS.board_content IS '내용'
/

COMMENT ON COLUMN BOARD_CLASS.board_vote_cnt IS '추천수'
/

COMMENT ON COLUMN BOARD_CLASS.board_view_cnt IS '조회수'
/

COMMENT ON COLUMN BOARD_CLASS.board_cmt_cnt IS '댓글수'
/

COMMENT ON COLUMN BOARD_CLASS.board_date_created IS '작성일'
/

 
