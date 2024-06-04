### 1. table 태그 기본 구조

```html
    <table>
        <tr>
           <th>테이블 헤더</th>
           <td>테이블 데이터</td>
        </tr>
    </table>
```
+ `tr` : table row (가로)
+ `th` : table header (테이블 헤더)
+ `td` : table data (테이블 데이터)


### 2. 예제 코드

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>표 Table 심화</title>
    <link rel="stylesheet" href="./style/style.css">
</head>
<body>
    <table>
       <tr>
        <thead>     
        <th scope="col"></th>
        <th scope="col">월</th>
        <th scope="col">화</th>
        <th scope="col">수</th>
        <th scope="col">목</th>
        <th scope="col">금</th>
       </tr>
    </thead>
    <tbody>           
        <tr>
            <th scope="row">1교시</th>
            <td rowspan="2" class="html-css-basic">왕초보 HTML &amp; CSS</td>
            <td class="coding">모각코</td>
            <td rowspan="2" class="html-css-basic">왕초보 HTML &amp; CSS</td>
            <td class="coding">모각코</td>
            <td rowspan="2" class="html-css-basic">왕초보 HTML &amp; CSS</td>
        </tr>
        <tr>
            <th scope="row">2교시</th>
            <!--<td>왕초보 HTML &amp; CSS</td>-->
            <td rowspan="2" class="js-skillup">JavaScript 스킬업</td>
            <!--<td>왕초보 HTML &amp; CSS</td>-->
            <td rowspan="2" class="js-skillup">JavaScript 스킬업</td>
            <!--<td>왕초보 HTML &amp; CSS</td>-->
        </tr>
        <tr>
            <th scope="row">3교시</th>
            <td class="js-basic">JavaScript 시작반</td>
            <!--<td rowspan="2">JavaScript 스킬업</td>-->
            <td class="js-basic">JavaScript 시작반</td>
            <!--<td rowspan="2">JavaScript 스킬업</td>-->
            <td class="js-basic">JavaScript 시작반</td>
        </tr>
        <tr>
            <th colspan="6">점심시간</th>
        </tr>
        <tr>
            <th scope="row">4교시</th>
            <td class="sass-basic">SASS 기초반</td>
            <td rowspan="2" class="portfolio">HTML &amp; CSS 포트폴리오반</td>
            <td rowspan="2">Open Seminar</td>
            <td rowspan="2" class="portfolio">HTML &amp; CSS 포트폴리오반</td>            
            <td class="sass-basic">SASS 기초반</td>
        </tr>
        <tr>
            <th scope="row">5교시</th>
            <td class="coding">모각코</td>
            <td class="coding">모각코</td>
        </tr>
    </tbody>
    </table>
</body>
</html>
```

[완성본]

![image](https://github.com/imfine100/kimbug-html/assets/133769223/cd3af24e-5895-4c7b-9277-df47fed5a3f0)


[메모]
+ `<th scope="row | col">` : 범위를 정해주는 속성 (가로 또는 세로 헤더)
+ `tbody` 안에서도 대표하는 칸은 `th`로 표기! 
+ 모든 표는 한 줄(row)씩 작업함



### 3. rowspan, colspan 헷갈리지 않는 법

+ `rowspan="숫자"`  : 세로 병합
+ `colspan="숫자"`  : 가로 병합

[잘못된 

![image](https://github.com/imfine100/kimbug-html/assets/133769223/473a8ead-b2a9-446b-894c-d6a4420bd479)

![image](https://github.com/imfine100/kimbug-html/assets/133769223/15758b46-486f-492c-884c-4cfcf4999ed7)

+ `rowspan`을 쓰면 그 다음 `row`가 영역을 침범 당했다고 생각해서 옆으로 튀어나감
+ 다음 줄은 `rowspan` 개수만큼 `td` 개수가 작아진다고 생각하면 됨.

![image](https://github.com/imfine100/kimbug-html/assets/133769223/05162628-91f6-4d0b-81d9-932899feca8a)

![image](https://github.com/imfine100/kimbug-html/assets/133769223/8b4119a3-5f7a-4e52-9ee7-44737b46bde0)

