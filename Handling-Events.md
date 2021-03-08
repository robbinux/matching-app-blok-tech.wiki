## Event Listeners
Aan de hand van EventListeners kan je zorgen dat bij een bepaalde event er een actie wordt ondernomen. Een voorbeeld:

`<p.>Click this document to activate the handler.</p.>`

`<script>`

  `window.addEventListener("click", () => {`

    `console.log("You knocked?");`

  `});`

`</script>`

## Pointer Events
De volgende events kunnen gebruikt worden met een EventListener:

### **Mouse Clicks**
Indrukken van de muis knop. Meerdere events mogelijk: `mousedown`, `mouseup` en `click`. Bij twee clicks krijg je ook nog een `dblclick` event.

### **Mouse Motion**
Bij het bewegen van de muis wordt het `mousemove` event getriggered. Met dit event kan je de positie van de muis bijhouden. 

### **Touch Event**
Voor touchscreens zijn er extra events. `touchstart` bij aanraken, `touchmove` bij bewegen en `touchend` bij loslaten. 

### **Scroll Event**
Dit event wordt gebruikt bij het scrollen naar boven of naar beneden. `scroll`

### **Focus Event**
Wanneer een element focus krijgt triggered dit een `focus` event. Wanneer deze eraf gaat krijgt dit element een `blur` event. 

### **Load Event**
Wanneer een pagina klaar is met laden wordt er een `load` event getriggered. Deze komt pas na een `beforeunload` event die getriggered wordt bij het klikken van een link.