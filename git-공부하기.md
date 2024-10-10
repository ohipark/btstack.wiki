> 참고자료
+ [github-wiki-sidebar 만들기](https://github.com/adriantanasa/github-wiki-sidebar/wiki)
+ [Git Tutorial](https://www.w3schools.com/git/default.asp?remote=github)
+ [git init 과 git init --bare 차이](https://jjam89.tistory.com/163)
***

1. 우분투 서버에 git bare 서버 구축
   - test<br>

2. PC_1에서 vs code로 repo1 생성 후에 bare 서버에 push
   - test<br>

3. bare 서버에서 br1 분기
   - test<br>

4. PC_2 에서 bare 서버 br1을 clone하여 repo1 생성 
   - test<br>

5. PC_2 에서 repo1을 파일 변경 및 생성 하고 bare 서버에 push
   - test<br>

6. bare 서버에서 br1 을 main으로 merge
   - test<br>

7. PC_1 에서 git bare main을 pull or fetch하여 확인
   - test<br>

8. PC_2 에서 main을 br2로 분기시키고 git hub에 연동 push
   - test<br>

9. git hub에서 파일 변경 및 생성 하고 br2에 push 
   - test<br>

10. PC_2 에서 br2을 main에 merge 
   - test<br>

11. PC_2 에서 main을 bare 서버에 push 
   - test<br>

12. 6번, 7번 반복 수행 
   - test<br>

13. PC_1 에서 파일 변경 및 생성 하고 bare main으로 push
   - test<br>

14. bare 서버에서 main을  br1으로 merge
   - test<br>

15. PC_2 에서 bare 서버 br1을 pull or fetch하여 확인
   - test<br>

16. PC_2 에서 main을 br2으로  merge
   - test<br>

17. PC_2 에서 main을 br2을 git hub로 push하고 확인
   - test<br>



