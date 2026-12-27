<p align="center"><img src="docs/images/banner.jpg" alt="Deep Rock Galactic Save Lab: modifica il tuo salvataggio Steam, direttamente nel browser"></p>

<p align="center">
  <img src="https://img.shields.io/badge/piattaforma-browser-ffab00" alt="Piattaforma: browser">
  <img src="https://img.shields.io/badge/salvataggi-Steam-2b2d31" alt="Salvataggi Steam">
  <img src="https://img.shields.io/badge/fino%20alla-Stagione%2007-2b2d31" alt="Fino alla Stagione 07">
  <img src="https://img.shields.io/badge/lingue-6-2b2d31" alt="6 lingue">
  <img src="https://img.shields.io/badge/licenza-GPL--3.0-2b2d31" alt="Licenza GPL-3.0">
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Italiano</b><br>
  <a href="#cosa-fa">Cosa fa</a> ·
  <a href="#come-si-usa">Come si usa</a> ·
  <a href="#domande-e-risposte">Domande</a> ·
  <a href="#per-chi-sviluppa">Sviluppo</a> ·
  <a href="#riconoscimenti">Riconoscimenti</a>
</p>

<p align="center">
  <a href="https://dsc.gg/chillinroom"><img src="https://img.shields.io/badge/Discord-Chillin%27%20Room-5865F2" alt="Discord: Chillin' Room"></a>
  <a href="https://ko-fi.com/francy02"><img src="https://img.shields.io/badge/Sostienimi%20su%20Ko--fi-72a4f2" alt="Sostienimi su Ko-fi"></a>
</p>

**Deep Rock Galactic Save Lab è un editor gratuito dei salvataggi di Deep Rock Galactic per
Steam**, fino alla **Stagione 07: Contingency Protocol**. Funziona nel browser: niente da
installare, e il salvataggio non lascia mai il tuo dispositivo.

**[Apri Save Lab](https://francy02.github.io/DeepRockGalacticSaveLab/it/)**

> [!WARNING]
> **Tieni una copia del salvataggio originale** prima di sostituirlo. Chiudi prima il gioco,
> così non riscrive il file modificato.

## Immagini

| Risorse | Una pagina per ogni nano |
|:---:|:---:|
| ![Crediti, minerali e ingredienti](docs/images/resources.png) | ![Livello, promozione e armi del Driller](docs/images/dwarf.png) |

## Cosa fa

- **Risorse.** Crediti, minerali, ingredienti per la birra e tutto ciò che serve per forgiare.
- **Nani.** Ognuno ha la sua pagina: livello, promozione, armi, granate, strumenti, aspetto e
  statistiche.
- **Armi.** Compra armi, granate e potenziamenti, e alza il loro livello di manutenzione.
- **Overclock.** Aggiungi gli schemi, poi forgiali nel gioco.
- **Collezione.** Cosmetici, pose di vittoria, parti del piccone e bevande dell'Abyss Bar.
- **Profilo.** Performance Pass, partite e ore giocate, classifica di Jetty Boots.
- **Vedi tutto prima di salvare.** Rivedi le modifiche, poi scarica una copia modificata.
- **Parla la tua lingua.** [Italiano](https://francy02.github.io/DeepRockGalacticSaveLab/it/),
  inglese, [tedesco](https://francy02.github.io/DeepRockGalacticSaveLab/de/),
  [francese](https://francy02.github.io/DeepRockGalacticSaveLab/fr/),
  [spagnolo](https://francy02.github.io/DeepRockGalacticSaveLab/es/) e
  [portoghese brasiliano](https://francy02.github.io/DeepRockGalacticSaveLab/pt-br/). I nomi
  di oggetti, cosmetici e statistiche restano in inglese.

## Come si usa

1. Da Steam apri la cartella di installazione del gioco e vai in `FSD/Saved/SaveGames`.
2. Copia in un posto sicuro il file che finisce con `_Player.sav`.
3. Apri [Save Lab](https://francy02.github.io/DeepRockGalacticSaveLab/it/) e trascina il
   file sulla pagina.
4. Cambia quello che vuoi, poi scegli **Rivedi e scarica**.
5. Con il gioco chiuso, metti il file nuovo al posto del vecchio, con lo stesso nome.

## Domande e risposte

<details>
<summary><b>Il mio salvataggio viene caricato da qualche parte?</b></summary>

No. La pagina lo legge e lo modifica sul tuo dispositivo.
</details>

<details>
<summary><b>Posso sbloccare i DLC a pagamento?</b></summary>

No. Gli oggetti dei DLC a pagamento non vengono mai proposti.
</details>

<details>
<summary><b>Perché non posso aggiungere gli overclock?</b></summary>

Prima forgia almeno uno schema nel gioco: fino ad allora il salvataggio non ha un inventario a
cui aggiungerli.
</details>

<details>
<summary><b>Funziona con i salvataggi Xbox o Game Pass?</b></summary>

È fatto per i file `.sav` della versione Steam.
</details>

<details>
<summary><b>Qualcosa è andato storto. Che faccio?</b></summary>

Rimetti al suo posto la copia del salvataggio originale. Poi apri una
[segnalazione](../../issues) con il messaggio che vedi, il tuo browser e la stagione del gioco.
</details>

## Per chi sviluppa

<details>
<summary><b>Compilarlo</b></summary>

Con Node.js 22 o successivo:

```bash
node tools/build_web.mjs dist/web
```

Per provarlo apri `dist/web` con un qualsiasi server HTTP locale. Il
[flusso di GitHub Pages](.github/workflows/pages.yml) compila, prova e pubblica ogni modifica a
`main`.
</details>

<details>
<summary><b>Eseguire i test</b></summary>

```bash
node --test tests/*.test.mjs
```
</details>

<details>
<summary><b>Aggiornare il catalogo del gioco</b></summary>

I dati sono in [game_data.json](game_data.json). [tools/README.md](tools/README.md) spiega, in
inglese, come aggiornarli da una copia installata del gioco.
</details>

## Riconoscimenti

- Il formato dei salvataggi e il catalogo partono dal
  [DRG Save Editor di AnthonyMichaelTDM](https://github.com/AnthonyMichaelTDM/DRG-Save-Editor), dal
  [progetto originale di robertnunn](https://github.com/robertnunn/DRG-Save-Editor) e dal
  [lavoro di Xeltra233 sulla Stagione 07](https://github.com/AnthonyMichaelTDM/DRG-Save-Editor/pull/124).
- Il [DRG Editor di MrMarble](https://github.com/MrMarble/drg-editor) ha ispirato l'uso nel
  browser. Le immagini del gioco in [web/img](web/img) sono ridimensionate dalle sue.
- Colori e caratteri si ispirano al
  [sito ufficiale del gioco](https://www.deeprockgalactic.com/). [Raleway](web/raleway-OFL.txt),
  [Abel](web/abel-OFL.txt) e [Barlow Condensed](web/barlow-condensed-OFL.txt), che sostituisce il
  Rift Soft dei titoli del sito, usato lì su licenza, hanno la SIL Open Font License.
- L'[icona di GitHub](https://fontawesome.com/icons/github?f=brands&s=solid) è di Font Awesome Free,
  di Fonticons, Inc., con licenza [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Le icone
  del piccone e del salvataggio sono state disegnate per questo progetto.

## Comunità e sostegno

- **[Chillin' Room](https://dsc.gg/chillinroom)** è il mio server Discord: passa a salutare.
- Save Lab è gratis. Se ti piace, puoi [sostenermi su Ko-fi](https://ko-fi.com/francy02): non sblocca niente, ma
  aiuta.

## Note legali

- Save Lab è un progetto indipendente, **non affiliato a Ghost Ship Games**.
- Le immagini di risorse, classi, promozioni, forgia, equipaggiamento e statistiche sono opere di
  Deep Rock Galactic © Ghost Ship Games.

### Licenza

Save Lab è curato da [Francy02](https://github.com/Francy02). È software libero con la
[GNU General Public License, versione 3](LICENSE): puoi usarlo, modificarlo e condividerlo. Se
condividi una tua versione, condividi anche il suo codice sorgente, con la stessa licenza.
