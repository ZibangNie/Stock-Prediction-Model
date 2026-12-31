# Stock prediction notebooks

[Open the sample notebook](https://github.com/ZibangNie/Stock-Prediction-Model/blob/master/Stock-Prediction-Models-master/agent/2.moving-average-agent.ipynb) · [Browse all files](https://github.com/ZibangNie/Stock-Prediction-Model/tree/master/Stock-Prediction-Models-master) · [Local setup](#local-setup) · [Troubleshooting](#troubleshooting)

This repository preserves a copy of [huseinzol05’s Stock-Prediction-Models](https://github.com/huseinzol05/Stock-Prediction-Models). The collection includes **62 notebooks** covering time series, simulations and trading agents, along with sample CSVs and saved figures.

> [!IMPORTANT]
> The notebooks live on **`master`**, inside **`Stock-Prediction-Models-master/`**. The default `main` branch contains this guide and a license file. Use the links above to go directly to the archived code.

## Read one example

Open [2.moving-average-agent.ipynb](https://github.com/ZibangNie/Stock-Prediction-Model/blob/master/Stock-Prediction-Models-master/agent/2.moving-average-agent.ipynb) in GitHub to see the saved outputs without installing Python. The cell numbers below count from the top.

| Cells | What to inspect |
| --- | --- |
| 1–2 | The imports and the first rows of [GOOG-year.csv](https://github.com/ZibangNie/Stock-Prediction-Model/blob/master/Stock-Prediction-Models-master/dataset/GOOG-year.csv). The example uses the `Close` column. |
| 3 | A table of two rolling averages, a binary signal and its changes. With the included 252 rows, the windows span 6 and 12 observations. |
| 4–5 | A simulation function and its saved event log. |
| 6 | A stored plot of closing prices and event markers. |

> [!WARNING]
> The sample has two known issues. Cell 3 uses chained assignment that leaves the signal column at zero under pandas 3.0.1. Cell 4 records an extra marker at index zero on successful purchases. The saved chart illustrates the code and can disagree with the event log. Treat the outputs as historical examples only.

## Explore the collection

| Directory on `master` | Contents |
| --- | --- |
| [agent/](https://github.com/ZibangNie/Stock-Prediction-Model/tree/master/Stock-Prediction-Models-master/agent) | Notebook examples ranging from rolling averages to reinforcement learning. |
| [deep-learning/](https://github.com/ZibangNie/Stock-Prediction-Model/tree/master/Stock-Prediction-Models-master/deep-learning) | Sequence models including LSTM, GRU and attention examples. |
| [simulation/](https://github.com/ZibangNie/Stock-Prediction-Model/tree/master/Stock-Prediction-Models-master/simulation) | Monte Carlo notebooks exploring drift and volatility. |
| [dataset/](https://github.com/ZibangNie/Stock-Prediction-Model/tree/master/Stock-Prediction-Models-master/dataset) | The CSV inputs used across the collection. |

The [archived index](https://github.com/ZibangNie/Stock-Prediction-Model/blob/master/Stock-Prediction-Models-master/README.md) includes screenshots and links to additional examples. See the [license bundled with the collection](https://github.com/ZibangNie/Stock-Prediction-Model/blob/master/Stock-Prediction-Models-master/LICENSE) for attribution and reuse terms.

## Local setup

To browse the sample locally, start in a new directory with Git, Python 3 and a virtual environment available. Run these commands with the environment active.

```sh
git clone --branch master --single-branch https://github.com/ZibangNie/Stock-Prediction-Model.git
cd Stock-Prediction-Model/Stock-Prediction-Models-master/agent
python -m pip install jupyterlab numpy pandas matplotlib seaborn
python -m jupyterlab
```

Open `2.moving-average-agent.ipynb`. Keep the kernel’s working directory at `agent/` so `../dataset/GOOG-year.csv` resolves. You can inspect the saved cells without running them. The packages above cover this example. Other notebooks have their own imports, and the archive has no pinned environment.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Only `README.md` and `LICENSE` appear. | Select [master](https://github.com/ZibangNie/Stock-Prediction-Model/tree/master) in GitHub’s branch menu, then open `Stock-Prediction-Models-master/`. |
| GitHub cannot render the notebook. | Open the local copy in JupyterLab to view the stored tables and figure. |
| Cell 2 raises `FileNotFoundError`. | Run `from pathlib import Path` followed by `Path('../dataset/GOOG-year.csv').is_file()` in a scratch cell. Expect `True`. |
| Cell 3 warns about chained assignment. | In a working copy, replace the left side of the assignment with `signals.loc[signals.index[short_window:], 'signal']`. Leave the existing right side unchanged. This corrects the column write only. |
