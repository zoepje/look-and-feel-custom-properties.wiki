Ik heb in css gebruik gemaakt van custom properties en deze gedefenieerd in de :root. Ik heb variabelen voor:

* [Font](https://github.com/zoepje/look-and-feel-custom-properties/wiki/Custom-properties#font)
* [Kleur](https://github.com/zoepje/look-and-feel-custom-properties/wiki/Custom-properties#kleur)


## Font
```
:root{
   --primaryFont: system-ui, -apple-system, Roboto, 'Open Sans', sans-serif;
   --secondaryFont: system-ui, -apple-system, Verdana, sans-serif;
   --headingSize1: 5em;
   --headingSize2: 2em;
   --headingSize3: 1em;
   --textFontsize: 18px;
   --smallFontsize: 0.7em;
}

```

### Font family
Ik maak gebruik van een primary font en een secondary font voor verschillende onderdelen van mijn website. De body maakt gebruik van de primary font en de navigatie maakt gebruik van de secondary font. Dit heb ik op deze manier toegepast.

```
body{
  font-family: var(--primaryFont);
}

nav {
  font-family: var(--secondaryFont);
}
```

### Font size
Ik heb gebruik gemaakt van verschillende font sizes. Dit heb ik op deze manier toegepast.

```
header{
  font-size: var(--headingFontsize3);
  transition: 1s;
}

header:hover{
  font-size: var(--headingSize1);
}

.medium{
  font-size: var(--headingSize2);
}

.groot{
  font-size: var(--headingSize1);
}

.klein{
  font-size: var(--smallFontsize);
}

```

## Kleur
