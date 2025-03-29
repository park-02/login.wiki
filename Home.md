작성자 : 박성현

---

## 멜론 TOP100 실시간 차트 크롤링

```Python
import requests as req
from bs4 import BeautifulSoup as bs

res = req.get("https://www.melon.com/chart/")

print(res)
```
![image](https://github.com/user-attachments/assets/e8466091-35ab-4575-8ed0-9e930d5f44a7)
* <Response [406]>에러가 뜨는 이유는 서버가 클라이언트의 요청 헤더 중 User-Agent 등의 정보가 누락되었거나 브라우저가 아닌 것으로 인식하기 때문입니다.
이 문제를 해결하려면 웹브라우저 -> F12 -> Network -> Type : Document -> headers에서
![image](https://github.com/user-attachments/assets/bbafb355-e18e-45ca-acc0-44dacec7e4d3)
를 복사해서 dictionary 자료형의 {'Header-Name': 'value'} 구조로 입력하면 됩니다. 

```Python
import requests as req
from bs4 import BeautifulSoup as bs

headers = {
    'user-agent' : 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/134.0.0.0 Safari/537.36'}

res = req.get("https://www.melon.com/chart/", headers=headers) # 크롤러가 아니라 브라우저처럼 보이게 함

print(res)
```
![image](https://github.com/user-attachments/assets/a00e3d4b-75f9-4bfc-a52b-1210e245d7e9)

---

```Python
soup = bs(res.text,"html.parser")
```
* 텍스트 형태의 HTML을 컴퓨터가 읽을 수 있도록 파싱하기 위해 BeautifulSoup을 사용합니다.


```Python

lst_50 = soup.select(".lst50")
lst_100 = soup.select(".lst100")
lst_50 = soup.select(".lst50")
lst_100 = soup.select(".lst100")

lst = lst_50 + lst_100

for i in lst:
    title1 = i.select_one(".ellipsis.rank01 a")
    print(title1.text)

    singer = i.select_one(".ellipsis.rank02 > a")
    print(singer.text)

    album = i.select_one(".ellipsis.rank03 > a")
    print(album.text)

    print("")


import requests as req
from bs4 import BeautifulSoup as bs

header = {'user-agent':
'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/134.0.0.0 Safari/537.36'}

res = req.get("https://www.melon.com/chart/index.htm", headers=header)

soup = bs(res.text,"html.parser")

lst_50 = soup.select(".lst50")
lst_100 = soup.select(".lst100")

lst = lst_50 + lst_100

for i in lst:
    title1 = i.select_one(".ellipsis.rank01 a")
    print(title1.text)

    singer = i.select_one(".ellipsis.rank02 > a")
    print(singer.text)

    album = i.select_one(".ellipsis.rank03 > a")
    print(album.text)

    print("")
```






