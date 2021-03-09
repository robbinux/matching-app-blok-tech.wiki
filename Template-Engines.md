***

Template Engines zijn nuttig bij het ontwikkelen van websites. Met een Template Engine kan je modules maken voor delen van je website. Je kan er een 'default template' mee ontwerpen die je hergebruikt in elke pagina. Op deze manier hoef je maar één keer code te schrijven. De template engine zet dit om tot gewone HTML. Naast een default template kan je er ook code mee schrijven die je op verschillende pagina's hergebruikt. Denk aan een log-in scherm. Daarnaast gebruik je een template engine ook als je data wilt uitwisselen met de database. 

Er zijn erg veel mogelijkheden met Templating Engines. 


***

Ik heb de volgende Template Engines onderzocht:

* Handlebars
* Pug
* EJS


## Handlebars
Handlebars is een vrij simpele Template Engine. Het gebruikt een template en een input object om HTML of andere text formats te genereren. 

```
<p>{{firstname}} {{lastname}}</p>
```
Input object:
```
{
  firstname: "Robbin",
  lastname: "Jansen",
}
```

## Pug
Pug werkt op een soortgelijke manier als Handlebars. 

```
//- template.pug
p #{name}'s Pug source code!
```

```
const pug = require('pug');

// Compile the source code
const compiledFunction = pug.compileFile('template.pug');

// Render a set of data
console.log(compiledFunction({
  name: 'Robbin'
}));
// "<p>Robbin's Pug source code!</p>"

// Render another set of data
console.log(compiledFunction({
  name: 'Erik'
}));
// "<p>Erik's Pug source code!</p>"
```

## EJS
EJS werkt op een iets andere manier die meer lijkt op standaard JavaScript.

```
<% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
```

## Keuze 
Ik heb gekozen voor Handlebars omdat deze syntax mij het meest aanspreekt. Ik vind hem het makkelijkst te begrijpen en het lijkt mij een prettige Template Engine om JavaScript mee te schrijven.

## Bronnen

Introduction | Handlebars. (z.d.). Handlebars. Geraadpleegd op 26 februari 2021, van https://handlebarsjs.com/guide/#what-is-handlebars

Getting Started – Pug. (z.d.). Pug. Geraadpleegd op 26 februari 2021, van https://pugjs.org/api/getting-started.html

npm: ejs. (2021, 6 februari). npm. https://www.npmjs.com/package/ejs
