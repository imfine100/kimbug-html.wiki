### 1. img

```html
<!--이미지 태그-->

<img src="https://bit.ly/2mvVsGI" alt="강아지와 고양이가 서로 바라본다"/>

<img src="./images/귀여운_고양이.png" alt="고양이가 어딘가를 보고 있다">

```

⇒ 이미지가 노출되지 않거나 시각 장애인들이 페이지를 볼 때 이미지를 설명 듣기 위해서 alt 태그를 써둠

### 2. audio

```html
<!--contorls : 재생버튼이 생김-->
<audio src="/assets/audios/kimbug.mp3" controls></audio>

<!--autoplay : contorls는 쓰고 싶지 않고 자동재생을 원할 때 사용. 현재 크롬에서는 자동 재생이 막혀있음. -->
<audio src="/assets/audios/kimbug.mp3" autoplay></audio>

<!--loop autoplay : 반복해서 자동 재생  -->
<audio src="/assets/audios/kimbug.mp3" loop autoplay></audio>
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a91b65f4-9602-44ec-876e-98bc83e4c4c5/ab467ccc-7550-4395-ada9-944011139c57/Untitled.png)

```html
<!--https://developer.mozilla.org/en-US/docs/Web/HTML/Element/audio 참고!-->

<audio controls>
    <source src="/assets/audios/kimbug.wav" type="audio/wav">
</audio>
<audio>
    <source src="/assets/audios/kimbug.ogg" type="audio/ogg">
</audio>
<audio>
    <source src="/assets/audios/kimbug.mp3" type="audio/mpeg">
    <p>브라우저를 업데이트 하시는 것이 어떨까요..?</p>
    <a href="https://browsehappy.com/"> 브라우저 업데이트 하기</a>
</audio>

```

❣여러 개 형식의 파일을 넣어주는 이유? 

브라우저 별로 지원하는 형식이 다르므로 여러 개의 파일을 넣어 최대한 지원 받을 수 있도록 하는 것!

만약 모든 것이 안 뜬다면 브라우저 업데이트 문구 뜨게 하면 더 좋겠쥬..? 

❣source 태그는 type 속성을 꼭 표기해주어야 함.

[참고]

- 브라우저 별 지원하는 확장자 검색 (caniuse)

[["wav" | Can I use... Support tables for HTML5, CSS3, etc](https://caniuse.com/?search=wav)](https://caniuse.com/?search=wav)

- 브라우저 업데이트 (browse happy)

[[Browse Happy](https://browsehappy.com/)](https://browsehappy.com/)

---

### 3. video

```html
<video src="/assets/videos/kimbug.mov" controls>
</video>
```

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a91b65f4-9602-44ec-876e-98bc83e4c4c5/ee359cbe-47e7-4bf0-bd8e-b8f8e2d782dc/Untitled.png)

```html
<!--autoplay 사용하면 자동 재생 가능-->
<video controls>
    <source src="/assets/videos/kimbug.mov" type="mp4">
    <source src="/assets/videos/kimbug.mp4" type="mp4">
    <p>브라우저를 업데이트 하시는 것이 어떨까요..?</p>
    <a href="https://browsehappy.com/"> 브라우저 업데이트 하기</a>
</video>
```

⇒ audio 와 동일한 구조로 마크업 해주면 됨. 

---

### ifram

```html

<iframe width="944" height="531" src="https://www.youtube.com/embed/vdNwLK7hnPY" title="영어로 된 개발 문서 잘 읽는 법 (코딩 영어 공부 방법)" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

html이나 컨텐츠를 넣을 때 사용함. 유튜브, 트위터 등을 쉐어할 때 복붙해서 사용하면 됨.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/a91b65f4-9602-44ec-876e-98bc83e4c4c5/aa2fb10c-48ed-4e94-bfab-d206230db143/Untitled.png)