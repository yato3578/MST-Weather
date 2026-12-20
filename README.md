# MST-Weather v1.0

MST-Weather is a deep-learning framework for short-range multivariable regional weather forecasting over China. It combines a dual U-Net architecture, a Swin Transformer, and a mixture-of-experts (MoE) mechanism. The accompanying source code, selected trained checkpoints, and evaluation data support examination of the model and the experiments reported in the associated manuscript.

The final model uses five meteorological input variables (10 m zonal and meridional wind, 2 m temperature, mean sea-level pressure, and total precipitation) and predicts these five variables together with ultraviolet radiation (UVB). Its configuration uses 24 Transformer blocks and four experts.

## Repository contents

The 40 ZIP archives are provided as assets of the **v1.0** GitHub Release.

| File or filename pattern | Count | Contents |
| --- | ---: | --- |
| `MST-Weather_Code.zip` | 1 | Model source code, configuration files, data utilities, training and inference scripts, and evaluation scripts |
| `Weights_checkpoints_final_model_*.zip` | 4 | Final-model checkpoints from progressive training (epochs 3, 7, 14, and 17) |
| Other `Weights_*.zip` archives | 13 | Selected checkpoints for the reference model, UVB and MoE ablations, and comparisons of block depth and expert count |
| `Data_vail_numpy_*.zip` | 7 | Validation dataset (original directory spelling retained) |
| `Data_test_numpy_*.zip` | 7 | Test dataset |
| `Data_climatology_baseline_*.zip` | 7 | Climatology baseline data used for evaluation |
| `Data_train_numpy_01.zip` | 1 | Training-set normalization statistics and metadata; **not** the complete training dataset |

## Download and extraction

1. Open the repository's [Releases](https://github.com/yato3578/MST-Weather/releases) page and select version **v1.0**.
2. Download the code archive and the checkpoint and data archives required for the intended experiment.
3. Extract all selected archives into the same project root, preserving their internal relative paths. Each ZIP is an independent archive; no multipart-file merging is necessary.

The extracted directories include `models/`, `configs/`, `data_utils/`, `model_evaluation/`, `checkpoints*/`, and `data/`.

## Running the model

Use a Python environment with the packages specified in the provided `requirements.txt`. A CUDA-capable GPU is recommended for model execution.

```bash
python -m pip install -r requirements.txt
```

The main implementation is located in `models/weather_model.py`, `models/dual_unet.py`, and `models/swin_moe_core.py`. The progressive training entry point is `train_progressive.py`. The final model configuration is `configs/train_config_final_mode.json`; the corresponding launcher is `run_train_final_mode.sh`.

The `run_recursive_forecast.sh` launcher and `model_evaluation/scripts/recursive_forecast_7steps.py` provide the multi-step forecasting workflow for the final model. The remaining `run_*.sh` files and evaluation scripts specify the corresponding configurations and checkpoints for other experiments. Review and update any machine-specific paths before execution, and keep each checkpoint paired with the appropriate model configuration.

The meteorological dataset is derived from ERA5 reanalysis. This release includes validation, test, and climatology data, as well as selected trained checkpoints. The complete training dataset is not included; training from scratch requires obtaining and preprocessing the corresponding original data. The provided files do not constitute a verified end-to-end reproduction environment.

## Citation and access

When referring to MST-Weather, please cite the associated manuscript and identify the repository version used. No open-source license is granted by this release. Rights in the source code and model checkpoints remain with their respective rights holders; third-party data remain subject to their original terms of use.
