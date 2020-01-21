<!DOCTYPE html>
<html>
<head>
<title>Victor's Home Page</title>
<meta charset="UTF-8">
<link rel="stylesheet" href="style.css">
</head>
<body>
<h2>Welcome to Victor Cabrera Town Hall.</h2>
<p>We are having an open discussions for our Web Design Class.</p>
<p>Please enter your e-mail address to subscribe to our newsletter.</p>
<p class="first field">E-Mail: <input type="text" name="email" id="email"
title="Enter e-mail here."></p> 
<p><input type="submit" value="Subscribe"></p>
<div frameset cols="25%,50%,25%">
  <frame src="frame_a.htm">
  <frame src="frame_b.htm">
  <frame src="frame_c.htm">
</frameset>
<form action="/html/tags/html_form_tag_action.cfm" method="post">
<div>
<textarea name="comments" id="comments" style="font-family:sans-serif;font-size:1.2em;">
Hey... say something!
</textarea>
</div>
<input type="submit" value="Submit">
</form>
</body>
<audio src="/music/good_enough.mp3" controls>	
<p>Fallback content goes here.</p>
</audio>
<iframe src="/html/tags/html_iframe_tag_example.cfm" width="150" height="150" seamless></iframe>
<iframe width="375" height="315" src="<iframe width="723" height="409" src="https://www.youtube.com/embed/PzJIvYNFN6c" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</html>