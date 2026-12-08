# Rullagnene
Raccolta di ritmi di batteria e percussioni.

## Aggiungere note

Apri `canzoni.js` su GitHub e premi la matita per modificarlo. Cerca la
canzone: ogni voce contiene il titolo, l'elenco dei ritmi e, facoltativamente,
una nota alla fine della canzone. Ogni ritmo contiene il suo nome, i parametri
musicali e, facoltativamente, le note da mostrare prima o dopo lo spartito.

Per esempio, per aggiungere una nota a Bindindo e due note alla sua figura,
lascia invariati i parametri musicali e aggiungi i campi mostrati qui:

```js
['Bindindo', [
  ['Figura 1', '?TimeSig=4/4&Div=16&Tempo=75&Measures=1&H=|----------------|&S=|ggOgggOgggOgggOg|&K=|----------------|',
    { prima: 'Nota sopra il ritmo', dopo: 'Nota sotto il ritmo' }],
], { nota: 'Nota in fondo alla canzone' }],
```

Puoi usare solo `prima`, solo `dopo`, entrambi oppure nessuno. La `nota`
della canzone viene mostrata in caratteri piccoli, dopo tutti i ritmi. Scrivi
il testo tra virgolette: se contiene un apostrofo, usa le virgolette doppie
(ad esempio `"Nota sull'inizio"`). Salva la modifica con **Commit changes**:
GitHub Pages aggiornerà la pagina dopo la pubblicazione.
