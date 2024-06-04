
1. 강조할 때 쓰는 태그
    
    `em` :  기울이기
    
    `strong` : 볼드 처리
    
2. 줄 바꿀 때 쓰는 태그
    
    `br` :  줄 바꾸기
    
    ```html
    <p>
      가끔 눈물을 흘린다. 눈물을 참을 수 없는 나 자신이 싫은 순간도 있다. 아픈
      마음을 달래기 위해, 소리치며 울 수 있다는 건 좋은 거야. 그렇지? 눈물은 슬픔을
      위한 것만은 아니니까. 
      <br/>
      난 눈물이 좋다. 
      <br/>
      아니, 머리가 아닌 <strong>마음으로 우는 내가 좋다.</strong>
    </p>
    
    ```
    
3. 인용 태그
    
     + `blockquote` : 전체 문장이 인용문일 때 사용
    
     + `q` :  문장 한 줄이 인용문일 때 사용, 따옴표 안 붙여도 q 쓰면 자동으로 따옴표 출력됨
    

    ```html
     <blockquote>
             인용내용
            <cite>출저, 저자...</cite>
     </blockquote>
      ```

      + 만약 인용문의 출저가 있다면 `blockquote`에 속성으로 `cite`를 써서 url 등을 남길 수도 있다


      ```html
     <blockquote cite="https://bit.ly/2mvSYrT">
      <p>
      The study is the first to project the long-term outlook for Antarctica's
      largest penguins, which can grow 1.2 meters (four ft) tall, seeking to fill a
      gap in understanding climate change and wildlife in one of the remotest parts
      of the planet.
     </p>
     <p>
     Overall, numbers were set to fall by at least 19 percent from current levels
     by 2100 as sea ice melts. And two-thirds of colonies of the birds, which have
     distinctive golden head patches, would decline by more than half, it said.
    </p>
    <p>
     <q>It's not happy news for the emperor penguin</q> said Hal Castellan of the U.S.
      Woods Hole Oceanographic Institution, a co-author of the study in the journal
      Nature Climate Change.
    </p>
    <cite>
      "Emperor Penguin Population to Slide Due to Climate Change", Scientific
      American, June 29, 2014, https://bit.ly/2mvSYrT
     </cite>
    </blockquote>
   ```

   

4. 제목과 문단 태그 실습

   ```html

   <h1>황제펭귄</h1>
   <h2>생물학적 특성</h2>
   <p>
     지구상에 생존하는 모든 펭귄들 중에서 가장 키가 크고 체중이 많이 나가는 종이다.
     서식지는 남극과 포클랜드 제도이다. 암컷과 수컷은 덩치와 깃털 무늬가 비슷하며,
     성체는 최고 122센티미터에 몸무게는 22~37킬로그램까지 나간다. 등은 검고 가슴
     부위는 창백한 노랑색을 띠고 있으며 귀 부위는 밝은 노랑색이다. 다른 펭귄들과
     마찬가지로 황제펭귄은 날지 못한다.
  </p>  
   ```
