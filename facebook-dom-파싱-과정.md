17.02.12 기준

`<div class="fbUserContent _5pcr" role="article" aria-label="소식">` 밑에 div 두개가 있다. 
하나는 content, 나머지는 리액션 및 댓글
```html
<div class="fbUserContent _5pcr" role="article" aria-label="소식">
  <div class="_1dwg _1w_m _2ph_">...</div>
  <div>...</div>
</div>
```

그래서 지금 insert 해놓은 저장하기 버튼을 누르면
```html
<form rel="async" class="commentable_item" method="post" data-ft="{&quot;tn&quot;:&quot;]&quot;}" action="/ajax/ufi/modify.php" onsubmit="return window.Event &amp;&amp; Event.__inlineSubmit &amp;&amp; Event.__inlineSubmit(this,event)" id="u_0_2a">
```

이 폼을 찾고, 그 div 를 찾고, previousSibling으로 저 content가 있는 dom(`_1dwg _1w_m _2ph_`)을 찾음
내려가서 `<div class="_1dwg _1w_m _2ph_">` 찾고 p랑 a 긁어오면 됨
