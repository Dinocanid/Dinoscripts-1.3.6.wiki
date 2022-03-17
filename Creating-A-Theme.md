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