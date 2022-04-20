# 환경 설치
0. https://docs.docker.com/desktop/mac/install/
<br>
위의 사이트에 가서 docker 을 설치하면 자동으로 docker와 docker-compose 가 설치된다.

# 로컬 서버 띄우기
1. 백엔드 깃헙페이지로 간다
2. 주소를 복사해서 다음의 명령어를 원하는 위치에서 실행시킨다.<br>
`git clone https://github.com/42-world/42world-Backend.git`
3. `cd 42world-Backend`
4. `npm install -g yarn`
5. `yarn install`
6. 42 world 노션 페이지 가장 아래쪽으로 내려간다
7. 백엔드 -> Env관련 클릭
<img width="963" alt="image" src="https://user-images.githubusercontent.com/19462774/164256420-c26993a6-1c06-47bf-a7c0-94c330d511d7.png">
<img width="821" alt="image" src="https://user-images.githubusercontent.com/19462774/164256512-1209efec-4b94-4e31-bf18-85c266eba6d2.png">

<br>
<br>
.env.dev 부분 전체를 복사한다. (보안상 노출될 위험이 있으니 위키에 캡처는 뜨지 않는다.)
<br>
<br>

8. 이전에 git clone 했던 폴더의 config 폴더로 이동한다.
9. sample.env.dev의 명칭을 .env.dev로 바꾸고 파일안에 노션에서 복사해온 내용을 복붙한다.
10. console(터미널) 을 열어서 `Makefile`이 있는 위치로 이동한다.
11. `make dev` 해서 서버를 실행시킨다.
12. 이제 client 의 network/APIType.js 의 통신위치를 수정한다
<img width="990" alt="image" src="https://user-images.githubusercontent.com/19462774/164257029-0b9b0ab2-2847-4ece-bc9c-1b4b47e91e34.png">

위와같이 localhost:8888로 통신하도록 한다.

13. frontend의 react 프로그램을 실행시키고 정상 통신될때까지 기다린다.


***

추가..

우리가 로컬에서 서버를 실행하고 접속하면 user의 role이 NOVICE이다.
그래서 요청을 보내면 406 Not Accepted만 받게 된다.

로컬 DB에서 우리의 role을 수정해야 하는 것을 잊지 말자!

(나(hyeonkim)는 sql 문외한이라 TablePlus라는 무료 DB GUI툴을 사용해서 권한을 수정했다.)
