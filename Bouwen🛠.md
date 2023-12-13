## eventListeners
Ik heb 10 verschillende eventListeners gebruikt, namelijk:
1. click
2. mousemove
3. mouseleave
4. mouseenter
5. mouseover
6. dblclick
7. focus
8. blur
9. wheel
10. keypress

Ik zal een voorbeeld laten zien van de laatste en dat is keypress:
De HTML:
```html
      <a href="#frontend">Frontend</a>
```

De JS:
```js
let interface = document.querySelector('a:nth-of-type(10)');
interface.addEventListener("keypress", function() {
  interface.innerHTML = "toetsie";
```
Hij pakt de 10e van de <a> element door middel van: document.querySelector('a:nth-of-type(10)')

Ik maakte als eerst een variabele aan daarvan zodat ik het later in een functie kon gebruiken. Daarna heb ik een addEventListener aan toegevoegd in dit geval keypress dit zorgt ervoor dat als je op een toets drukt dat de interface knop zijn tekst verandert naar "toetsie".