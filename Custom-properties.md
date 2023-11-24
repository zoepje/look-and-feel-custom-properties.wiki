Ik heb in css gebruik gemaakt van custom properties en deze gedefenieerd in de :root. Ik heb variabelen voor:

* [Font](https://github.com/zoepje/look-and-feel-custom-properties/wiki/Custom-properties#font)
* [Kleur](https://github.com/zoepje/look-and-feel-custom-properties/wiki/Custom-properties#kleur)


## Font
```CSS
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

```CSS
body{
  font-family: var(--primaryFont);
}

nav {
  font-family: var(--secondaryFont);
}
```

### Font size
Ik heb gebruik gemaakt van verschillende font sizes. Dit heb ik op deze manier toegepast.

```CSS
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
Voor de site maak ik gebruik van een kleuren palet. Deze kleuren heb ik gedefenieerd in de root. En de variabelen gebruikt in mijn css.

```CSS
:root{
  --primaryColor: #388087;
  --secondaryColor: #c2edce;
  --lightColor100: #ffffff;
  --lightColor200: #f6f6f2;
  --lightCoror300: #f5f5dc;
  --darkColor100: #000000;
}

body{
  background-color:var(--secondaryColor);
}

h2:hover{
  color: var(--lightColor200);
}

h3:hover{
  color: var(--primaryColor);
}

nav{
  background-color: var(--primaryColor);
}

nav a{
  color:var(--lightColor100);
}

nav a:hover{
  color: var(--lightCoror300);
}
```

