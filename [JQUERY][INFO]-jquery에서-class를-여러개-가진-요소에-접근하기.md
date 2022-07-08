`<ul class="nav nav-sidebar nav-main">` 에 제이쿼리로 접근하기
로 게속 class를 이어가면 된다.
```
<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
<script type="text/javascript">$('ul.nav,.nav-sidebar,.nav-main > li > a').click(function(){alert('접근성공!');})</script>
```