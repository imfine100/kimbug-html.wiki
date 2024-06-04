### 1. form 태그

```html
<from action = "API 주소" method="GET/PUT">
</form>
```

### **2. input 태그**

1)텍스트, 숫자

```html
<from action = "" method="GET">
	<input type="text" peacholder = "아이디를 입력하세요" maxlength="10"required/>
	<input type="number"   minlength="3" />
<button>
	submit
</button>	
</form>
```

- `maxlength` : 최대 길이
- `minlength` : 최소 길이
- `required` 필수 값 (없으면 알림 뜸)

2)파일 다운로드

```html
<from action = "" method="GET">
	<input type="file" accept=".png, .jpg" />
<button>
	submit
</button>	
</form>
```

- `accept`속성으로 확장자를 지정할 수 있음. 지정한 확장자가 아니면 안 뜸!

### **3. label 태그**

```html
	<label for="input의 id">이름</label>
	<input type="text" id="input의 id" />

	<label for="user-name">이름</label>
	<input type="text" id="urser-name" />
```

---

### 4. radio 버튼

```html
<input type="radio" name ="subscription" id="subscribed" />
<label for="subscribed">구독중</label>
<input type="radio" name ="subscription" id="unsubscribed" />
<label for="unsubscribed">미구독</label>
```

+ 연관 있는 radio 타입 input에 name을 지정해주면 서로 연관이 있다는 것을 인식함 
+ 하나 누르면 반대쪽 체크는 해지 됨

```html
<!-- index.html -->

<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>Form - Input</title>
  <link rel="stylesheet" href="https://spoqa.github.io/spoqa-han-sans/css/SpoqaHanSans-kr.css" rel="stylesheet" type="text/css">
  <link rel="stylesheet" href="./styles.css">
</head>
<body>
    
<form action="" method="GET">
	<input type="radio" name="subscription" value="subscripted" id="subscripted" />
	<label for="subscripted">구독중</label>
	<input type="radio" name="subscription" value="unsubscripted" id="unsubscripted" />
	<label for="unsubscripted">미구독</label>
	<button type="submit">
		submit
	</button>
</form>
</body>
</html>
```

`name` : 두 개의 라디오 버튼이 연관 되어 있다는 것을 알려줌! 그런 의미에서 같은 이름으로 해야 함.

`id` : 각각의 input을 구분해주기 위한 고유의 구분값

`value` : 어떤 값이 선택 되었는지 전송(submit)했을 때 구분해주기 위해 각각 다른 값을 넣어야 함.

![image](https://github.com/imfine100/kimbug-html/assets/133769223/371b2c02-9f8e-45da-aeab-cb458f2d2c1f)

+ 어떤 버튼을 선택 했느냐에 따라 다른 값을 가지고 감~!

```html
<!-- index.html -->

<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>Form - Input</title>
  <link rel="stylesheet" href="https://spoqa.github.io/spoqa-han-sans/css/SpoqaHanSans-kr.css" rel="stylesheet" type="text/css">
  <link rel="stylesheet" href="./styles.css">
</head>
<body>
    
<form action="" method="GET">
	<input type="radio" name="subscription" value="subscripted" id="subscripted" />
	<label for="subscripted">구독중</label>
	<input type="radio" name="subscription" value="unsubscripted" id="unsubscripted" />
	<label for="unsubscripted">미구독</label>
	
	<hr/>
	
	<input type="radio" name="apple" value="0" id="apple" />
	<label for="apple">사과</label>
	<input type="radio" name="apple" value="1" id="unapple" />
	<label for="unapple">사과아님</label>
	
	<button type="submit">
		submit
	</button>
</form>
</body>
</html>
```

![image](https://github.com/imfine100/kimbug-html/assets/133769223/fe2a520d-f878-44ba-af66-1d8e9e7610a7)

+ 서로 다른 radio 그룹은 반대로 선택해도 해지 되지 않는다. (당연함)


![image](https://github.com/imfine100/kimbug-html/assets/133769223/27c08066-5f54-4e57-a7ee-869d2871bb2f)
+ 두 개 선택하면 & 로 연결돼서 name=value & name = value 형태로 url 나옴~!

---

### 5. checkbox 버튼

```html
<h1>
	사용가능언어
</h1>
<form>
	<input type="checkbox" id="html" name="skills" value="html"/>
	<label for="html">HTML</label>
		<input type="checkbox" id="css" name="skills"  value="css"/>
	<label for="css">CSS</label>
		<input type="checkbox" id="js" name="skills"  value="js"/>
	<label for="js">JS</label>
	<button type="submit">
		submit
	</button>
</form>
```

`name` : 두 개의 라디오 버튼이 연관 되어 있다는 것을 알려줌! 그런 의미에서 같은 이름으로 해야 함.

`id` : 각각의 input을 구분해주기 위한 고유의 구분 값

`value` : 어떤 값이 선택 되었는지 전송(submit)했을 때 구분해주기 위해 각각 다른 값을 넣어야 함.

![image](https://github.com/imfine100/kimbug-html/assets/133769223/43f9e368-d4f4-4f61-ba4a-989ad7cc37c9)

+ 체크한 개수만큼 name=value 형태에 &로 연결되어 submit 된다

---

### 6. select 태그

```html
<form action="" method="GET">
	<label for="skill">사용 가능 스킬</label>
	<select name="skills" id="skill">
		<option value="html">HTML</option>
		<option value="css">CSS</option>
		<option value="javascript">JavaScript</option>
	</select>
	<button type="submit">
		submit
	</button>
</form>
```

![image](https://github.com/imfine100/kimbug-html/assets/133769223/15bcd509-9001-43e6-a8e5-83016fcff1a2)
⇒ `name=value` 로 값이 submit 되는 것을 확인할 수 있다.

```html
<form action="" method="GET">
	<label for="skill">사용 가능 스킬</label>
	<select multiple name="skills" id="skill">
		<option value="html">HTML</option>
		<option value="css">CSS</option>
		<option value="javascript">JavaScript</option>
	</select>
	<button type="submit">
		submit
	</button>
</form>
```

![image](https://github.com/imfine100/kimbug-html/assets/133769223/4812999e-5875-4032-b889-bc359dfb88b9)
⇒ select `multiple` 속성을 추가 해주면 ctrl을 눌렀을 때 여러개를 선택할 수 있다. 

 submit 했을 때 값도 선택한 만큼 넘어간다.

---

### 7. textarea 태그

```html
<input type="text" />
<textarea></textarea>
```

![image](https://github.com/imfine100/kimbug-html/assets/133769223/37f4f4ca-4d74-4f35-bdd8-75980de175fa)


⇒ `input`과 `textarea`차이

⇒ `rows` , `cols`  속성으로 높이, 너비 수정할 수 있으나.. CSS 처리 가능하므로 꼭 기억하진 않아도 됨

---

### 8. button 태그

```html
	<button type="submit">
		submit
	</button>
```

⇒ `type` 을 반드시 적어줘야 함! (button, submit)