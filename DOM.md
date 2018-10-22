Add text a the element.
```javascript
var title= document.getElementById('title');

//Insert text...
title.innerHTML  = "Hello!";
```

Create a component
```javascript
var $input = document.createElement('input');

//Insert in container
$Container.appendChild($input);
```

Attr input type text
```javascript
//Input add Attr
$input.name = "name";
$input.id = "name";
$input.type = "text";
$input.required = true;
$input.autofocus = true;
$input.placeholder = "My name";
```