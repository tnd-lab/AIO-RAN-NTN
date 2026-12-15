# AI-Open-RAN for Non-Terrestrial Networks (AIO-RAN-NTN)

This repository accompanies the paper **"AI-Open-RAN for Non-Terrestrial Networks"** by T. N. Do. It presents AIO-RAN-NTN, a unified all-in-one Open RAN architecture for Non-Terrestrial Networks (NTNs), and a practical LSTM-based pipeline for forecasting radio Key Performance Indicators (KPIs).

The implementation studies mobility in an artificial-intelligence-enabled standalone (SA) 5G New Radio system using OpenAirInterface and realistic measured KPI data.

## Key Idea

AIO-RAN-NTN combines:

- Open and interoperable RAN interfaces
- AI-RAN functions for monitoring and prediction
- 3GPP radio and air-interface concepts
- LSTM-based forecasting for mobility-sensitive KPIs

The goal is to reduce the impact of mobility by forecasting KPI changes and enabling proactive network operation.

## AIO-RAN: Open-RAN and AI-RAN

![AIO-RAN key elements](figs/fig_aio_ran.png)

## Proposed AIO-RAN-NTN Blueprint

![AIO-RAN-NTN architecture](figs/fig_aio_ran_ntn.png)

## Testbed

**Transmission setup**

- **Transmitter:** gNB on an OAIBOX
- **Receiver:** Quectel 5G module with a SIM card
- **Radio system:** standalone (SA) 5G NR
- **Platform:** OpenAirInterface

### Base Station Setup

![Base station setting](figs/fig_bs_setting.jpg)

![Base station MCS configuration](figs/fig_bs_mcs.png)

### User Equipment

![Mobile UE](figs/fig_ue_mobile.jpeg)

<div align="center">
  <img src="figs/fig_ue_fixed.jpg" width="400" alt="Fixed UE"/>
</div>

### UE Configuration and Connectivity

<div align="center">
  <img src="figs/fig_ue_setting.png" width="400" alt="UE configuration"/>
</div>

### Operation

![Operation dashboard 1](figs/fig_dashboard_a.jpg)

![Operation dashboard 2](figs/fig_dashboard_b.jpg)

### Downlink and Uplink Rates

![DL/UL dashboard](figs/fig_dashboard_c.png)

### KPI Measurements

![KPI 1](figs/fig_kpi_a.jpg)

![KPI 2](figs/fig_kpi_b.jpg)

![KPI 3](figs/fig_kpi_c.jpg)

### Observations

<div align="center">
  <img src="figs/fig_kpi_observation.png" width="500" alt="KPI observations"/>
</div>

The experiments show that the AIO-based SA architecture is sensitive to mobility, including at low speeds. AI-driven KPI forecasting can mitigate this sensitivity.

## KPI Forecasting

The repository contains notebooks that train and run an LSTM model on measured SINR data.

**Dataset**

![LSTM dataset](figs/fig_lstm_data.png)

**Training and Testing**

![LSTM training loss](figs/fig_lstm_trained_loss.png)

![LSTM prediction](figs/fig_lstm_prediction.png)

**Proposed KPI Prediction Pipeline**

![Proposed prediction pipeline](figs/fig_proposed_prediction.png)

### Reproduce the Demo

Install the required Python packages:

```bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
```

Launch Jupyter and run `LSMT_prediction_demo.ipynb`:

```bash
python -m pip install jupyter
jupyter notebook LSMT_prediction_demo.ipynb
```

The demo:

1. Reads `data_one_feat_sinr_clean.csv`.
2. Uses univariate SINR values as the forecast target.
3. Creates 100-step input sequences.
4. Trains an LSTM model for 100 epochs.
5. Evaluates training and test predictions.

The notebook can produce `training_history.csv` and `lstm_trained.keras` as local generated artifacts.

## Repository Contents

| File | Description |
| --- | --- |
| `LSMT_prediction_demo.ipynb` | CPU-oriented LSTM training and inference demo |
| `LSMT_prediction_demo.pdf` | Exported notebook presentation |
| `data_one_feat_sinr_clean.csv` | Cleaned one-feature SINR dataset |
| `manuscript_AIO_RAN_NTN.pdf` | Conference manuscript |
| `figs/` | Architecture, testbed, KPI, and forecasting figures |

## Publication

T. N. Do, "AI-Open-RAN for Non-Terrestrial Networks," *2025 RIVF International Conference on Computing and Communication Technologies (RIVF)*, Ho Chi Minh City, Vietnam, 2025, pp. 908-913, doi: [10.1109/RIVF68649.2025.11365028](https://doi.org/10.1109/RIVF68649.2025.11365028).

- [IEEE Xplore publication page](https://ieeexplore.ieee.org/document/11365028)
- [PDF](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11365028&isnumber=11364525)

## Citation

```bibtex
@INPROCEEDINGS{11365028,
  author={Do, T. N.},
  booktitle={2025 RIVF International Conference on Computing and Communication Technologies (RIVF)},
  title={AI-Open-RAN for Non-Terrestrial Networks},
  year={2025},
  volume={},
  number={},
  pages={908-913},
  keywords={Key performance indicator;Pipelines;Computer architecture;Communication channels;Open RAN;Predictive models;3GPP;Forecasting;Artificial intelligence;Signal to noise ratio;O-RAN;AI-RAN;3GPP;air interface;AI;LSTM;non-terrestrial network (NTN);forecasting KPI},
  doi={10.1109/RIVF68649.2025.11365028}
}
```

## License

See [LICENSE](LICENSE) for repository licensing terms.
