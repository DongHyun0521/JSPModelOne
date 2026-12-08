# JSP Model 1 게시판

JSP만으로 만든 회원·게시판 웹입니다. 별도 컨트롤러 없이 `bbsWriteAf.jsp`처럼 각 JSP가 요청 처리, DB 호출, 화면 출력을 모두 맡는 **Model 1** 방식입니다.

## 주요 기능
- **회원**: 회원가입(아이디 중복 확인), 로그인 (세션에 로그인 정보 저장)
- **게시판**: 글 목록(제목·내용·작성자 검색, 10개 단위 페이징), 글 쓰기, 상세 보기(조회수 증가), 수정, 삭제(`del` 플래그)
- **답글**: `ref` / `step` / `depth`로 원글 아래에 들여쓰기된 답글 표시

## 기술 스택
Java, JSP, JDBC, PostgreSQL, Eclipse + Tomcat

## 구조
```
src/main/java/com/mbc/pro/
├── dao/   BbsDao, MemberDao   # JDBC로 SQL 실행 (싱글턴)
├── dto/   BbsDto, MemberDto
├── db/    DBConnection, DBClose
├── bbs.sql, member.sql        # 테이블 생성 SQL
src/main/webapp/
├── index.jsp, regiAf.jsp, idcheck.jsp, loginAf.jsp, main.jsp
└── bbsList / bbsWrite(Af) / bbsDetail / bbsUpdate(Af) / bbsDelete(Af) / answer(Af).jsp
```
`~Af.jsp`는 폼을 받아 처리한 뒤 다음 페이지로 보내는 처리 전용 JSP입니다.

## 실행 방법
1. PostgreSQL에 `mydb`를 만들고 `bbs.sql`, `member.sql`로 테이블을 생성합니다.
2. `db/DBConnection.java`의 접속 정보를 자기 환경에 맞게 바꿉니다.
3. Eclipse에서 Tomcat으로 실행하고 `index.jsp`로 접속합니다.

## 같은 게시판을 구조를 바꿔 가며 만든 실습 시리즈
| 단계 | 저장소 | 구조 |
|---|---|---|
| 1 | [JSPModelOne](https://github.com/DongHyun0521/JSPModelOne) | JSP가 요청 처리와 화면을 모두 담당 (Model 1) |
| 2 | [JSPModelTwo](https://github.com/DongHyun0521/JSPModelTwo) | 서블릿 컨트롤러 + JSP 화면 분리 (Model 2, MVC) |
| 3 | [SpringSample4](https://github.com/DongHyun0521/SpringSample4) | Spring MVC + MyBatis, Controller / Service / DAO 계층 분리 |
| 4 | [ProjectSample](https://github.com/DongHyun0521/ProjectSample) | 3단계에 공통 레이아웃과 회원 흐름을 더해 하나의 사이트로 정리 |

## 과정
MBC 아카데미 컴퓨터 교육센터 종로본점
[에스트래픽] 스마트 모빌리티 DX Academy (한국지능형교통체계협회)
2025.11.04 ~ 2026.05.07 (125일, 1000시간)
