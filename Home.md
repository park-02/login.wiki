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
* <Response [406]>에러가 뜨는 이유는 서버가 클라이언트의 요청 헤더 중 User-Agent 정보가 누락되었거나 브라우저가 아닌 것으로 인식하기 때문입니다.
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
```
![image](https://github.com/user-attachments/assets/10c8448c-d5ca-486f-b9a7-e9717d0d748a)
* ```주위점 : 1위부터 50위까지는 lst50 클래스에, 51위부터 100위까지는 lst100 클래스에 들어가 있습니다. 한 페이지라도 모두 같은 클래스명을 가지는 것이 아니라, 같은 구조 안에서도 순위에 따라 서로 다른 클래스가 사용될 수 있다는 점을 알게 되었습니다.```


![image](https://github.com/user-attachments/assets/9e55f8a2-5dec-4187-a0d1-04d4abbf5a6d)

---
![image](https://github.com/user-attachments/assets/267a1586-f2da-4673-bc7e-c804853de9a5)

![image](https://github.com/user-attachments/assets/1908d557-1139-46a2-9ab6-982b724a3f88)



```Python
lst = lst_50 + lst_100 # lst50과 lst100을 합치기

for i in lst:
    title = i.select_one(".ellipsis.rank01 a") # .은 클래스를 하나로 묶고, 띄어쓰기는 안에 있는 요소를 따로 지정할 때 씁니다.
    print(title1.text)

    singer = i.select_one(".ellipsis.rank02 a") 
    print(singer.text)

    album = i.select_one(".ellipsis.rank03 a")
    print(album.text)

    print("")
```
* for문을 사용해 출력하기 위해 lst50과 lst100을 합쳐 lst로 만든 후 반복문을 돌립니다.
이때 .ellipsis.rank01(02,03) 뒤에 a를 붙이는 이유는, 해당 클래스 안에 있는 <a> 태그에 노래 제목, 가수 이름, 앨범명이 들어 있기 때문입니다.

## 결과
```Python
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

![image](https://github.com/user-attachments/assets/a24ec942-487a-438d-a7b5-511686ca4154)

