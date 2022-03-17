This tutorial won't go over the basics of HTML and CSS, so you'll have to search through the internet for that. What it will cover though is how to apply that knowledge to creating a theme.

Any theme on the 'net can be used for your website, and I do mean any! For the sake of this tutorial, we'll be trying out [this template](https://html5up.net/editorial).

## Step 1
Go ahead and download the ZIP file, then create a new folder in ".../templates/" and name it whatever you want. I'll just call it "editorial". Upload the "assets" and "images" folders into your new template folder. Don't upload the HTML files since they won't quite work on their own. We'll have to do some editing.

## Step 2
Create a brand new file in the "editorial" folder called "header.tpl", and also open "generic.html" from the ZIP file in some sort of code editor. I recommend [Notepad++](https://notepad-plus-plus.org/).

Then you want to copy-paste these lines of code into your header.tpl file:

```html
<html>
	<head>
		<title>Generic - Editorial by HTML5 UP</title>
		<meta charset="utf-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no" />
		<link rel="stylesheet" href="assets/css/main.css" />
	</head>
```

We're not quite where we need to be yet though. We should make use of Mysidia's template variables so we don't have to do as much legwork later.

```html
<html>
	<head>
		<title>{$browser_title}</title>
		<meta charset="utf-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no" />
		{$header->loadFavicon("{$home}favicon.ico")}
		{$header->loadStyle("{$home}{$temp}{$theme}/assets/css/main.css")}
		{$header->loadStyle("{$home}{$css}/menu.css")}
		{$header->loadStyles()}
		{$header->loadAdditionalStyle()}
		{$header->loadScript("//ajax.googleapis.com/ajax/libs/jquery/3.6.0/jquery.min.js")}
		{$header->loadScripts()}
		{$header->loadAdditionalScript()}
	</head>
```

That's all of the header.tpl. Save and close it before moving on and creating a template.tpl file. It's quite long so I'm not going to copy it all _here_, but you're basically going to gut it.

```html
{include file="{$root}{$temp}{$theme}/header.tpl"}
<body class="is-preload">
	<!-- Wrapper -->
	<div id="wrapper">
		<!-- Main -->
		<div id="main">
			<div class="inner">
				<!-- Header -->
				<header id="header">
					<a href="{$path}index" class="logo"><strong>{$site_name}</strong></a>
									
					<ul class="icons">
						<li><a href="../#" class="icon brands fa-twitter"><span class="label">Twitter</span></a></li>
						<li><a href="#" class="icon brands fa-facebook-f"><span class="label">Facebook</span></a></li>
						<li><a href="#" class="icon brands fa-snapchat-ghost"><span class="label">Snapchat</span></a></li>
						<li><a href="#" class="icon brands fa-instagram"><span class="label">Instagram</span></a></li>
						<li><a href="#" class="icon brands fa-medium-m"><span class="label">Medium</span></a></li>
					</ul>
				</header>
				{$menu}
				<!-- Content -->
				<section>
					<header class="main">
						<h1>{$document_title}</h1>
					</header>
					{$document_content}
				</section>
			</div>
		</div>
		<!-- Sidebar -->
		<div id="sidebar">
			<div class="inner">
				<!-- Menu -->
				<nav id="menu">
					<header class="major">
						<h2>Menu</h2>
					</header>
					{$sidebar}
				</nav>
				<!-- Footer -->
				<footer id="footer">
					{$footer}
				</footer>
			</div>
		</div>
	</div>
	<!-- Scripts -->
		<script src="{$home}{$temp}{$theme}/assets/js/browser.min.js"></script>
		<script src="{$home}{$temp}{$theme}/assets/js/breakpoints.min.js"></script>
		<script src="{$home}{$temp}{$theme}/assets/js/util.js"></script>
		<script src="{$home}{$temp}{$theme}/assets/js/main.js"></script>
</body>
</html>
```

You may have noticed that I removed this following line of code from the original template:
```html
<script src="assets/js/jquery.min.js"></script>
```
That's because it causes some conflict that will break certain areas of the site (IE: profile tabs), so be sure to delete it! Now, save and close your template.tpl file.

## Step 3
Navigate to "Admin CP -> Themes -> Add/Install New Theme" and fill out the Theme Name and Theme Folder. Then, check the box at the bottom that says "The style has been uploaded to the site, and is pending for installation". Do not fill out the other fields!

![Screenshot 2022-03-17 at 11-23-16 Wildlife Park](https://user-images.githubusercontent.com/20864790/158836080-46759e2b-1536-48c6-87ec-007382a0ed76.png)

Click the "Create/Install Theme" button and you should be good to go! Visit "yoursite.com/changestyle" and select the newly created theme. Here's an example of what the myadopts page looks like:

![Screenshot 2022-03-17 at 11-44-34 Wildlife Park](https://user-images.githubusercontent.com/20864790/158838261-e5af0121-9c60-4000-a57a-0117ec7c5d6e.png)