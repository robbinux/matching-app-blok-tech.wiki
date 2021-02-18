### - Chapter 15: Handling Events

**EVENT HANDLERS**
Het is handig om interacties waar te nemen aan de hand  van events. Dan hoef je een actie niet constant waar te nemen.
In JavaScript gaat dit als volgt:

```
edit & run code by clicking it<p>Click this document to activate the handler.</p>
<script>
  window.addEventListener("click", () => {
    console.log("You knocked?");
  });
</script>
```

|| **EVENTS AND DOM NODES**
Je kan ook eventlisteners toepassen op DOM elementen zoals buttons.
In JavaScript gaat dit als volgt:

```
<button>Click me</button>
<p>No handler here.</p>
<script>
  let button = document.querySelector("button");
  button.addEventListener("click", () => {
    console.log("Button clicked.");
  });
</script>
```

### - Chapter 18: HTTP and Forms

HTTP staat voor HyperText Transfer Protocol. Het is een systeem waarmee data wordt opgevraagd en geleverd aan het web. JavaScript heeft toegang tot dit systeem en kan er data mee ophalen.

|| **THE PROTOCOL**

Voorbeeld van https://eloquentjavascript.net/18_http.html :

> If you type eloquentjavascript.net/18_http.html into your browser’s address bar, the browser first looks up the address of the server associated with eloquentjavascript.net and tries to open a TCP connection to it on port 80, the default port for HTTP traffic. If the server exists and accepts the connection, the browser might send something like this:
> 
> GET /18_http.html HTTP/1.1
> Host: eloquentjavascript.net
> User-Agent: Your browser's name
> Then the server responds, through that same connection.
> 
> HTTP/1.1 200 OK
> Content-Length: 65585
> Content-Type: text/html
> Last-Modified: Mon, 08 Jan 2018 10:29:45 GMT
> 
> <!doctype html>
> ... the rest of the document

Dit opvragen noemen we een request en dat doet de client als volgt:

`GET /18_http.html HTTP/1.1`

GET  = geeft aan dat je een specifieke resource wilt
DELETE = geeft aan dat je een resource wilt verwijderen
PUT = geeft aan dat je een resource wilt aanpassen
PETCH = 
POST = geeft aan dat je een resource wilt aanmaken

18_http.html is in dit geval de opgevraagde resource. De resource is vaak een bestand op de server maar dat hoeft niet. Een resource kan alles zijn dat doet alsof het een bestand is.

HTTP/1.1 geeft aan welke versie van HTTP het protocol gebruikt.

|| **BROWSERS & HTTP**

Bij het doen van een data request moeten er vaak meerdere bronnen worden opgehaald. Om dit snel te doen moet de browser meerdere GET commands tegelijk doen. 

Als je met een form informatie naar een webserver wilt sturen doe je dat als volgt:

```
edit & run code by clicking it<form method="GET" action="example/message.html">
  <p>Name: <input type="text" name="name"></p>
  <p>Message:<br><textarea name="message"></textarea></p>
  <p><button type="submit">Send</button></p>
</form>
```
De informatie die hieruit komt wordt op deze manier toegevoegd aan het einde van de url als een query string.
bijvoorbeeld:
`GET /example/message.html?name=Jean&message=Yes%3F HTTP/1.1`

? = end of path part and start of the query
& = scheidingslijn tussen messages

Als deze tekens in het verstuurde bericht zitten worden deze omgezet tot strings:
```
console.log(encodeURIComponent("Yes?"));
// → Yes%3F
console.log(decodeURIComponent("Yes%3F"));
// → Yes?
```

|| **FETCH**
De interface waarmee browser javascript requests worden gemaakt heet fetch. Met fetch kun je een promise oplossen naar een response object wat informatie over de server’s response vasthoud zoals statuscode en headers.

```
fetch("example/data.txt")
  .then(resp => resp.text())
  .then(text => console.log(text));
// → This is the content of data.txt
```

|| **HTTP SANDBOXING**
Webbrowsers zijn zo beveiligd dat websites niet zomaar van elkaar requests kunnen doen door middel van HTTP. Als je dit toch wilt doen dan kan dat door dit in de response te plaatsen:

`Access-Control-Allow-Origin: *`

