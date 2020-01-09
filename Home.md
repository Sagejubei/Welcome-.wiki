<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport"
     content="width=device-width, initial-scale=1, user-scalable=yes">
 
  <title>Victor's Town Hall Discussion</title>
</head>
<body>
<h1>Victor's Town Hall Discussion</h1>
<p>Welcome to Victor Cabrera Town Hall.</p>
<p>We are haiving an open discussions for our Web Design Class.</p>
</body>

<head>

textarea{

resize: none;

outline: none;

width: 394px;

font-family: tahoma;

background: #f9f9f9;

}

textarea:focus{

background: #fff;

}

input[type=“submit”]{

width: 400px;

padding: 5px 0px;

font-weight: bold;

margin-top: -6px;

}

.content{

width: 100%;

}

.comments{

width: 400px;

margin: 30px auto;

}

.insert-text{

position: relative;

}

.insert-text .loading{

position: absolute;

bottom: -25px;

display: none;

}

.insert-text .total-comment{

position: absolute;

bottom: -25px;

right: 0px;

}

.insert-text .total-comment:before{

content: "Total comment: ";

font-weight: bold;

}

.list-comments{

margin-top: 30px;

border: 1px solid #ccc;

background: #f0f0f0;

}

.list-comments > div{

padding: 10px;

border-bottom: 1px solid #ccc;

}

.list-comments > div:last-child{

border-bottom: none;

}

.editor{

border: 1px solid #ccc;

border-radius: 5px;

}

.editor-header{

border-bottom: 1px solid #ccc;

}

.editor-header a{

display: inline-block;

padding: 10px;

color: #666;

}

.editor-header a:hover{

color: #000;

}

.editor-content{

padding: 10px;

outline: none;

min-height: 80px;

background: #f9f9f9;

border-radius: 0px 0px 5px 5px;

}

.editor-content:focus{

background: #fff;

}

b{

font-weight: bold;

}

i{

font-style: italic;

}

p{

line-height: 20px;

}

a{

text-decoration: none;

}

[data-role=“bold”]{

font-weight: bold;

}

[data-role=“italic”]{

font-style: italic;

}

[data-role=“underline”]{

text-decoration: underline;

}

[class^=“menu”] {

position: relative;

top: 6px;

display: block;

width: 27px;

height: 2px;

margin: 0 auto;

background: #999;

}

[class^=“menu”]:before {

content: ‘’;

top: -5px;

width: 80%;

position: relative;

display: block;

height: 2px;

margin: 0 auto;

background: #999;

}

[class^=“menu”]:after {

content: ‘’;

top: 3px;

width: 80%;

position: relative;

display: block;

height: 2px;

margin: 0 auto;

background: #999;

}

.menu-left {

margin-right: 5px;

}

.menu-left:before{

margin-right: 5px;

}

.menu-left:after{

margin-right: 5px;

}

.menu-right {

margin-left: 5px;

}

.menu-right:before{

margin-left: 5px;

}

.menu-right:after{

margin-left: 5px;

}

</head>

<body>

<div class=“content”>

<div class=“comments”>

&lt;div class="editor"&gt;

  &lt;div class="editor-header"&gt;

    &lt;a href='#' data-role='bold'&gt;B&lt;/a&gt;

    &lt;a href='#' data-role='italic'&gt;I&lt;/a&gt;

    &lt;a href='#' data-role='underline'&gt;U&lt;/a&gt;

    &lt;a href='#' data-role='justifyleft'&gt;&lt;i class="menu-left"&gt;&lt;/i&gt;&lt;/a&gt;

    &lt;a href='#' data-role='justifycenter'&gt;&lt;i class="menu-center"&gt;&lt;/i&gt;&lt;/a&gt;

    &lt;a href='#' data-role='justifyright'&gt;&lt;i class="menu-right"&gt;&lt;/i&gt;&lt;/a&gt;

  &lt;/div&gt;

  &lt;div id="text" class="editor-content" contenteditable&gt;

    &lt;p&gt;Let's make a statement!&lt;/p&gt;

    &lt;p&gt;This is an italicised sentence.&lt;/p&gt;

    &lt;p&gt;Very important information.&lt;/p&gt;

  &lt;/div&gt;

&lt;/div&gt;

&lt;div class="insert-text"&gt;

  &lt;span class="loading"&gt;Loading...&lt;/span&gt;

  &lt;span class="total-comment"&gt;&lt;/span&gt;

  &lt;p&gt;

    &lt;input type="submit" value="Comment" /&gt;

  &lt;/p&gt;

&lt;/div&gt;

&lt;div class="list-comments"&gt;

  &lt;div&gt;Hello!&lt;/div&gt;

  &lt;div&gt;My name's Tuan Linh.&lt;/div&gt;

&lt;/div&gt;
</div>

</div>

<script>

$(document).ready(function(){

$(".editor-header a").click(function(e){

e.preventDefault();

var _val = $(this).data("role"),

    _sizeValIn = parseInt($(this).data("size-val") + 1),

    _sizeValRe = parseInt($(this).data("size-val") - 1),

    _size = $(this).data("size");

if(_size == "in-size"){

  document.execCommand(_val, false, _sizeValIn + "px");

} else{

  document.execCommand(_val, false, _sizeValRe + "px");

}
});

});

$(document).ready(function(){

var $text = $("#text"),

  $submit = $("input[type='submit']"),

  $listComment = $(".list-comments"),

  $loading = $(".loading"),

  _data,

  $totalCom = $(".total-comment");
$totalCom.text($(".list-comments > div").length);

$($submit).click(function(){

if($text.html() == ""){

  alert("Plesea write a comment!");

  $text.focus();

} else{

  _data = $text.html();

  $.ajax({

    type: "POST",

    url: window.local,

    data: _data,

    cache: false,

    success: function(html){

      $loading.show().fadeOut(300);

      $listComment.append("&lt;div&gt;"+_data+"&lt;/div&gt;");

      $text.html("");

      $totalCom.text($(".list-comments &gt; div").length);

    }

  });

  return false;

}
});

});

</script>

</body>
</html>