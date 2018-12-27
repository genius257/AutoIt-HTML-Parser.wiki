# Inline code in srcipt tags
This library currently does not handle scipt content with "<".

To **try** and get around this, use the following code to remove script tags:
```AutoIt
$sHTML = StringRegExpReplace($sHTML, "<script[^>]+>.*?<\/script>", "")
```