## 1.Parameters and Units
| # | Parameter | Typical Unit / Format | Expected Safe Operating Range | Source / Simulation Method |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Cell Voltage ($V_{\text{cell}}$)** | Volts (V) | **NMC/LCO:** 3.0 V – 4.2 V (Nom: 3.7 V)<br>**LFP:** 2.5 V – 3.65 V (Nom: 3.2 V) | NASA PCoE / CALCE datasets or Python (`numpy`/`random`) simulated curves in CSV |
| 2 | **Pack Current ($I_{\text{pack}}$)** | Amperes (A) | **Charge:** +0.5 A to +10 A<br>**Discharge:** -0.5 A to -20 A | Recorded load profiles (NASA/CALCE) or Python CC/dynamic load simulation |
| 3 | **Temperature ($T$)** | °C | **Optimal:** 15 °C – 35 °C<br>**Charge:** 0 °C – 45 °C<br>**Discharge:** -20 °C – 60 °C | Thermocouple logs or Python thermal model ($I^2R$ heating) with fault spikes (>50 °C) |
| 4 | **Timestamps ($t$)** | `YYYY-MM-DD HH:MM:SS` | 1 sec to 60 sec sampling intervals | Python `datetime` or `pandas.date_range()` |
| 5 | **State of Charge (SoC)** | Percentage (%) | 0% – 100% (Optimal: 20% – 80%) | Calculated in Python via Coulomb Counting + Voltage-to-SoC lookup |
| 6 | **Cell Imbalance ($\Delta V$)** | mV or V | **Normal:** < 20–30 mV<br>**Fault:** > 50–100 mV | Calculated in Python: $\max(V_{\text{cell}}) - \min(V_{\text{cell}})$ |
| 7 | **Threshold Violations** | Status flags / Counts | **Normal:** 0 (`OK`)<br>**Fault:** $\ge 1$ (`OV`, `UV`, `OC`, `OT`, `UT`) | Python rule-based checks or Linux `grep`/`awk` log extraction |
| 8 | **Battery Health (SoH)** | Percentage (%) | **Healthy:** 80% – 100%<br>**EoL:** < 80% | Calculated in Python from usable vs. rated capacity or violation summary |
| 9 | **Total Pack Voltage ($V_{\text{pack}}$)** | Volts (V) | **4S NMC:** 12.0 V – 16.8 V<br>**4S LFP:** 10.0 V – 14.6 V | Calculated in Python: sum of individual series cell voltages |
| 10 | **Instantaneous Power ($P$)** | Watts (W) | 0 W to Rated Pack Power | Calculated in Python: $V_{\text{pack}} \times I_{\text{pack}}$ |
| 11 | **Charge / Discharge C-Rate** | C | **Charge:** 0.2C – 1.0C<br>**Discharge:** 0.5C – 2.0C<br>**Fault:** > 2.0C – 3.0C | Calculated in Python: $|I_{\text{pack}}| / C_{\text{Ah}}$ |
| 12 | **System Resource Usage** | CPU (%), RAM (MB), Disk (%) | **CPU:** < 70%, **RAM:** < 80%, **Disk:** < 85% | Linux tools (`top`, `htop`, `free -m`, `df -h`, `ps`) via shell scripts / `cron` |

## 2.Operating range and Source / Simulation Method

| # | Parameter | Expected Safe Operating Range | Source / Simulation Method |
| :--- | :--- | :--- | :--- |
| 1 | **Cell Voltage ($V_{\text{cell}}$)** | **NMC / LCO Li-ion:** 3.0 V – 4.2 V (Nominal: 3.7 V)<br>**LiFePO4 (LFP):** 2.5 V – 3.65 V (Nominal: 3.2 V) | **Public Datasets:** NASA PCoE or CALCE battery datasets.<br>**Simulation:** Python (`numpy`/`random`) generating discharge/charge curves with slight cell-to-cell noise in CSV format. |
| 2 | **Pack Current ($I_{\text{pack}}$)** | **Charging:** $+0.5\text{ A}$ to $+10\text{ A}$ (positive)<br>**Discharging:** $-0.5\text{ A}$ to $-20\text{ A}$ (negative)<br>*(Depends on pack Ah rating)* | **Public Datasets:** Recorded load/charge current profiles (NASA/CALCE).<br>**Simulation:** Python script generating constant-current (CC) steps or dynamic load profiles with occasional current spikes. |
| 3 | **Temperature ($T$)** | **Optimal:** 15 °C – 35 °C<br>**Charging Limit:** 0 °C – 45 °C<br>**Discharging Limit:** -20 °C – 60 °C | **Public Datasets:** Cell thermocouple logs from NASA/CALCE datasets.<br>**Simulation:** Python thermal model (ambient temp + $I^2R$ heating rise) with injected thermal fault spikes (>50 °C). |
| 4 | **Timestamps ($t$)** | Sequential intervals: **1 sec to 60 sec** sampling rate (e.g., `2026-11-22 10:00:00`) | **Simulation:** Generated via Python `datetime` or `pandas.date_range()` to create uniform time-series logs. |
| 5 | **State of Charge (SoC)** | **0% – 100%**<br>*(Recommended operating window: 20% – 80% for longevity)* | **Calculated in Python:** Coulomb Counting ($\text{SoC}(t) = \text{SoC}_0 + \frac{1}{C_{\text{nom}}} \int I \, dt$) combined with Voltage-to-SoC lookup tables. |
| 6 | **Cell Imbalance ($\Delta V$)** | **Normal:** $< 20\text{ mV}$ to $30\text{ mV}$<br>**Warning / Fault:** $> 50\text{ mV}$ – $100\text{ mV}$ | **Calculated in Python:** Computed per timestamp as $\Delta V = \max(V_{\text{cell}}) - \min(V_{\text{cell}})$ across all series cells. |
| 7 | **Threshold Violations** | **Normal:** `0` flags / `OK`<br>**Fault:** Any count $\ge 1$ (`OV`, `UV`, `OC`, `OT`, `UT`) | **Calculated in Python / Linux:** Rule-based `if/elif` checks against safe limits in Python, or extracted from logs using `grep` and `awk`. |
| 8 | **Battery Health (SoH / Summary)** | **Healthy:** 80% – 100% of rated capacity<br>**End of Life (EoL):** $< 80\%$ | **Calculated in Python:** Ratio of current usable capacity to nominal capacity ($\frac{C_{\text{actual}}}{C_{\text{rated}}} \times 100$) or a composite score based on violation counts and $\Delta V$. |
| 9 | **Total Pack Voltage ($V_{\text{pack}}$)** | **4S NMC Pack:** 12.0 V – 16.8 V<br>**4S LFP Pack:** 10.0 V – 14.6 V<br>*(Scales with number of series cells $N_s$)* | **Calculated in Python:** Sum of all individual series cell voltages at each timestamp ($V_{\text{pack}} = \sum_{i=1}^{N_s} V_{\text{cell}, i}$). |
| 10 | **Instantaneous Power ($P$)** | **0 W to Rated Pack Power**<br>*(e.g., 0 W – 300 W for a 4S 15V/20A pack; positive = charging, negative = discharging)* | **Calculated in Python:** Element-wise multiplication of pack voltage and pack current ($P = V_{\text{pack}} \times I_{\text{pack}}$). |
| 11 | **Charge / Discharge C-Rate** | **Standard Charge:** 0.2C – 1.0C<br>**Standard Discharge:** 0.5C – 2.0C<br>**Over-current Fault:** $> 2.0\text{C}$ – $3.0\text{C}$ | **Calculated in Python:** Dividing absolute pack current by rated pack capacity in Ah ($\text{C-rate} = \frac{\vert I_{\text{pack}} \vert}{C_{\text{Ah}}}$). |
| 12 | **System Resource Usage** | **CPU:** $< 70\%$<br>**RAM:** $< 80\%$<br>**Disk Space:** $< 85\%$ | **Linux System Tools:** Collected directly from the OS using `top`, `htop`, `free -m`, `df -h`, and `ps` via shell scripts or `cron` jobs. |