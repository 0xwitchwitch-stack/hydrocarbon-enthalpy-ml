# Predicting the enthalpy of formation of hydrocarbons

Data: 804 readings averaged into 310 molecules (Yalamanchi et al., 2019, https://doi.org/10.1021/acs.jpca.9b04771).

| Features (linear model) | Cross-validation MAE (kcal/mol) |
|---|---|
| Always guess the average | 23.8 |
| Size, sp3 share, rotatable bonds | 10.1 |
| + double and triple bond counts | 1.80 |
| + allene and conjugation counts | 1.27 |

The bond counts helped because double bonds and triple bonds have different enthalpy, which is not properly separated in the features yet as my initial featrues could not tell them apart

A random forest did worse (2.97), probably because it approximates the trend of enthalpy of formation in steps when the relationship likely just linear instead