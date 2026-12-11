# ocsw.it — Istruzioni per Claude Code

Sito di **OCSW — Oscar Costanzelli Software**, sviluppatore freelance (siti web, applicazioni web, software su misura).
Obiettivo del sito: presentare l'attività in modo professionale e portare contatti da imprese.

Slogan (dal biglietto da visita, da usare così):
- "Innovazione digitale per le imprese"
- "Soluzioni web e software progettate ad hoc"

Riferimento visivo: canvas di design "OCSW — Direzioni visive sito", pagina **Direzione 3**.
Quando un dettaglio non è specificato qui, segui il canvas.

---

## Stack

- **Astro** (ultima versione stabile), output statico. TypeScript.
- CSS scritto a mano con **custom properties** (`src/styles/tokens.css`) + CSS scoped nei componenti Astro. Niente Tailwind, niente librerie UI.
- JavaScript solo dove serve davvero (menu mobile, confronto prima/dopo, viewer 3D). Preferire `<script>` nei componenti o isole leggere.
- Immagini con `astro:assets` (`<Image />`), formati moderni, dimensioni esplicite.
- Niente WordPress, niente CMS per ora: i contenuti stanno in file Markdown/MDX con content collections (`src/content/`).
- Gestore pacchetti: npm.

Comandi:
- `npm run dev` — sviluppo
- `npm run build` — build di produzione
- `npm run preview` — anteprima della build

---

## Identità visiva: "Dual-Tone Architetturale"

L'idea: blocchi netti bianco/nero come pannelli architettonici, linee strutturali a vista, l'oro usato solo come accento (come il punto in "OCSW.").

### Colori (unici ammessi)

```css
--nero:        #0D0D0D;  /* fondo dei blocchi scuri, testo principale */
--bianco:      #FFFFFF;
--oro:         #CDA443;  /* SOLO accento */
--grigio-testo-chiaro: #4D4D4D;  /* testo secondario su bianco */
--grigio-testo-scuro:  #BFBFBF;  /* testo secondario su nero */
--linea-scura: #333333;  /* bordi interni ai blocchi neri */
--grigio-numeri-chiaro: #D9D9D9; /* numeri decorativi grandi su bianco */
--grigio-numeri-scuro:  #2B2B2B; /* numeri decorativi grandi su nero */
--placeholder: #F0F0F0;
```

Regole per l'oro:
- Su fondo nero: ammesso per etichette piccole, punto del logo, linea del cursore, quadratini.
- Su fondo bianco: SOLO elementi decorativi (punto del logo, quadratino 12×12, sottolineatura della voce di menu attiva). **Mai testo oro su bianco**: il contrasto non basta.
- Mai grandi campiture d'oro, tranne il pulsante "Contatti" attivo nella pagina Contatti.

### Tipografia

- Un solo font: **Poppins** (pesi 300, 400, 500, 600, 700, 800), self-hosted (`@fontsource/poppins` o file locali), fallback `"Helvetica Neue", sans-serif`.
- Titoli display: 700–800, interlinea 0.85–1.05, letter-spacing negativo (da -1px a -8px sui più grandi).
- Etichette: 11–13px, 600, MAIUSCOLO, letter-spacing 1.5–4px.
- Testo: 15–18px, interlinea 1.6–1.7; paragrafi introduttivi 18–22px peso 300.
- Dimensioni fluide con `clamp()`.

### Layout

- Pagine a tutta larghezza fatte di **blocchi**: righe divise 50/50 (o 33/66) con una metà nera e una bianca.
- Separatori: bordi da **1px solid var(--nero)**; dentro i blocchi neri `var(--linea-scura)`.
- Padding orizzontale dei blocchi: 40px (desktop), 20px (mobile).
- Griglie con `display: grid` e `repeat(auto-fit, minmax(…, 1fr))`; righe divise con `flex-wrap: wrap`.
- **Angoli vivi ovunque**: `border-radius: 0`. Niente ombre.
- Pulsanti: rettangolari, altezza minima 56px (44px nella nav), testo 14px 600 maiuscolo. Primario nero pieno, secondario con bordo.
- Mobile (fino a ~768px): i blocchi divisi si impilano (nero sopra, bianco sotto), i pulsanti vanno a tutta larghezza.

### Anti-pattern (da NON fare)

- Gradienti, glassmorphism, ombre, card arrotondate, card dentro card.
- Font Inter, Roboto, Arial, o un secondo font.
- Emoji, icone decorative a caso, illustrazioni generiche, foto stock.
- Colori fuori palette (niente viola, blu, ecc.).
- Testo grigio chiaro su fondi colorati, testo oro su bianco.
- **Niente numerazioni decorative** (01, 02, 03, P1…, numeri grandi grigi): sembrano generate da un'IA. Per scandire elementi usare il quadratino oro 12×12. Restano solo i numeri che sono contenuto (404, "3D").
- Animazioni decorative fini a se stesse (rimbalzi, parallax, effetti continui). Vedi "Movimento" sotto.

### Movimento (deciso il 13/10/2026)

- **Un solo momento forte**: all'apertura della Home, nell'hero il pannello nero scorre, le lettere di "OC / SW" si compongono, il punto oro arriva per ultimo (~1 s, una volta).
- **Durante lo scroll**: le linee strutturali si disegnano, i contenuti salgono di poco in sequenza, i numeri grandi si alzano in posizione. Easing esponenziale in uscita, 500–900ms.
- Solo transform, opacity e clip-path. Niente librerie: CSS + poche righe di JS (`data-rivela`, `data-linea`).
- Lo stato di partenza è il sito completo: le animazioni partono solo se il JS gira (classe `anima` su `<html>`) e **mai** con `prefers-reduced-motion`.
- Micro-interazioni (hover, focus) restano transizioni brevi 150–250ms.

---

## Struttura del sito

```
/                    Home
/servizi/[slug]      Siti web · Applicazioni web · Software su misura
/progetti/carandina  Caso studio Carandina
/laboratorio/[slug]  Demo e progetti personali (vedi regole sotto)
/contatti            Contatti con form
/privacy             Informativa privacy
/en/...              Versione inglese: /en, /en/services/[slug], /en/projects/carandina, /en/contact, /en/privacy
```

### Home (in ordine)
1. Header: blocco nero con "OCSW." a sinistra, nav a destra (Servizi, Metodo, Progetti, Laboratorio, Contatti).
2. Hero divisa: a sinistra blocco nero con "OC / SW." gigante (800) ed etichetta "OSCAR COSTANZELLI SOFTWARE" in oro; a destra H1 "Innovazione digitale per le imprese." + paragrafo + due pulsanti.
3. Servizi: tre colonne alternate bianco/nero/bianco, ognuna con quadratino oro, titolo, testo e link.
4. Metodo: titolo a sinistra, griglia 2×2 a destra (Analisi, Progetto, Sviluppo, Supporto), ognuna con quadratino oro.
5. Progetti (blocco nero): card Carandina + card bianca "Il prossimo potrebbe essere il tuo." verso i contatti.
6. Laboratorio: tre card con etichette DEMO / PERSONALE (mostrare solo quelle pubblicate, vedi regole).
7. Contatti: metà bianca con titolo "Costruiamo qualcosa di solido." + pulsante; metà nera con i dati.
8. Footer.

### Pagina servizio
Breadcrumb · hero divisa: a sinistra (nero) l'elenco dei tre servizi con quello corrente evidenziato, a destra titolo · "Cosa realizzo" (griglia 4) · FAQ · navigazione servizio precedente/successivo.

### Caso studio Carandina
Hero nera con nome e righe meta (settore, ambito, piattaforma, link) · **confronto prima/dopo** con cursore (le due homepage sovrapposte, `clip-path`, comandato da un `<input type="range">` accessibile) · i tre interventi (visualizzatore 3D .glb in evidenza su nero, restyling, catalogo e schede PDF) · galleria · invito al contatto.

### Pagina Laboratorio (modello)
Tag DEMO/PERSONALE · titolo · riga ben visibile "Progetto dimostrativo: azienda, prodotti e dati sono di esempio." · "Prova la demo" · problema / approccio / cosa dimostra · funzionalità · tecnologie · invito al contatto.

### Contatti
Metà nera con titolo e dati; metà bianca con form (tipo di progetto a pulsanti, nome, azienda, email, telefono, messaggio, consenso privacy). Sotto: "cosa succede dopo" in tre passi.

### Pagina di zona (/siti-web-ferrara-bologna-modena, /en/web-developer-ferrara-bologna-modena)
Pagina per le ricerche locali ("siti web / app / software" + Ferrara, Bologna, Modena). La home e il resto del sito restano generali e non nominano le città nel testo visibile: la zona sta solo in questa pagina (linkata dal footer e dalla sitemap), nella meta description della home e nei dati strutturati (areaServed). Mai testo nascosto ai visitatori: Google lo considera spam.

---

## Regole sui contenuti (importanti)

- **Mai inventare** progetti, clienti, numeri, recensioni, loghi di clienti o risultati. Se un dato manca, usa un segnaposto tra parentesi quadre, es. `[TEMPI DI RISPOSTA]`, e segnalalo.
- Progetti cliente pubblicabili:
  - **Carandina** (carandina.it): caso studio completo (sito, catalogo, 3D).
  - **Ripamonti** (Ripamonti Dr. Gianni Srl, Ornavasso): **solo** il modello 3D dell'Eagle 1025 preparato per il web. Il sito di Ripamonti NON è un lavoro OCSW: dirlo sempre. Niente logo. Permesso del cliente confermato da Oscar (novembre 2026).
- Le demo del Laboratorio devono essere sempre etichettate come demo/progetti personali, con dati di esempio. Una card del Laboratorio si pubblica solo quando la demo funziona davvero.
- Non pubblicare dati interni dei clienti o informazioni che possano metterli in difficoltà.
- Lingue: **italiano** (principale, URL senza prefisso) e **inglese** (`/en/...`). Ogni testo esiste in entrambe; i componenti leggono la lingua dall'URL (`src/i18n.ts`) e hanno un oggetto `t = { it, en }`. Le pagine servizio stanno in `src/content/servizi/it|en/`. Una pagina nuova va aggiunta in `percorsi` (i18n.ts) con i due URL.
- Tono professionale, diretto, senza superlativi, in entrambe le lingue.

Dati di contatto (pubblici):
- Oscar Costanzelli — Sviluppatore software, laureato in Ingegneria Informatica
  (senza abilitazione da esame di Stato: mai scrivere "Ingegnere", "Ing." o "ingegnere informatico" come titolo)
- Tel +39 347 310 8273
- Email di contatto: oscarcostanzelli@gmail.com (canale preferito per i contatti)
- PEC oscar.costanzelli@pec.it (solo uso amministrativo: non mostrarla come canale di contatto)
- P.IVA 02210020380
- ocsw.it

---

## Qualità

- Accessibilità: HTML semantico, un solo H1 per pagina, `<button>` e `<a>` veri, label sui campi, focus visibile, contrasto testo ≥ 4.5:1, target ≥ 44px, `aria-label` sui pulsanti solo icona.
- Responsive: verifica sempre a **390px** e **1440px** di larghezza.
- Performance: niente librerie pesanti; il viewer 3D (se usato) si carica solo quando entra nello schermo.
- SEO: `lang="it"`, title e meta description per pagina, Open Graph, sitemap.

## Modo di lavorare

- Una sezione o pagina alla volta. Prima di dichiararla finita: avvia il dev server, controllala nell'anteprima a 390px e 1440px e passa `/critique` (Impeccable).
- Usa le skill di Impeccable per le decisioni di design; in caso di conflitto prevalgono le regole di questo file.
- Commit piccoli e descrittivi, in italiano.
- Se una richiesta va contro queste regole, segnalalo prima di procedere.
