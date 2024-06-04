### 1. abbr

약자, 약어의 뜻을 표시해주는 태그

```html
<abbr title=”풀네임”></abbr> 
```

```html
<p>
    너 혹시... <abbr title="Attention-deficit/hyperactivity disorde">ADHD</abbr> 아니야?
</p>
```

![image](https://github.com/imfine100/kimbug-html/assets/133769223/3791a325-cf98-464b-a64f-ad279ba0ce02)

⇒ 마우스 가져다 대면 뜻이 보임

### 2. address

1. 물리적 주소
2. URL
3. E mail
4. 전화번호
5. SNS 연결 링크

```html
<address>연락처</<address>
```

```html
<address>
    <h1>김버그</h1>
    <a href="https://youtube.com/c/kimbug">https://youtube.com/c/kimbug</a>
</address>
```

![image](https://github.com/imfine100/kimbug-html/assets/133769223/64cb6b2b-3a2a-4337-a6ff-687054fdc0af)


### 3. pre

태그 내에 입력한 대로 공백, 줄바꿈 인식 됨

```html
<pre>
    사랑해요
          김버그
</pre>

<pre>
   ㅇ ㅏ ㄴ ㅕ  ㅎ ㅏ ㅅ ㅔ ㅇ  
     ㄴ    ㅇ               ㅛ   
</pre>

```
![image](https://github.com/imfine100/kimbug-html/assets/133769223/a08c31c7-14c7-4d44-ac1c-34b6abadde61)


```html
<pre>
  <code>
    console.log('hello hannah');
        var hannah = 'hannah';
  </code>
</pre>

```
![image](https://github.com/imfine100/kimbug-html/assets/133769223/54b9ae96-0a0c-4b62-85e1-73d2eb88ae3b)


⇒ `pre` 태그 내에 `code` 태그를 사용하면 들여쓰기 등이 그대로 표현되기 때문에 같이 쓰는 경우가 많음