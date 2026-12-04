# Credit Risk Modelling

[![CI](https://github.com/FelixSchramm/credit-risk-modelling/actions/workflows/ci.yml/badge.svg)](https://github.com/FelixSchramm/credit-risk-modelling/actions/workflows/ci.yml)

<!-- APP_URL: add the Streamlit Community Cloud link here after deployment (#38) -->

The recruiter dashboard (English and German) shows the models in use. The
applicant calculator, as screenshots for the case that the hosted app is asleep:

| English | Deutsch |
| --- | --- |
| ![Applicant calculator, English](docs/images/calculator_en.png) | ![Antragsteller-Rechner, Deutsch](docs/images/calculator_de.png) |

A probability-of-default (PD) model on the historical LendingClub dataset
(2007-2018Q4). The task is to estimate, at the moment of application, how likely
a loan is to end as "Charged Off" — the question a credit risk function answers
before the money leaves the bank.

## Dataset

LendingClub accepted loan data, ~2.2 million records with 151 columns covering
borrower attributes, loan characteristics and repayment outcomes.

- **Source:** [LendingClub accepted loans (2007-2018Q4) on Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club)
- **Target:** `loan_status`, reduced to a binary outcome — `0` = Fully Paid,
  `1` = Charged Off. Loans that are still running are excluded: their outcome is
  not yet known, and labelling them as non-defaults would be wrong.
- **Window:** the analysis is restricted to loans issued 2015-2018. LendingClub's
  volume grew by orders of magnitude over the full history and its lending
  standards changed with it, so a recent, homogeneous window is closer to the
  population a scorecard would actually be applied to.

The raw CSV is ~1.6 GB and is **not** part of this repository (see
`.gitignore`); it has to be downloaded separately, see "How to run".

## How to run

**1. Get the data.** Download the dataset from the Kaggle link above and place
`accepted_2007_to_2018Q4.csv` in `02_data/raw/`. Nothing else needs to be put
there — the notebook does all cleaning in memory.

**2. Set up the environment.** Python 3.11 or newer is required — the pinned
`pandas`, `numpy`, `scikit-learn`, `scipy`, `matplotlib` and `shap` releases all
declare `requires-python >= 3.11`. `requirements.txt` pins exact versions that
were resolved and run together, so the install reproduces a known-good
environment rather than whatever is current on PyPI. If you deviate from the
pins: `src/train.py` uses `StandardScaler.set_output`, which needs scikit-learn
1.2 or newer.

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

**3. Run the notebook**, top to bottom ("Restart & Run All"):

```bash
jupyter notebook 01_notebooks/prediction.ipynb
```

Non-interactively, writing the outputs back into the notebook:

```bash
jupyter nbconvert --to notebook --execute --inplace 01_notebooks/prediction.ipynb
```

A full run takes a few minutes and a fair amount of memory, mostly for loading
the raw CSV. For a quick pass, the loading cell documents how to read only a
sample via `nrows`. The run writes one artefact, the fitted model, to
`04_models/random_forest.joblib` (untracked).

The notebook imports the pipeline from `src/`, so it has to be run from within
the repository — the import cell puts the project root on `sys.path` relative to
`01_notebooks/`.

**4. Run the tests** (optional, and independent of the dataset — they work on
small synthetic frames):

```bash
pytest
```

`pytest.ini` points at `tests/` and puts the repository root on the import
path, so the command works from the root without further arguments.

**5. Build the model bundle** (for the dashboard). The script runs the cleaning
of the notebook, trains forest and WOE scorecard, calibrates both and writes
everything the dashboard needs to one file. Run the smoke test on the first
100,000 rows first (about a minute), the full run afterwards (4.3 minutes
measured; the memory need was not measured):

```bash
python scripts/build_bundle.py --data 02_data/raw/accepted_2007_to_2018Q4.csv --nrows 100000
python scripts/build_bundle.py --data 02_data/raw/accepted_2007_to_2018Q4.csv
```

The bundle goes to `04_models/bundle.joblib`, which is tracked in the repo
(the rest of `04_models/` is in `.gitignore`); change the target with `--out`.
It holds a depth-limited "deployment forest" (`--max-depth`, default 10, and
`--min-samples-leaf`, default 100) so that the file stays small. The script also trains the unlimited forest and prints ROC
AUC, Gini and KS of both forests and the scorecard, the number of training and
test rows, the bundle size and the TreeSHAP time for one row, so the depth
limit can be judged from measured numbers.

**6. Start the dashboard** (needs the bundle from step 5; set `BUNDLE_PATH` to
use a bundle at another location):

```bash
streamlit run streamlit_app.py
```

## Repository layout

```
credit-risk-modelling/
│
├── README.md
├── LICENSE
├── requirements.txt
├── pytest.ini
├── .gitignore
│
├── .github/
│   ├── pull_request_template.md
│   └── workflows/ci.yml          # lint, format and tests on push/PR
│
├── 01_notebooks/
│   └── prediction.ipynb          # the analysis: EDA, cleaning, model, evaluation
│
├── src/                          # importable pipeline used by the notebook
│   ├── __init__.py
│   ├── data_processing.py        # loading, target, leakage and NaN handling
│   ├── features.py               # term/emp_length conversion, one-hot encoding
│   ├── train.py                  # split, scaling, forest, scorecard, persistence
│   ├── bundle.py                 # calibrated artefact bundle for the dashboard
│   ├── scoring.py                # one application to a calibrated PD (no Streamlit)
│   ├── design.py                 # chart rules and series colours of the design CI
│   ├── i18n.py                   # translations and number formats (no Streamlit)
│   ├── glossary.py               # glossary entries, tooltips, project figures (no Streamlit)
│   ├── locales/                  # en.toml and de.toml, same keys
│   ├── ci.json                   # design tokens (copied from stock_treemap)
│   └── evaluate.py               # ROC AUC, Gini, KS, classification report
│
├── scripts/
│   └── build_bundle.py           # CLI: raw CSV to the dashboard bundle
│
├── streamlit_app.py              # dashboard entry point: sidebar and navigation
├── app/
│   ├── ui.py                     # bundle loading, page list, t/num/pct, show_chart
│   └── views/                    # one file per dashboard page
│
├── .streamlit/config.toml        # light and dark theme, static serving
├── static/                       # Questrial web font and its licence
│
├── tests/                        # pytest suite for src/, the script and the app
│   ├── conftest.py               # synthetic bundle fixture
│   ├── test_scoring.py
│   ├── test_design.py
│   ├── test_i18n.py
│   ├── test_glossary.py
│   ├── test_app_smoke.py
│   ├── test_data_processing.py
│   ├── test_features.py
│   ├── test_evaluate.py
│   ├── test_train.py
│   ├── test_bundle.py
│   └── test_build_bundle_script.py
│
├── 02_data/
│   ├── raw/                      # place accepted_2007_to_2018Q4.csv here (untracked)
│   └── processed/                # unused; the pipeline keeps intermediates in memory
│
└── 04_models/
    └── bundle.joblib             # tracked bundle for the dashboard (4.8 MB);
                                  # random_forest.joblib from the notebook is untracked
```

`docs/`, `plans/`, `AGENTS.md`, `CODING_RULES.md` and `CLAUDE.md` are working
material for coding agents and the rework of this repository, not part of the
analysis.

### Design

The dashboard uses a personal design system (colours, chart rules,
colour-vision-checked palettes) taken unchanged from
[`FelixSchramm/stock_treemap`](https://github.com/FelixSchramm/stock_treemap)
at commit `02a9c982127ba6a0e70cb090e9889d8dcb6e21fd` (`src/ci.json`). Light and
dark theme are defined in `.streamlit/config.toml`; switch them in the
Streamlit menu (System / Light / Dark). The font Questrial is licensed under
the SIL Open Font License 1.1; the licence text is in `static/OFL-Questrial.txt`.

### Languages

The dashboard is available in English (default) and German. Switch with the
switcher at the top of the sidebar or open a page with `?lang=de`. Texts are in
`src/locales/en.toml` and `src/locales/de.toml`.

The glossary page explains every term of the dashboard in both languages (42
entries in seven groups). Its entries are the `[glossary.<key>]` tables of the
same two files; the short text of an entry is also the tooltip of the matching
figure (`help_text(key)` in `app/ui.py`).

## Workflow

The notebook follows the pipeline in `src/` section by section.

**1. Load data** — read the raw CSV.

**2. Exploratory analysis** — loan amount distribution, issuance volume per year
(which motivates the 2015-2018 window), correlation structure of the numeric
features.

**3. Cleaning and preprocessing** — keep only completed loans, drop columns with
more than 40% missing values, remove identifiers, free text and date columns,
then drop the rows that still carry NaNs.

This step also removes every **post-outcome column** — `total_pymnt`,
`recoveries`, `last_fico_range_*` and the rest of the fields that are only
filled once the loan has been repaid or has defaulted. They are the reason the
first version of this project reported an ROC AUC of 0.9999: they leak the
target into the features. The concrete lists live in `src/data_processing.py`.

**4. Feature engineering** — `term` and `emp_length` converted to numbers, the
remaining categorical columns one-hot encoded.

**5. Training and evaluation** — stratified 70/30 split, features standardized
with a scaler fitted on the training set only, `RandomForestClassifier` with
`class_weight="balanced"`. Evaluation reports ROC AUC, Gini and the KS statistic
for discrimination, plus a reliability diagram for calibration.

**6. Interpretability** — impurity-based feature importances, a SHAP summary
plot showing the direction and size of each feature's effect, and a waterfall
plot explaining one single high-risk loan in the form an adverse-action notice
would need.

**7. Scorecard benchmark** — the classical counterpart to the forest: features
binned by `optbinning`, replaced by their Weight of Evidence, selected on
Information Value and fed to a logistic regression. Both models are scored on
the same test rows, and the section closes with the trade-off a bank actually
faces between the two.

## Results

Measured on the full dataset with `scripts/build_bundle.py` (default
parameters, one run of 4.3 minutes). After the cleaning chain of the notebook
417,935 loans remain (of 2,260,701 raw rows). They are split 70/30 into
**292,554 training and 125,381 test loans**; the **default rate in the test
set is 21.6 %** (27,090 "Charged Off"). All numbers below are measured on those
test loans, and the probabilities of the bundle models are calibrated.

| Model | ROC AUC | Gini | KS |
|---|---|---|---|
| Deployment forest (depth-limited, calibrated; the forest in the bundle) | 0.7196 | 0.4392 | 0.3177 |
| Analysis forest (unlimited depth, calibrated; for comparison only) | 0.7159 | 0.4317 | 0.3175 |
| WOE scorecard (calibrated; in the bundle) | 0.7224 | 0.4447 | 0.3242 |

The depth limit (`max_depth=10`, `min_samples_leaf=100`) costs no
discrimination: the limited forest is 0.0037 ROC AUC better than the unlimited
one. The bundle file is 4.8 MB, TreeSHAP for one row takes 0.011 s.

The notebook trains its forest on the full training part, while the bundle
carves a 20 % calibration split out of it, so forest and scorecard in the
bundle see 56 % of the loans. The notebook's numbers therefore differ slightly.
As they stand in the executed notebook: random forest ROC AUC 0.7168, Gini
0.4335, KS 0.3133; WOE scorecard ROC AUC 0.7222, Gini 0.4445, KS 0.3234, on the
same 125,381 test loans.

Earlier versions of this README reported an ROC AUC of **0.9999**. That number
was an artefact of the data leakage described in step 3, not evidence of
predictive power. The measured values are in the 0.65-0.75 range expected for a
realistic PD model on LendingClub data, which is what can be defended in a
credit risk context.

Two things are worth stating up front about how those numbers should be read:

- **Recall on the "Charged Off" class** is the business-relevant quantity - it
  says how many of the loans that actually defaulted the model flags. In the
  notebook the forest at the default threshold of 0.5 reaches a recall of 0.29
  (precision 0.46) and the scorecard 0.68 (precision 0.34). Precision and recall
  trade off against each other, so the decision threshold follows from the cost
  of a missed default versus the cost of turning away a good customer; the model
  does not choose it.
- **Discrimination is not calibration.** ROC AUC, Gini and KS only measure how
  well the model ranks loans. The notebook's forest uses
  `class_weight="balanced"`, so its raw probabilities are deliberately shifted
  and are not PDs. The scores in the bundle are recalibrated on a held-out part
  of the training data, which is what makes them usable as probabilities of
  default; the discrimination metrics above do not change by that, they only
  say nothing about whether the probabilities are right.

## Regulatory context

A PD model is not a free-standing object: in a bank it is an input to two
different regulatory calculations. Being precise about which part of them this
project touches is more useful than claiming to cover them.

### Basel: PD is one of three inputs, and only one is built here

Under the internal ratings-based (IRB) approach, the capital requirement for a
retail exposure — the category a consumer loan falls into — comes out of a
supervisory risk-weight function fed by three estimates (outside retail the
effective maturity enters as a fourth):

| Input | Question it answers | Here |
| --- | --- | --- |
| **PD** — probability of default | How likely is this borrower to default? | modelled |
| **LGD** — loss given default | If they default, what share of the exposure is lost? | not modelled |
| **EAD** — exposure at default | How much is outstanding at that moment? | not modelled |

Expected loss is `PD x LGD x EAD`, so a PD model on its own answers one third of
the question. For a fully drawn, amortising consumer loan EAD holds few
surprises — it is close to the outstanding balance. LGD is a genuine second
modelling problem: recovery on unsecured consumer debt is driven by collections
behaviour rather than by collateral, and this project does not attempt it.

Two further details decide how the numbers here may be read:

- **The default definition is not the regulatory one.** Basel defines default as
  90 days past due or unlikeliness to pay. The target here is LendingClub's
  `Charged Off` status, which is a write-off — a later and stricter event that a
  loan reaches long after it would already have counted as defaulted under the
  regulatory definition. The two are not interchangeable, and a model trained on
  one does not estimate the other.
- **The horizon is not the regulatory one.** An IRB PD is a one-year
  probability. This model is fitted at origination against the outcome over the
  loan's entire 36- or 60-month term, which makes it closer to a lifetime PD.

### IFRS 9: PD drives the loss allowance and the staging

IFRS 9 requires expected credit losses (ECL) to be recognised up front rather
than waiting for a loss event, and PD is the first factor of the same
`ECL = PD x LGD x EAD`, discounted. Which PD is required depends on the stage
the exposure sits in:

| Stage | Condition | Allowance |
| --- | --- | --- |
| 1 | no significant increase in credit risk since initial recognition | 12-month ECL |
| 2 | significant increase in credit risk, not credit-impaired | lifetime ECL |
| 3 | credit-impaired | lifetime ECL, interest on the net carrying amount |

The staging is where the two frameworks pull apart. IFRS 9 PDs are
point-in-time and forward-looking — conditioned on where the cycle currently is
and on macroeconomic scenarios. Basel IRB PDs are deliberately the opposite:
long-run averages, insensitive to the cycle by design. One estimate cannot be
both, which is why banks maintain separate PD models for the two purposes
instead of reusing one.

### Switzerland

FINMA implements the Basel framework through the Capital Adequacy Ordinance and
its circulars. In practice the standardised approach dominates: risk weights
come from a supervisory table and no internal PD enters the capital calculation
at all. Internal PD models under IRB require explicit FINMA approval and are
used by only a small number of institutions. Provisioning splits along a similar
line — banks reporting under IFRS apply IFRS 9, while banks reporting under the
Swiss accounting rules follow FINMA's own expected-loss provisioning
requirements, which are graduated by the category of the institution. The
vocabulary above therefore travels to a Swiss bank; which of the two regimes
that bank actually applies does not follow from it.

### What this project is not

A learning and portfolio project on a public historical dataset from a US
peer-to-peer lending platform. It is **not** a supervisory-approved model and
makes no claim to satisfy any regulatory requirement. Beyond the default
definition and the horizon above, it lacks essentially everything that turns a
classifier into a rating system:

- **No through-the-cycle or point-in-time calibration.**
  `class_weight="balanced"` shifts the raw probabilities away from the observed
  default rate on purpose (see "Results"). The bundle scores are recalibrated on
  a held-out split, so they work as probabilities, but there is neither a
  through-the-cycle nor a point-in-time calibration on top, so they fit neither
  definition.
- **No rating system.** No grades, no masterscale, no margin of conservatism.
- **No validation in the supervisory sense.** No out-of-time testing, no
  independent validation function, no annual review, no ongoing monitoring, no
  override policy, no model documentation of the kind a validation unit means.
- **No representativeness argument.** One platform, one country, one time
  window. Nothing has been established about how that relates to any bank's own
  portfolio.

None of this makes the exercise idle. The steps are the ones a real PD project
runs: the leakage correction, the origination-only feature set, the scorecard
benchmark, the discrimination and calibration metrics. It does mean the result
is a demonstration of method, not a PD.

## License

MIT — see [LICENSE](LICENSE).
