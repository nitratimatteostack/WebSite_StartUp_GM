# Sito web

Sito web one-page moderno e responsive, realizzato in HTML, CSS e JavaScript puri: nessun framework, nessuna dipendenza, nessuna build. Pensato per essere pubblicato direttamente con GitHub Pages.

Lo stile si basa su una palette blu notte ed elettrico (Midnight, Electric Blue, Ice, White) e sulla coppia tipografica Manrope + Inter, con i font inclusi nel progetto. Include header fisso con menu mobile, sezioni servizi, chi siamo, numeri animati, testimonianze e contatti con form, animazioni leggere allo scroll e supporto per chi preferisce ridurre il movimento.

> **EN** — A modern, responsive one-page website built with plain HTML, CSS and JavaScript. No frameworks, no dependencies, no build step: ready to deploy on GitHub Pages.

## Caratteristiche

- Design responsive (desktop, tablet, mobile) con menu a scomparsa
- Palette e misure centralizzate in variabili CSS, facili da modificare
- Font Inter e Manrope ospitati localmente, senza servizi esterni
- Animazioni allo scroll e contatori animati, disattivati con "riduci movimento"
- Form contatti pronto per Formspree
- Markup accessibile: navigazione da tastiera, focus visibile, attributi ARIA

## Struttura

```
index.html            → la pagina (tutti i testi sono qui)
css/style.css         → lo stile (colori e font in alto, nelle variabili :root)
js/main.js            → menu mobile, animazioni, contatori, form
assets/fonts/         → Inter (testo) e Manrope (titoli)
assets/img/           → immagini e favicon
.nojekyll             → serve a GitHub Pages
```

## Palette

| Nome          | Colore    |
|---------------|-----------|
| Midnight      | `#10243B` |
| Electric Blue | `#315CFF` |
| Ice           | `#E9EDF5` |
| White         | `#FFFFFF` |

Per cambiarli, modifica le variabili all'inizio di `css/style.css`.

## Come aggiungere i contenuti

- **Testi**: cerca in `index.html` i testi segnaposto ("Titolo…", "Servizio uno", "Nome Cognome"…) e sostituiscili.
- **Logo**: cambia la lettera `N` e la parola `Nome` nell'header e nel footer, oppure metti un `<img src="assets/img/logo.svg">`.
- **Immagini**: metti i file in `assets/img/` e sostituisci i riquadri "Immagine" con `<img src="assets/img/nome.jpg" alt="descrizione">` (i commenti nel codice indicano dove).
- **Numeri**: nella sezione "In numeri" cambia l'attributo `data-count` (numero finale) e la label.
- **Titolo e descrizione Google**: nel `<head>` di `index.html`.

## Pubblicare su GitHub Pages

1. Crea una nuova repository su GitHub e carica tutti i file (il contenuto di questa cartella, non la cartella stessa).
2. Vai su **Settings → Pages**.
3. In **Source** scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`, e salva.
4. Dopo un minuto il sito è online su `https://TUONOME.github.io/NOME-REPO/`.

Da terminale:

```bash
git init
git add .
git commit -m "Primo commit"
git branch -M main
git remote add origin https://github.com/TUONOME/NOME-REPO.git
git push -u origin main
```

## Far funzionare il form contatti

GitHub Pages non ha un server, quindi il form da solo non invia email. Soluzione gratuita:

1. Registrati su [formspree.io](https://formspree.io) e crea un form.
2. In `index.html` cambia `action="#"` in `action="https://formspree.io/f/TUO_ID"`.

Il JavaScript invia già i dati e mostra il messaggio di conferma.

## Font

Inter e Manrope sono rilasciati con licenza SIL Open Font License, quindi si possono includere nel sito.
