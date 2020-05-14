2020OSS_Team Project

Team Members
-윤혁
-박수아

Program to make
-성적관리프로그램

Used functions
1. void readScore(Score s); //하나의 데이터를 읽는 함수
2. int addScore(Score *s); //새로운 식당을 추가하는 함수
3. int updateScore(Score *s); //기존 등록된 식당을 수정하는 함수
4. int deleteScore(Score *s); //등록된 식당을 제거하는 함수
5. void rankScore(Score *s, int count); //등수매기기
6. void rankScore(Score* s, int count); // 학생들의 등수 매기기
7. void listByScore(Score* s, int count); // 등수에 따라 나열
8. int deleteAllScore(Score* s, int count); //모든 데이터를 한번에 삭제
9. int scoreMenu(); //프로그램메뉴를 보여줌
10. void saveData(Score* s, int count); //추가된 데이터 저장
11. int loadData(Score * s); //저장된 데이터 불러오기
12. void searchAvg(Score * s, int count); //평균으로 검색
13. void searchName(Score * s, int count); //이름으로 검색
14. void searchRank(Score * s, int count); //등수로 검색
15. void listScore(Score * s, int count); //점수를 나열
16. int selectDataNo(Score* s, int count); //데이터 선택