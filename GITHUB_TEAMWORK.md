# GitHub collaboration checklist

## 1. Create the repository

Create one GitHub repository named `Insulin-Dosage-Level-Classification`. Set it to Private or Public according to the instructor's instructions. Add the project files from this package.

## 2. Initial push (one integration member)

```bash
git init
git add .
git commit -m "chore: add project structure and initial documentation"
git branch -M main
git remote add origin https://github.com/USERNAME/Insulin-Dosage-Level-Classification.git
git push -u origin main
```

Replace `USERNAME` with the actual GitHub account / organization.

## 3. Individual contributions (six-member team)

Each member must sign in with their own GitHub account, clone the repository, create a branch, make a real contribution, and push their own commit.

Suggested role allocation:
1. Member 1 — dataset loading, cleaning, and data documentation (`data-cleaning`)
2. Member 2 — EDA and feature engineering (`eda-features`)
3. Member 3 — model notebooks `01`–`07` and the comparison notebook `08` (`model-training`); the seven model notebooks can be shared between members, e.g. one branch per notebook
4. Member 4 — notebook `09` (GridSearchCV), metrics, and error analysis (`tuning-evaluation`)
5. Member 5 — Streamlit GUI and user guide (`gui-report`)
6. Member 6 — integration, README, final report, and quality review (`integration-docs`)

Example commands for each member:

```bash
git clone https://github.com/USERNAME/Insulin-Dosage-Level-Classification.git
cd Insulin-Dosage-Level-Classification
git checkout -b YOUR-BRANCH
# Edit or add the files for your assigned task.
git add .
git commit -m "feat: describe your actual contribution"
git push -u origin YOUR-BRANCH
```

Then open a Pull Request on GitHub and merge it after review.

## 4. Evidence

Complete `CONTRIBUTIONS_TEMPLATE.csv` with each member's real name, student ID (if required), branch, commit / PR URL, and contribution evidence. Keep screenshots or links to the commit history for the presentation.

## 5. Final repository check

- [ ] Notebooks `00`–`09` open, run in order, and the committed copies contain visible outputs from your real run.
- [ ] GUI runs locally with `streamlit run app.py`.
- [ ] Model and metadata files are included in `models/`.
- [ ] README includes setup, dataset, results, and limitations.
- [ ] Report PDF is included in `docs/`.
- [ ] Every teammate has at least one genuine commit.
- [ ] No dataset ZIP, virtual environment, cache, or private credentials are committed.
