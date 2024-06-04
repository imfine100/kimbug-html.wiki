### 1. html 웹 문서 기본 구조 

```html
<!DOCTYPE html>
<html>
<head>
    <!--웹 문서에 관한 메타 데이터-->
    <title>Document</title>
</head>
<body>
    <!--웹 문서에 들어갈 내용-->
</body>
</html>
```

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!--title : 대제목 역할, 검색 최적화의 큰 역할을 함-->
    <title>김버그의 버그없는 HTML&CSS</title>
    <link rel="stylesheet" href="style.css">
    <link href='https://spoqa.github.io/spoqa-han-sans/css/SpoqaHanSansNeo.css' rel='stylesheet' type='text/css'>  
</head>
<body>
    <h1>hannah</h1>
    <p>안녕하세요. 한나입니다.</p>
    <script src="app.js"></script>
</body>
</html>
```

---

### 2. head 안에 쓰이는 태그(meta)

`<meta name=”메타데이터 종류” >`

```html
 <meta name="viewport" content="width=device-width, initial-scale=1.0">
```

`viewport` : 디바이스 사이즈에 따라서 알아서 반응해서 조정 될 수 있도록 넣는 태그. 요즘처럼 화면 사이즈가 다양하게 필요한 때에는 필수로 써야하는 태그임.

`content` : width는 device의 width를 따른다~! 원래 scale에 맞게 1.0으로 보여주고~

```html
<meta name="author" content="김버그"> <!--작성자-->
<meta name="keywords" content="김버그, 구름강의, 구름 에듀"> <!--키워드 검색 하면 잘 보여주렴~-->
<meta name="description" content="김버그 html 공부"> <!--어떤 웹문서인지 설명하는 부분-->
```

---

### 3. head 안에 쓰이는 태그들(meta 외)

- `title` : 대제목 역할, 검색 최적화의 큰 역할을 함

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a91b65f4-9602-44ec-876e-98bc83e4c4c5/4495aa4c-72a3-4983-a2a4-8f05ed3abb6d/Untitled.png)

- `link` : css 파일, 폰트 등을 연결해서 적용해줌. link:css 입력하면 css 연결 태그 자동 완성해줌

### body에서 쓰이는 태그

- `script` : 자바스크립트 파일 첨부 또는 자바스크립트 코드 작성할 때 사용하는 태그

```html
<script>//자바스크립트 코드 </script>
<script src="경로"></script>
```

⇒ 가장 아래에 넣는 이유 : 브라우저는 script 내부의 내용을 읽을 때까지  그 라인에 머물러 있음. 그래서 header에 넣으면 body를 렌더링 하지 못하게 됨! 

---

[참고] 폰트 사이트

[[Spoqa Han Sans Neo](https://spoqa.github.io/spoqa-han-sans/)](https://spoqa.github.io/spoqa-han-sans/)