### <<22.07.06 풍혁작성>><br>

***

@@@@GIT 언제 어디서 어떻게 망할지 모르니 ""수정을 한 뒤"" 최신 프로젝트를 백업해놓는다.@@@@ <br>
@@@@Github 와 Local 모두 branch가 지금 어디인지 항상항상항상항상 두세번씩 확인한다. (branch 실수하는 사람 바로 역적) @@@@

***	
#### 1.본인 github repository main branch에서 fetch upstream 을 한다.
=>( git hub main branch 동일한 version 으로 만들기)
#### 2.git을 clone 하고 있는 ( .git 파일이 있는 곳) 에서 git bash 를 실행하고 local main branch 에서 git pull을 한다. 
=>github repository 에 존재하는 커밋 내역들을 내 로컬 깃으로 불러들이기
#### 3. origin/main(빨간글씨)가 main(초록글씨) 보다 위에 있다면 local main branch에서 git pull main 을 한다. 
=>github main version이랑 local main version이랑 동기화 시키기 위함
<br>
=>git log 또는 git log --all --oneline ( 모든 로그를 한줄로보기 ) 를 통해 orgin/main 과 main이 같이 있는 것을 확인한다. 
#### 4. branch 를 생성하고 checkout을 통해 branch를 이동한다. 
#### 5. STS에서 프로젝트를 수정한다. 
#### 6. 수정이 완료되면 git bash에서 git status를 해본다 + branch가 새로생성한 branch인지도 확인한다.
=> 빨간 글씨로 .java .xml 와 같은 파일만 변경되었다고 뜨는지 확인한다 (db.properties 도 변경되면 뜨긴합니다.)
#### 7. 이상이 없으면 커밋한다. 
=> git add 와 git commit 을 한 후에 git status 를 통해 방금 명령이 잘 이루어졌는지 확인하는 것을 습관화 하는 것이 좋다고 합니다. 
<br>  
=> fatal : 혹은 error : 와 같은 단어가 있으면 명령을 실행하지 못한겁니다. Git bash는 log가 굉장히 친절하니 천천히 읽어보시면서 뭐가 문제인지 이해하시는걸 추천합니다.
#### 8. commit 까지 했다면 git log 를 통해 생성한bracnh(초록글씨)가 가장 위로 올라갔는지 확인한다.
#### 9. git push -u origin 생성한branch 를 통해 각자의 github 로 push 를 해준다. 
#### 10. push 한 뒤에 github로 들어가서 생성한 branch가 제대로 들어왔는지 확인한다. 
#### 11. pull request를 보낸다. 
=> poonghyoek의 main으로 나의 새로생성한 branch를 보내고 있는 것인지 확인하는 것이 좋습니다. 대개 기본으로 되어있지만 혹시모르니..
#### 12. 팀장으로부터 모든 merge가 완료되었다는 공지를 받으면 깃허브와 로컬저장소에서 생성했던 브랜치를 삭제하고 위 순서를 반복한다.
=> 제가 팀원 모두의 가장 최신 파일을 merge 시켜놓은 상태이므로 main을 먼저 pull해도 상관없고 branch를 먼저 삭제해도 상관없습니다.
<br>
=> 한번 merge가 완료되면 그 이후로 수정을 많이 한 파일이 날라가는게 아닌 이상, 어떻게 꼬여도 다시 clone을 하면 되니깐 마음편하게 하셔도 됩니다.  

***

### <<공통>>
#### 에러 상황 : branch 이름이 main|MERGING이 뜬다. + git status 를 했을 때 대충 .gitignore를 merging 하라고 나온다 
=> .gitignore를 이미 가지고 있는 상태에서 새로 프로젝트를 clone 하시는 분이 ignore를 커밋하기 위해 내용을 추가한게 merge가 되서 충돌이 발생하는 경우라고 생각합니다. 
<br>
=> 이 상황일 경우 .gitignore를 열어서 #yujin 과 같은 주석처리 된 text를 남기는 방식으로 merge를 하시고 add, commit 을 하시면 됩니다.
<br> 
=> 뭔말인지 모르겠다면 디스코드 화면공유를 통해 해결하는 방식을 시도해봅시다

***

### <<연수님, 기진님  새로운 컴퓨터>>
#### 1. 컴퓨터(=로컬저장소) 워크스페이스로 사용할 폴더를 생성한다. 
=> UTF-8 encoding, Tomcat 추가
#### 2. 본인의 Github main branch를 clone 할 폴더를 생성한다. 
#### 3. clone 할 폴더를 들어가서 우클릭으로 Git bash here를 클릭해서 그 위치에서 git bash를 실행한다.
#### 4. 본인 github url 로 git clone 을 한다. 
#### 5.gitbash에서 cd명령어를 통해  modakbest folder로 이동했을 때 main branch가 나타나는지 확인
#### 6. STS 새로 생성한 워크스페이스로 실행한다.
#### 7. STS에서 File > Import > Git > Projects from Git (with smart import) > next > Existing local repository > add 
> git clone 한 modakbest 폴더 선택 > next > bitcampfire 만 (Maven이라고 붙어있는거) 체크하고 Finish
<br>
=> import 완료
#### 8. git clone한 modakbest 로 들어가서 .gitignore 들어가서 #yujin과 같이 아래에 #본인이름(본인이름아니여도 상관x) 추가하고 저장
git bash에서 아래 세가지 명령문 실행(git bash에서 붙여넣기는 shift +insert)
<br>
`git rm -r --cache .` 
<br>
`git add .`
<br>
`git commit -m "Apply .gitignore"`

#### 9. STS에서 프로젝트 우클릭 maven > update project 클릭
#### 10. git bash 에서 새로운 branch 생성 , checkout
#### 11. 프로젝트 수정,  이후 브랜치에 커밋부터 풀리퀘스트는 위 내용 참고 

***

### <<유진님, 정수님 학원 집 동일한 노트북 >>
위 과정 1 ~ 12 번 + <<공통>> 참고