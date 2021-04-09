## This

In tegenstelling tot Scope draait de Context niet om functies maar om het object. In JavaScript wordt dit object aangeroepen met `this`.

De waarde van this staat gelijk aan de context.
Zo weten we dat in de browser de window het globale object is waar de code in wordt uitgevoerd. Als je dus console.log(this) in de console uitvoerd krijg je als waarde de window terug:
```js
console.log(this)
>Window {window: Window, self: Window, document: document, name: "", location: Location, …}
```

De context is het object dat de code bevat die op dat moment wordt uitgevoerd.

Een simpeler voorbeeld:
```js
const test = {
  prop: 42,
  func: function() {
    return this.prop;
  },
};

console.log(test.func());
// expected output: 42
```

Zoals je ziet kan je met this een object uit de context aanroepen. De context heeft in dit geval een object (prop). Prop heeft een waarde van 42 en als je deze dus vervolgens ook logt komt daar 42 uit.

## Globally and inside a function
Als je terugkijkt op de vorige twee voorbeelden dan is voorbeeld 1 een voorbeeld van globale context. Dit komt omdat de functie globaal is geplaatst.

Voorbeeld 2 is een voorbeeld van een '2nd level context'. Hierbij wordt de context aangeroepen binnen een functie. 

Hieruit kan je dus concluderen dat je de context op twee verschillende manieren kunt tegenkomen en gebruiken. Echter zijn er nog meerdere vormen van context.

## Context inside event handlers
Wanneer je 'this' gebruikt in een event handler wordt niet de directe context aangeroepen maar de context van het element waar de event handler zich op richt. 
```js
('button').on('click', function() {
     console.log(this)
})

>[body.document, ..]
```

## Context vs Scope
Er is vaak verwarring tussen context en scope onder web developers. Waarbij het bij Context om het object gaat is de definitie van Scope de toegankelijkheid van elementen.

## Change the context
Er zijn verschillende methodes op de context dynamisch te beïnvloeden:

``call()``
``apply()``
``bind()``

### Call
Call is een argument waarmee je verschillende waardes kan toevoegen aan de context:
```js
cheese.call(context, param1, param2, param3 );
```

### Apply
Apply komt sterk overeen met call echter maak je naast de context gebruik van een array aan waardes:
```js
cheese.apply( context,[param1, param2, param3]);
```

### Bind
Met bind kan je een nieuwe functie genereren die je later kan hergebruiken om de context opnieuw aan te roepen.
```js
var obj = {name: 'test'};

var cheese = function(a) {
   return this.name + a;
};

cheese.call(obj, 'er')
>"tester"

cheese.apply(obj, ['ing'])
>"testing"

var hamburger = cheese.bind(obj)

hamburger('er')
>"tester"
```

## Bronnen
this - JavaScript | MDN. (2021, 19 februari). MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this

Gupta, D. (2019, 26 december). Understanding Javascript ‘this’ keyword (Context) - Towards Data Science. Medium. https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786