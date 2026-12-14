# BizzeriaMeravigliosa 🍕

Applicazione web didattica per una pizzeria, realizzata in gruppo con **Git / GitHub** seguendo il **GitHub Flow**.

## Il progetto

Un unico file `index.html` contiene il menù, diviso in sezioni: **Pizze, Dolci, Bevande, Birre**.
Ogni sviluppatore ha lavorato su un branch dedicato; il PM ha revisionato e integrato i contributi su `main` tramite merge.

## Team e ruoli

| Ruolo | Compito | Branch |
|---|---|---|
| **PM** Tudorache | crea il repo, gestisce struttura HTML, CSS | `main` |
| **Sviluppatore A & B** Triolo & Cifala | Stile & Grafica CSS, Menu Pizze | `menuPizza` |
| **Sviluppatore C & D** Santiago & Casale | menù Dolci & Bevande | `menuDolci, menuBevande` |


## Struttura

```
index.html      # menù (file condiviso)
css/style.css   # stile del template
img/            # immagini dei piatti
```

## Comandi principali

```bash
git checkout -b menuPizza            # crea il branch
git add -A && git commit -m "..."    # salva le modifiche
git push origin menuPizza            # pubblica il branch
```

## Crediti

Immagini dei piatti da [Wikimedia Commons](https://commons.wikimedia.org) e Google Images
