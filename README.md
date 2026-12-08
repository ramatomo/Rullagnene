# Rullagnene

Raccolta di ritmi di batteria e percussioni:
https://ramatomo.github.io/Rullagnene/

## Come funziona

- `index.html` definisce la struttura e lo stile della pagina. Legge
  `canzoni.js` e crea automaticamente l'indice, le canzoni e i loro ritmi.
- `canzoni.js` contiene tutte le canzoni, nell'ordine in cui appaiono
  nell'indice e nella pagina. Ogni canzone contiene uno o più ritmi e può
  avere una nota in fondo.
- Gli spartiti e i player sono creati dalla libreria GrooveScribe pubblicata
  su `ramatomo.github.io/GrooveScribe`, condivisa nella pagina anziché
  incorporare un iframe separato per ogni ritmo.

## Come modificare il contenuto

1. Su GitHub apri `canzoni.js` e premi l'icona della matita.
2. Cerca la canzone da modificare oppure aggiungine una nuova nell'elenco.
3. Premi **Commit changes** per salvare. GitHub Pages pubblicherà la modifica,
   di solito dopo qualche minuto.

Mantieni le parentesi e le virgole degli esempi. Il testo va tra virgolette:
per un apostrofo usa, per esempio, `"Nota sull'inizio"`. Le note sono testo
semplice, non HTML. Un errore nella sintassi JavaScript può impedire il
caricamento dell'intero elenco.

## Aggiungere o modificare una canzone

Ogni voce ha un titolo, una lista di ritmi e una nota finale facoltativa.
Per aggiungere una canzone inserisci una voce prima della parentesi `];`
che chiude l'elenco. Per esempio:

```js
['Nuova canzone', [
  ['Figura 1', '?TimeSig=4/4&Div=16&Tempo=75&Measures=1&H=|----------------|&S=|ggOgggOgggOgggOg|&K=|----------------|',
    { prima: 'Nota sopra il ritmo', dopo: 'Nota sotto il ritmo' }],
  ['Figura 2', '?TimeSig=4/4&Div=16&Tempo=120&Measures=1&H=|----------------|&S=|ggOgggOgggOOggOO|&K=|----------------|'],
], { notapiedepagina: 'Nota in fondo alla canzone' }],
```

I ritmi nell'esempio sono dimostrativi: sostituiscili con quelli desiderati.
Per modificare una canzone esistente, cambia il titolo o le sue voci di ritmo.
Per eliminarla, rimuovi l'intera voce, dalla parentesi `[` che precede il
titolo fino alla parentesi `]` e alla virgola che la chiudono.

L'indice segue automaticamente l'ordine del file. I link alle canzoni derivano
dal titolo: cambiando un titolo, un eventuale link diretto precedente potrebbe
non funzionare più. Usa titoli distinti.

## Aggiungere o modificare un ritmo

Ogni ritmo è una voce nell'elenco della sua canzone:

```js
['Figura 1', '?TimeSig=4/4&Div=16&Tempo=75&Measures=1&H=|----------------|&S=|ggOgggOgggOgggOg|&K=|----------------|'],
```

Il primo testo è il nome mostrato sopra lo spartito. Il secondo contiene i
parametri GrooveScribe. Per aggiungere un ritmo, aggiungi una voce alla lista
della canzone; per modificarlo, sostituisci i suoi parametri mantenendo le
virgolette e la virgola finale.

Se parti da un iframe, copia dal suo `src` la parte che va da `?` fino alla
fine dell'indirizzo, senza le virgolette HTML. Rimuovi i parametri `Title` e
`Comments` e le rispettive `&`, perché il titolo della canzone e il nome della
figura sono già mostrati dalla pagina. Conserva gli altri parametri, inclusi
eventuali `Stickings` o `MetronomeFreq`. Non copiare l'indirizzo del sito né
il tag `<iframe>`.

## Aggiungere o modificare note

- **Nota sotto il titolo:** usa il campo `{ notaSottoTitolo: 'Testo' }` dopo
  la lista dei ritmi. Appare in piccolo tra il titolo della canzone e il primo
  ritmo.
- **Nota della canzone:** scrivi il testo tra le virgolette del campo
  `{ notapiedepagina: '' }` dopo la lista dei ritmi. Appare in piccolo sotto tutti i
  ritmi; se è vuota non viene mostrata. Africhella contiene già un esempio.
- **Nota di un ritmo:** aggiungi `{ prima: 'Testo', dopo: 'Testo' }` dopo
  i parametri di quel ritmo. Puoi usare solo `prima`, solo `dopo` oppure
  entrambi: appaiono rispettivamente sopra e sotto lo spartito.

Per modificare o togliere una nota, cambia o rimuovi il relativo campo,
lasciando intatti parentesi e separatori delle altre voci.
