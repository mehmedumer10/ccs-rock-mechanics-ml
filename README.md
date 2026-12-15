<p align="center"><img src="docs/images/banner.jpg" alt="CO2 storage rock mechanics banner" width="100%"></p>

# CO₂ storage rock mechanics with machine learning

Research using the open laboratory test data from well Eos 31/5-7 of the Northern Lights CO₂ storage project, published by NGI. The data covers the reservoir sandstone and the caprock shale: triaxial loading, thermal tests and CO₂ injection cycles, recorded as time series.

<p align="center"><img src="docs/images/how-it-works.png" alt="How CO2 storage rock mechanics works" width="100%"></p>

## Method

The work follows a 20-step protocol fixed before any model was trained:

| Stage | Steps |
| --- | --- |
| Ingest | Freeze and hash every file, build a test catalogue, parse time series to Parquet |
| Quality control | Unit and physical checks, automatic detection of loading stages, resampling |
| Splits | Nested splits by specimen, checked for leakage |
| Baselines | Physics-based baselines first, then untuned ML baselines |
| Models | Nested hyperparameter tuning, residual boosting and stacking, GRU and LSTM sequence networks, multi-fidelity pre-training, physics-guided hybrids |
| Checks | Physical admissibility audit, thermal track, CO₂-cycle stiffness and hysteresis |
| Uncertainty | Group-aware prediction intervals and the domain where the models can be trusted |

## Status

This is active research. Code and data processing will be released after the paper is published; this page describes the scope and method so the work can be discussed. For questions or collaboration, open an issue or email mehmedumer10@gmail.com.

## Author

Muhammad Umer Khan, [Neurals Solutions](https://neuralssolutions.com) · [Kaggle](https://www.kaggle.com/mehmedumer0028)
