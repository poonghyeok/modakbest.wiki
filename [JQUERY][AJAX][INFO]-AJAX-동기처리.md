#### ajax는 기본적으로 비동기 처리입니다. 
그런데 javascript에서 특정 ajax 가 끝난 뒤에 처리되었으면 하는 또 다른 함수가 있는데 ajax는 비동기 처리이기 때문에 원치않게
<br>
뒤에 처리 되어야 할 코드가 먼저 처리가 되서 예상과 다른 결과가 나올 수도 있습니다. 
<br>
##### ajax json parameter 에서 async 속성을 false로 한다면, ajax도 동기적 처리가 되므로 코드를 순서대로 처리할 수 있게 됩니다.
<br>
```javascript
$.ajax({
		type : 'post',
		url : '/semiproject/comment/getCommentListByBoardId',
		data : {'cmt_bid' : $('#board_id').val()},
		dataType : 'json',
		async : false,
		success : function(data){
			console.log(JSON.stringify(data));
			jsonArrayToCommentList(data);
		},
		error : function(err){
			console.log(err);
		}
	})
```
  