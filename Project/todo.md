# Cleaning

## Fix bugs
- [ ] Correct interpretation text that doesn't match the output:
  - [ ] Quote adjusted R² (0.619), not "65%"
  - [ ] Green-health correlation is 0.623, not 0.643
  - [ ] Wealth R² is higher, not lower, without the City of London
- [ ] Generate quoted numbers with f-strings rather than typing them into markdown

## Reframe as inference
- [ ] Reword the research question from "effect" to "association, adjusting for income deprivation"
- [ ] Rename `wealth_score` to `income_deprivation` and state the direction of each variable
- [ ] Add a variable table (source, definition, units, direction)
- [ ] Justify excluding the City of London (tiny population, leverage and Cook's distance), and keep with/without as a sensitivity check
- [ ] Interpret coefficients with 95% CIs, in SD units or per 10 percentage points of green cover
- [ ] Label causal speculation (e.g. funding priorities) as hypotheses, or remove it

## Add checks
- [ ] VIF
- [ ] Residuals vs fitted, Q-Q plot, Cook's distance and leverage
- [ ] Comment on the Omnibus vs Jarque-Bera disagreement
- [ ] HC3 robust standard errors and/or bootstrap CIs
- [ ] Sensitivity runs: percent_green+blue, and an inner/outer London indicator
- [ ] Explain what the 0.05 threshold in the green cover file means
- [ ] Write a limitations section: n=32, ecological fallacy, cross-sectional design, confounders (age, density, ethnicity), green cover measure

## Structure and code quality
- [ ] Rename columns once to valid names (fix `blue _area_hectare`) and drop the `Q('...')` wrappers
- [ ] Replace the Westminster `str.contains` fix with an explicit mapping
- [ ] Replace printed sanity checks with `assert` statements
- [ ] Simplify the pairplot to two or three panels that support the argument

## Polish
- [ ] Add markdown explanations before and after each section
- [ ] Restart the kernel and run all cells top to bottom
- [ ] Reread the final text for causal wording

# Model

## Fix bugs
- [x] Remove unused imports (KNN, logistic regression, classification imports)
- [x] Update column names to match the renames made in `Cleaning` (e.g. `income_deprivation`)

## Reframe as inference
- [ ] Remove the train/test loop (or keep LOOCV as an illustration, with limitations stated)
- [ ] Replace the ML-style output with OLS coefficients and 95% CIs
- [ ] Generate quoted numbers with f-strings rather than typing them into markdown

## Structure and code quality
- [ ] Tidy the old to-do cell (remove the finished and obsolete items such as cross-validated adjusted R²)
- [ ] Decide whether to drop the Shiny app item from the notebook

## Polish
- [ ] Replace the borough scatter plot with an actual vs fitted plot, or a coefficient plot with CIs
- [ ] Add markdown explanations before and after each section
- [ ] Restart the kernel and run all cells top to bottom
- [ ] Reread the final text for causal wording

# Shiny app

- [ ] Decide the app's purpose: an interactive explorer for the inference results, not a new analysis
- [ ] Pick 2-3 features only, for example:
  - [ ] Scatter of health vs green cover, coloured or sized by income deprivation, with borough hover
  - [ ] Toggle to include or exclude the City of London, updating the fitted line and coefficients
  - [ ] Sliders for % green and income deprivation showing the model's fitted health score with a 95% CI
  - [ ] Coefficient plot with CIs
- [ ] Load the cleaned CSV and fit the model with the same code as the model notebook (no copy-pasted numbers)
- [ ] Put a short caption on every output saying it shows association, not causation, with n=32
- [ ] Put the app in `project/app/` and add a `requirements.txt` with pinned versions
- [ ] Test running it from a clean environment
- [ ] Add run instructions to the README
- [ ] Mention the app in the notebook and explain how it supports the argument



# Model.ipynb

## Fix bugs
- [ ] Remove the `1 - norm` flip (`Cleaning` already makes high = better)
- [ ] Remove `.round(1)`
- [ ] Vectorise the normalisation (or replace it with a `StandardScaler` inside a pipeline)
- [ ] Fix or delete the `mean = ` line so every cell runs
- [ ] Remove unused imports (or use them if I compare models)
- [ ] Update column names to match the renames in `Cleaning`

## ML evaluation
- [ ] Replace the 50 random splits with LOOCV or repeated k-fold
- [ ] Report CV R² and MAE (mean and SD across folds)
- [ ] Add a baseline (`DummyRegressor`) to compare against
- [ ] Compare feature sets: green only, wealth only, both
- [ ] (Optional) compare one other model, e.g. ridge or KNN, using a scaling pipeline
- [ ] Comment on the limitation: n=32, noisy CV estimates, test R² can be negative

## Interpretation
- [ ] Fit the final model on all boroughs and report coefficients with 95% CIs (OLS via statsmodels)
- [ ] Note that CV measures prediction, not causation
- [ ] Note why the City of London is excluded, consistent with `Cleaning`
- [ ] Generate quoted numbers with f-strings

## Polish
- [ ] Replace the borough scatter with an actual vs predicted plot (using out-of-fold predictions, `cross_val_predict`)
- [ ] Plot mean MAE or R² with SD error bars, as in my original to-do
- [ ] Tidy the old to-do cell
- [ ] Add markdown before and after each section
- [ ] Restart the kernel and run all cells top to bottom 