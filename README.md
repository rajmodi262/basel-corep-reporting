# Basel COREP

Every bank in the EU must report how much capital it holds. This project builds that report from a bank's books and checks it with the regulator's own rules.

![The story page: from the bank's books to the report](docs/images/story.png)

[Open the visual story](https://rajmodi262.github.io/basel-corep-reporting/)

**The bank is invented. The rules are real.** Templates and checks come from the European Banking Authority (EBA).

## What it shows

| Check | Result |
|---|---|
| EBA rules that apply to this bank | 453 of 453 pass |
| Errors planted on purpose | 7 of 7 found |
| Report matches the books | 32 of 32 comparisons |

The report has nine templates. They cover capital, credit risk, derivatives, currency risk and leverage.

## The same rules on real banks

I also ran the rules on published figures of 120 EU banks. Out of 23,919 checks, 26 failed, in five banks. Each one is explained in [Real data](docs/REAL_DATA.md).

## Run it

```bash
git clone https://github.com/rajmodi262/basel-corep-reporting.git
cd basel-corep-reporting
pip install -r requirements.txt
python scripts/generate_bank.py
python -m corep.pipeline
python -m pytest
```

51 tests run on every change.

## How the data flows

```mermaid
flowchart LR
  E["exposures.csv"] --> M["Classify and add<br/>risk weights"]
  O["off_balance.csv"] --> M
  D["derivatives.csv"] --> S["Derivatives, SA-CCR"]
  G["general_ledger.csv"] --> C["Own funds"]
  M & S & C --> T["Nine COREP templates"]
  T --> V["EBA rules"]
  T --> R["Compare with the books"]
  T --> X["XBRL-CSV report"]
```

## Limits

- It covers nine templates. A real bank files many more.
- It uses the standard approach to credit risk. Internal models are not covered.
- The published figures of real banks are partial, so a rule runs only where all its values exist.
- It was never sent to a regulator.

Every template, figure and document: [full description](docs/FULL_README.md). Licence: [MIT](LICENSE)
