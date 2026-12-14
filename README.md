# BizzeriaMeravigliosa 🍕

Applicazione web didattica per una pizzeria, realizzata in gruppo con **Git / GitHub** seguendo il **GitHub Flow**.

## Il progetto

Un unico file `index.html` contiene il menù, diviso in sezioni: **Pizze, Dolci, Bevande, Birre**.
Ogni sviluppatore ha lavorato su un branch dedicato; il PM ha revisionato e integrato i contributi su `main` tramite merge.

## Team e ruoli

| Ruolo | Compito | Branch |
|---|---|---|
| **PM** | crea il repo, gestisce merge e versione pubblicabile | `main` |
| **Sviluppatore A** | menù Pizze | `menuPizza` |
| **Sviluppatore B** | menù Dolci | `menuDolci` |
| **Sviluppatore C** | menù Bevande | `menuBibite` |

## Flusso di lavoro (GitHub Flow)

1. `main` è sempre pubblicabile (*deployable*).
2. Ogni sviluppatore lavora su un **branch descrittivo**.
3. Push frequente sul proprio branch.
4. **Pull Request** per la revisione del PM, che esegue il merge.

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

Immagini dei piatti da [Wikimedia Commons](https://commons.wikimedia.org) (licenze CC0 / Public domain / CC BY).
