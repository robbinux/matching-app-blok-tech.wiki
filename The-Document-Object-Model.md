Het Document Object Model is de wijze waarop de browsers een document weergeven. De datastructuur hiervan noemt men de tree en de vertakkingen noemt men roots. Een html document is doorgaans vaak als volgt opgezet:

`<!doctype html>`
`<html>`
  `<head>`
    `<title>My home page</title>`
  `</head>`
  `<body>`
    `<h1>My home page</h1>`
    `<p>Hello, I am Robbin and this is my home page.</p>`
    `<p>I also wrote a book! Read it`
      `<a href="http://eloquentjavascript.net">here</a>.</p>`
  `</body>`
`</html>`

De hiërarchie binnen de DOM werkt met Parents, Childs en Siblings:

![tree example](https://eloquentjavascript.net/img/html-links.svg)

Elke node heeft een parent en elke parent heeft een child. Met behulp van JavaScript kan je hiermee recursief functies aanroepen. Voorbeeld:

function talksAbout(node, string) {
  if (node.nodeType == Node.ELEMENT_NODE) {
    for (let child of node.childNodes) {
      if (talksAbout(child, string)) {
        return true;
      }
    }
    return false;
  } else if (node.nodeType == Node.TEXT_NODE) {
    return node.nodeValue.indexOf(string) > -1;
  }
}

console.log(talksAbout(document.body, "book"));
// → true




