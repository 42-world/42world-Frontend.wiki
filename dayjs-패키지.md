# dayjs
dayjs는 날짜데이터를 파싱하는 패키지이다.

![image](https://user-images.githubusercontent.com/19462774/163663794-0bf33e6a-8b0c-4159-a7c8-83e9476611e1.png)

dayjs()로 서버쪽에 데이터를 던지는데<br>
그러면 이게 도대체 몬지... 인간이 해석할 수 없는 무언가가 나온다.<br>
dayjs를 이용하여서 이 데이터의 필요한 부분만 잘라서 출력할 수 있다.<br>

# 설치
`npm install -y dayjs`<br>

# 데이터 변환하기

![image](https://user-images.githubusercontent.com/19462774/163664056-4d196bfa-543a-4470-ac90-f13896dc512b.png)

![image](https://user-images.githubusercontent.com/19462774/163664031-3134236f-49ad-4a6b-9818-0d6d2b7f5ad8.png)

<br>
먼저 dayjs로 createdAt 데이터를 긁어보면 위와같이데이터가 출력된다.<br>
확인해보면 우리가 받았던 이상한 데이터가 모두 파싱되어 출력된것을 확인할 수 있다.<br>
<br>

![image](https://user-images.githubusercontent.com/19462774/163664223-f2e5a9bd-47c5-421b-a931-79c6771cfcbf.png)

<br>
이 상황에서 오늘 이 글이 작성된것인지를 확인하기 위해 isSame을 사용했다.<br>
<br>

![image](https://user-images.githubusercontent.com/19462774/163664239-0d33427f-e525-4d21-a241-700057de6466.png)

<br>
만약 dayjs()를 그냥 사용하면 현재 날짜/시간이 출력되는데 이걸 이용해서 createdAt이 오늘인지를 확인한다.<br>
1. dayjs(time)에 isSame 함수를 사용한다.<br>
2. 매개변수로 dayjs()와 "day"를 입력한다.<br>
3. dayjs(time)의 day부분과 dayjs()의 오늘 데이터중 day 부분을 비교한다.<br>
4. 둘이 같은 날짜이면 true 아니면 false를 반환한다.<br>
<br>
만약같다면 시간이 출력되고 다르다면 날짜를 출력해주면된다.<br>
<br>

![image](https://user-images.githubusercontent.com/19462774/163664302-4e663ee8-0ccf-4a6c-8048-48071178db82.png)

보다 자세한 설명은 위의 블로그 내용을 확인할 것<br>

# 완성
![image](https://user-images.githubusercontent.com/19462774/163664287-a2c510c5-a568-4127-b30e-cdec3b14e792.png)

출력형식은 dayjs(time).format()으로 지정해주면된다.<br>

# 참고
https://jsikim1.tistory.com/196