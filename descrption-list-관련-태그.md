### dl (description list) 태그

1. 언제 사용하나요?
   * 용어를 정의할 때
   * key-value로 정보를 제공할 때

2. 자식태그
   * `dt (description term)` : 용어 또는 key 
   * `dd (description data)` : 설명 또는 value
   * `dfn (description definition)` : 정의를 한다는 것을 좀 더 명확히 나타낼 때

 [참고] div 도 자식 태그로 사용 가능하다

***


### 예시

 1) `dd` 내부에 `a 태그`를 넣어서도 사용이 가능함

```html
<dl>
    <dt>한나</dt>
    <dd>한나는 풀스택 개발자이다</dd>
    <dd><a href="www.hannah.com"></a></dd>
</dl>
```

2) `key` 여러 개와 `value `하나도 가능함

```html
<!--동일안 의미의 key 여러개와 이를 설명하는 value 하나로도 사용 가능함-->
<!--{김버그,Kim Burg : 김버그는 웹 프론트엔드 개발자이다 }-->
<dl>
    <dt>김버그</dt>
    <dt>Kim Burg</dt>
    <dd>김버그는 웹 프론트엔드 개발자이다</dd>
</dl>
```

3) `dl`안에 `div`로 그룹핑 할 수 있음

```html
<!--dl 안에 div 로 그룹핑할 수 있다.-->
<dl>
    <div>
        <dt>사과</dt>
        <dd>사과에 대한 설명</dd>
    </div>
    <div>
        <dt>바나나</dt>
        <dd>바나나에 대한 설명</dd>
    </div>
</dl>

```

```html
<dl>
  <dt>학습 學習 [학씁]</dt>
  <dd>1. noun 배워서 익힘.</dd>
  <dd>
    2. noun 심리 경험의 결과로 나타나는, 비교적 지속적인 행동의 변화나 그
    잠재력의 변화. 또는 지식을 습득하는 과정
  </dd>
</dl>

<dl>
  <div>
    <dt>Open:</dt>
    <dd>월요일</dd>
    <dd>화요일</dd>
    <dd>수요일</dd>
    <dd>목요일</dd>
    <dd>금요일</dd>
  </div>
  <div>
    <dt>Close:</dt>
    <dd>토요일</dd>
    <dd>일요일</dd>
    <dd>공휴일</dd>
  </div>
</dl>

<dl>
  <dt>Username:</dt>
  <dd>김버그</dd>
  <dt>Email:</dt>
  <dd>kimbugx@gmail.com</dd>
  <dt>Passport #:</dt>
  <dd>M********</dd>
  <dt>Nationality:</dt>
  <dd>Republic of Korea</dd>
</dl>

```
![](![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a91b65f4-9602-44ec-876e-98bc83e4c4c5/e7439b24-9c81-46a7-98df-ba5783b54d53/Untitled.png))