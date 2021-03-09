Een closure is een combinatie van een functie die samengebundeld is met referenties uit zijn omliggende omgeving (the lexical environment). Een closure geeft je toegang tot de scope van van de functie binnen een externe functie. In JavaScript worden closures gemaakt elke keer dat je een functie is aangemaakt.

Een voorbeeld:
```
function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```
De reden dat deze code werkt in JavaScript komt door closures. `myFunc` is een referentie naar de instantie van de functie `displayName` die aangemaakt is bij het runnen van `makeFunc`. `displayName` houdt een referentie met zijn lexical environment (waarin de variabele `name` bestaat). Om deze reden blijft de variabele `name` nog steeds beschikbaar voor gebruik.

## Bronnen

Closures - JavaScript | MDN. (2021, 19 februari). MDN. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures


