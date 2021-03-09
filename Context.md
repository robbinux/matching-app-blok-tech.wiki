In tegenstelling tot Scope draait de Context niet om functies maar om het object. In JavaScript wordt dit object aangeroepen met `this`.

Een voorbeeld:
```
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

## Bronnen
this - JavaScript | MDN. (2021, 19 februari). MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this