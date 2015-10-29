<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<script src="http://code.jquery.com/jquery-1.11.3.min.js"></script>
<script type="text/javascript">



$( document ).ready(function() {
	
	var str = '{ "result" : [' +
	'{ "state":"ABC" ,"city":"John" , "address":"Doe", "zip":"1234" },' +
	'{ "state":"ABC" , "city":"Anna" , "address":"Smith",  "zip":"5678" },' +
	'{ "state":"ABC" , "city":"Peter" , "address":"Jones",  "zip":"9812" } ]}';
	
    var obj = JSON.parse(str);
    var array = obj.result;
    var html = "<ul>";
    for (i = 0; i < array.length; i++) {
    	html = html + " <li>Sate : "+array[i].state+" city : "+array[i].city+" address : "+array[i].address+" Zip : "+array[i].zip+"</li> ";
    }
    html=html + "</ul>";
    $('#result-div').html(html);
});
</script>
<title>Insert title here</title>
</head>
<body>
<div id="result-div"></div>
</body>
</html>