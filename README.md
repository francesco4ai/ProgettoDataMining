# Classificazione di fumatori e non fumatori a partire da parametri biometrici

**Italiano** | [English](README.en.md)

Progetto per il corso di **Data Mining** del Corso di Laurea Magistrale in **Ingegneria Informatica** dell'**Università della Calabria** (Dipartimento di Ingegneria Informatica, Modellistica, Elettronica e Sistemistica, DIMES), anno accademico 2021/2022.

**Autori:** Simone Amirato, Francesco De Luca

## Obiettivo del progetto

Il progetto applica l'intero processo di data mining a un dataset reale: analisi esplorativa e visualizzazione dei dati, pre-processing, costruzione di modelli di classificazione e valutazione delle loro prestazioni.

Il problema affrontato è la **classificazione binaria di fumatori e non fumatori** a partire dai risultati di un check-up sanitario (dati anagrafici, misure corporee ed esami del sangue, delle urine e del cavo orale). Vengono confrontati diversi classificatori, sia di base sia ensemble, ciascuno addestrato con i parametri di default e con iperparametri ottimizzati tramite grid search.

## Dataset

Il dataset è [Body signal of smoking](https://www.kaggle.com/datasets/kukuroo3/body-signal-of-smoking), pubblicato su Kaggle. Contiene i risultati del check-up sanitario di **55.692 persone**, raccolti e pubblicati dal governo coreano.

| Gruppo | Attributi |
|---|---|
| Anagrafica | `gender`, `age` (a step di 5 anni) |
| Misure corporee | `height(cm)`, `weight(kg)`, `waist(cm)`, `eyesight(left/right)`, `hearing(left/right)` |
| Pressione | `systolic`, `relaxation` (diastolica) |
| Esami del sangue | `fasting blood sugar`, `Cholesterol`, `triglyceride`, `HDL`, `LDL`, `hemoglobin`, `serum creatinine`, `AST`, `ALT`, `Gtp` |
| Altri esami | `Urine protein`, `oral`, `dental caries`, `tartar` |
| Classe | `smoking` (1 = fumatore, 0 = non fumatore) |

Ci sono 27 colonne in tutto, compreso l'indice `ID`. Non ci sono valori mancanti e le classi sono sbilanciate: circa il 63% delle persone non fuma e il 37% fuma.

### Come ottenere il dataset

Il dataset non è incluso nel repository e va scaricato da Kaggle (serve un account):

1. Scaricare il file `smoking.csv` dalla pagina [Body signal of smoking](https://www.kaggle.com/datasets/kukuroo3/body-signal-of-smoking).
2. Rinominarlo in `dataset.csv` e copiarlo nella cartella del progetto, accanto a `main.ipynb`.

In alternativa, con la [CLI di Kaggle](https://github.com/Kaggle/kaggle-api) già configurata:

```bash
kaggle datasets download -d kukuroo3/body-signal-of-smoking --unzip
```

e poi rinominare `smoking.csv` in `dataset.csv`.

## Contenuto del repository

| File | Descrizione |
|---|---|
| `main.ipynb` | Notebook con tutto il progetto: analisi, pre-processing, modelli e valutazione (con gli output già eseguiti) |
| `PresentazioneSmoking.pdf` | Presentazione del progetto |
| `requirements.txt` | Dipendenze Python necessarie per eseguire il notebook |

## Il notebook, passo per passo

1. **Analisi esplorativa e visualizzazione.** Si studiano la distribuzione delle classi, il ruolo del genere e dell'età, i valori del sangue tramite boxplot e pairplot, la salute del cavo orale e gli outlier.
2. **Correlazione e feature importance.** Si calcolano il coefficiente di Pearson tra ogni attributo e la classe e l'importanza degli attributi stimata da un Random Forest. Gli attributi più rilevanti sono genere, altezza, Gtp, emoglobina e trigliceridi.
3. **Pre-processing.**
   - Si eliminano `oral` (costante), `ID` e `gender`.
   - `tartar` viene codificato in 0/1.
   - Si rimuovono le 1720 tuple che risultano outlier (regola dell'IQR) in almeno 4 colonne.
4. **Train set e test set.** Lo split 80/20 è fatto con `StratifiedShuffleSplit`, stratificando su fasce di emoglobina. Viene confrontato con uno split casuale semplice.
5. **Bilanciamento delle classi.** Si applica l'over sampling con **SMOTE**, solo sul training set. Sono stati provati anche i class weight e l'under sampling, che hanno dato risultati peggiori.
6. **Scaling.** Si usa `StandardScaler`, addestrato sul training set e poi applicato al test set.
7. **Modelli.** Ogni modello viene addestrato con i parametri di default e, dove indicato, anche ottimizzato con `GridSearchCV` (metrica ottimizzata: precision):

   | Modello | Sigla | Grid search |
   |---|---|---|
   | Decision Tree | `Decision_tree` | sì |
   | K-Nearest Neighbors | `KNN` | sì |
   | SGD Classifier | `SGD` | sì |
   | Logistic Regression | `LogReg` | sì |
   | MLP | `MLP` | sì |
   | Bernoulli Naive Bayes | `BNB` | sì |
   | Random Forest | `RFC` | sì |
   | Gradient Boosting | `BC` | no |
   | Voting Classifier (hard voting tra Decision Tree, KNN e Logistic Regression) | `VC` | no |
   | AdaBoost | `ABC` | no |

   Nei risultati le versioni ottimizzate hanno il suffisso `_CV`.
8. **Valutazione.** Per training e test set si calcolano accuracy, balanced accuracy, precision, recall e F1 (più precision e recall pesate) e si confrontano i modelli con grafici a barre.

## Risultati

Metriche sul **test set**, ordinate per F1. La prima colonna riporta l'accuratezza sul training set, per evidenziare l'overfitting.

| Modello | Accuracy (train) | Accuracy | Balanced accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|---|
| RFC | 1.000 | **0.822** | **0.818** | **0.733** | 0.806 | **0.768** |
| RFC_CV | 0.980 | 0.805 | 0.798 | 0.716 | 0.773 | 0.743 |
| VC | 0.896 | 0.760 | 0.771 | 0.633 | **0.814** | 0.712 |
| Decision_tree | 1.000 | 0.777 | 0.762 | 0.692 | 0.704 | 0.698 |
| BC | 0.797 | 0.741 | 0.749 | 0.615 | 0.780 | 0.688 |
| MLP | 0.808 | 0.743 | 0.749 | 0.618 | 0.774 | 0.688 |
| MLP_CV | 0.818 | 0.738 | 0.740 | 0.616 | 0.749 | 0.676 |
| ABC | 0.768 | 0.721 | 0.733 | 0.590 | 0.778 | 0.671 |
| Decision_tree_CV | 0.972 | 0.766 | 0.742 | 0.690 | 0.652 | 0.671 |
| LogReg | 0.740 | 0.718 | 0.731 | 0.586 | 0.780 | 0.669 |
| LogReg_CV | 0.740 | 0.718 | 0.731 | 0.586 | 0.780 | 0.669 |
| SGD_CV | 0.736 | 0.717 | 0.727 | 0.586 | 0.766 | 0.664 |
| SGD | 0.741 | 0.703 | 0.724 | 0.567 | 0.800 | 0.663 |
| KNN | 0.845 | 0.714 | 0.725 | 0.583 | 0.766 | 0.662 |
| BNB | 0.702 | 0.694 | 0.696 | 0.565 | 0.705 | 0.627 |
| BNB_CV | 0.702 | 0.694 | 0.696 | 0.565 | 0.705 | 0.627 |
| KNN_CV | 0.878 | 0.723 | 0.705 | 0.618 | 0.635 | 0.626 |

In sintesi:

- Il modello migliore è il **Random Forest** con i parametri di default: accuracy 0.82 e F1 0.77 sul test set.
- I modelli basati su alberi vanno in overfitting sul training set (accuracy pari a 1), ma restano i più accurati sul test set. La grid search riduce l'overfitting solo in parte e non migliora le prestazioni sul test set.
- Quasi tutti i modelli hanno una recall migliore della precision: riconoscono la maggior parte dei fumatori, ma producono molti falsi positivi. Una causa è l'addestramento su dati bilanciati artificialmente con SMOTE, mentre nel test set i fumatori sono solo circa il 37%.

## Come eseguire il notebook

Serve Python 3.10–3.12 (il notebook è stato verificato con Python 3.12).

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
# scaricare il dataset come descritto in "Come ottenere il dataset"
jupyter notebook main.ipynb
```

Il notebook legge `dataset.csv` dalla propria cartella. L'esecuzione completa richiede circa 13 minuti su una CPU a 16 thread, soprattutto per le grid search. Tutti gli split, i campionamenti e i modelli usano `random_state=42`, quindi i risultati sono riproducibili.

I risultati riportati sopra sono stati ottenuti con il numpy distribuito da conda (basato su MKL). Con un'installazione da `pip` (numpy basato su OpenBLAS) le metriche possono differire di qualche millesimo, a causa di minime differenze numeriche che si propagano attraverso SMOTE; la classifica dei modelli resta sostanzialmente la stessa.

Le anteprime dei notebook di GitHub non mostrano i grafici interattivi di plotly: per vederli bisogna eseguire il notebook in locale.

## Revisione del progetto (dicembre 2026)

Il notebook e la presentazione sono stati rivisti dopo la consegna originale. Le modifiche principali:

- **Valutazione corretta sul test set stratificato.** In origine i modelli venivano valutati sul test set dello split casuale, usato solo per il confronto con lo split stratificato. Le sue righe si sovrapponevano in gran parte al training set, per cui le prestazioni dei modelli che memorizzano i dati risultavano gonfiate: Decision Tree e Random Forest avevano un'accuracy di circa 0.96–0.97, contro gli 0.78–0.82 reali. Ora tutti i modelli sono valutati su `strat_test_set`, mai visto in addestramento, e le conclusioni sono state riscritte di conseguenza.
- **Correzioni di bug:**
  - la sezione AdaBoost valutava per errore il Voting Classifier;
  - il report del modello SGD ottimizzato mostrava quello del modello di default;
  - i colori dei grafici di confronto non corrispondevano sempre ai modelli;
  - la feature importance usava un `RandomForestRegressor` (ora `RandomForestClassifier`) e includeva la colonna `ID`.
- **Compatibilità** con le versioni recenti di pandas, matplotlib, seaborn e scikit-learn.
- **Pulizia del codice:**
  - funzioni di supporto per la valutazione dei modelli e per i grafici, al posto del codice duplicato per ogni modello;
  - `random_state` impostato ovunque;
  - commenti nel codice e testi rivisti.
- **Presentazione:** refusi corretti, grafici e testi aggiornati con i nuovi risultati.

### Possibili sviluppi

- Applicare SMOTE dentro la cross-validation, con una `Pipeline` di imbalanced-learn, così da non sovrastimare le prestazioni in fase di grid search.
- Rivalutare l'esclusione di `gender`, che è l'attributo con la feature importance più alta.
- Ottimizzare gli iperparametri rispetto a una metrica più bilanciata, come F1 o balanced accuracy, invece della sola precision.
