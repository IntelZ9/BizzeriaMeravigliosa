# BizzeriaMeravigliosa

Progetto didattico di sviluppo collaborativo con **Git / GitHub**.

Applicazione web per una pizzeria: un unico file `index.html` contiene tre sezioni
(Pizze, Dolci, Bevande) che verranno completate in condivisione dagli sviluppatori.

## Ruoli e compiti

Ogni sviluppatore deve aggiungere **due portate** nel proprio menù:

- **Sviluppatore A** → menù **Pizze**
- **Sviluppatore B** → menù **Dolci**
- **Sviluppatore C** → menù **Bevande**

## Regole del GitHub Flow

1. `main` (o `master`) è sempre pubblicabile (*deployable*).
2. Ogni sviluppatore lavora su un **branch descrittivo** (`menuPizza`, `menuDolci`, `menuBibite`).
3. Push frequente sul proprio branch (*push to named branches constantly*).
4. Aprire una **Pull Request** quando il lavoro è pronto per la revisione del PM.

Il PM revisiona, richiede eventuali correzioni e infine esegue il **merge** su `main`.

## Struttura del progetto

```
BizzeriaMeravigliosa/
├── index.html      # file condiviso: contiene i 3 <div> da completare
├── css/
│   └── style.css   # stile del template
├── img/            # immagini dei piatti (da aggiungere)
└── README.md
```

## Come lavorare (per gli sviluppatori)

```bash
# 1. clonare / allinearsi
git clone <url-del-repository>
cd BizzeriaMeravigliosa

# 2. configurare l'identità
git config user.name  "Nome Cognome"
git config user.email "email@esempio.it"

# 3. creare il proprio branch descrittivo
git checkout -b menuPizza     # A
git checkout -b menuDolci     # B
git checkout -b menuBibite    # C

# 4. lavorare, poi
git add -A
git commit -m "svi-A: aggiunto 1° item menu pizze"
git push origin menuPizza

# 5. aprire una Pull Request verso main
```
