# dayjs
dayjs는 날짜데이터를 파싱하는 패키지이다.

![image](https://user-images.githubusercontent.com/19462774/163663794-0bf33e6a-8b0c-4159-a7c8-83e9476611e1.png)
보통 이런식으로 날짜데이터를 그냥 던져버리는데 dayjs를 이용하여서 이 데이터의 필요한 부분만 잘라서 출력할 수 있다.

# 설치
`npm install -y dayjs`

# 사용하기
![image](https://user-images.githubusercontent.com/19462774/163663809-e2024780-ff29-42e4-ad7a-d5b4779f37f5.png)

```js
import dayjs from 'dayjs';
  const getCommentTime = time =>
    dayjs(time).isSame(dayjs(), 'day')
      ? dayjs(time).format('HH:mm')
      : dayjs(time).format('MM/DD');
```