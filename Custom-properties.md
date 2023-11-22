Ik heb in css gebruik gemaakt van custom properties en deze gedefenieerd in de :root. Ik heb variabelen voor:

* [Font](https://github.com/zoepje/look-and-feel-custom-properties/wiki/Custom-properties#font)
* Kleur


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

Ik maak gebruik van een primary font en een secondary font voor verschillende onderdelen van mijn website. De body maakt gebruik van de primary font en de navigatie maakt gebruik van de secondary font. Dit heb ik op deze manier toegepast.

```
body{
  font-family: var(--primaryFont);
}

nav {
  font-family: var(--secondaryFont);
}
```

