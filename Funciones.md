## Substring

```
cad.substring(inicio, fin);
```

```
var cad = "Cadena de texto";
```

```
for (var i = 0; i < cad.length; i++) {
	if(cad[i]==" "){
		num = i;
		first = cad.substring(0, num);
		second = cad.substring(num);
	}
}
```

