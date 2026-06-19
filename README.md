# Esercizio
Rendi visibile un testo nascosto dopo alcuni secondi dal caricamento.

## Codifica
```js
const hiddenText = document.querySelector("p")

setInterval(() => {
    hiddenText.style.visibility = "visible";


}, 900);

```