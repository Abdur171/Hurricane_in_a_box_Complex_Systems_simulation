# Hurricane in a Box: Thermodynamic Maximum Potential Intensity Simulation

[![Domain](https://img.shields.io/badge/Domain-Complex%20Systems%20%26%20Atmospheric%20Physics-0077B6.svg)](#project-overview)
[![Institution](https://img.shields.io/badge/Institution-Chalmers%20University%20of%20Technology-005B94.svg)](https://www.chalmers.se/)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243.svg?logo=numpy)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Publication%20Visuals-11557C.svg)](https://matplotlib.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A computational atmospheric physics pipeline and low-order thermodynamic simulation of tropical cyclones. Implementing **Kerry Emanuel's Carnot Heat Engine** framework and the **Holland radial wind profile**, this simulation models how sea surface temperature (SST) and atmospheric outflow boundary conditions govern the **Maximum Potential Intensity (MPI)**, central barometric pressure deficit, and radial velocity fields of hurricanes.

---

## Visual Outputs & Simulation Results

The simulation generates multi-panel scientific diagnostics analyzing cyclone energetics and structural profiles:

<div align="center">
  <img src="corrected_hurricane_results_20251208_183252.png" alt="Hurricane Diagnostic Suite" width="90%"/>
</div>

- **Radial Wind Velocity Profile**: Demonstrates rigid-body rotation inside the eye ($r \le R_{\text{max}}$) transitioning to an irrotational vortex decay ($v \propto r^{-0.5}$) in outer bands.
- **Moist Static Energy (MSE) Gradients**: Quantifies the thermodynamic energy budget ($h_s - h_o$) driving the atmospheric heat engine.
- **SST Sensitivity Curve**: Captures the threshold behavior where tropical cyclones only intensify once SST surpasses the critical $26.5^\circ\text{C}$ boundary.

---

## Physical Formulation & Equations

### 1. Carnot Heat Engine Efficiency
A mature tropical cyclone functions as a closed atmospheric Carnot heat engine transferring enthalpy from the warm ocean surface ($T_s$) to the cold lower stratosphere outflow layer ($T_o \approx 200\text{ K}$ at $12\text{ km}$ altitude):

$$
\eta = \frac{T_s - T_o}{T_s} \times \alpha_{\text{diss}}
$$

where $\alpha_{\text{diss}} \approx 0.50$ accounts for irreversible internal dissipative heating within the boundary layer (Emanuel 1991).

### 2. Moist Static Energy (MSE) Budget
The available thermodynamic fuel driving convection is the moist static energy difference between the sea surface ($h_s$) and the tropopause outflow ($h_o$):

$$
h_s = c_p T_s + L_v q_s(T_s, P_0, \text{RH}_s)
$$

$$
h_o = c_p T_o + g z_o + L_v q_o(T_o, P_o, \text{RH}_o)
$$

where:
- $c_p = 1005\text{ J/(kg}\cdot\text{K)}$ (specific heat of dry air)
- $L_v = 2.5 \times 10^6\text{ J/kg}$ (latent heat of vaporization)
- $q(T, P, \text{RH})$ is computed using the **Clausius-Clapeyron relation**:
  
  $$
  e_s(T) = 611.2 \times \exp\left( \frac{L_v}{R_v} \left( \frac{1}{T_0} - \frac{1}{T} \right) \right)
  $$

### 3. Maximum Potential Intensity (MPI)
The maximum sustainable azimuthal wind speed ($V_{\text{max}}$) balances surface enthalpy extraction against drag dissipation:

$$
V_{\text{max}} = \sqrt{\frac{C_k}{C_d} \cdot \eta \cdot (h_s - h_o)}
$$

where $C_k / C_d \approx 0.80$ is the ratio of surface exchange coefficients of enthalpy to momentum.

### 4. Gradient Wind Balance & Central Pressure
The minimum central pressure ($P_{\text{min}}$) inside the hurricane eye is solved by integrating the gradient wind balance:

$$
\Delta P = P_0 - P_{\text{min}} = \frac{1}{2} \rho V_{\text{max}}^2
$$

---

## Key Model Innovation: Resolving the MSE Deficit

Standard textbook low-order models often suffer from the numerical artifact $h_s \le h_o$ when applying uniform relative humidity aloft. This model introduces two physical corrections:
1. **Drier Stratospheric Outflow**: Accurately bounds outflow relative humidity at $\text{RH}_{\text{outflow}} = 20\%$ at $z_o = 12\text{ km}$, reflecting convective detrainment.
2. **Dynamic Radius of Maximum Winds (RMW)**: Models eye contraction as a function of intensification:
   
   $$
   R_{\text{max}} = \frac{50\text{ km}}{1 + 0.05 \cdot V_{\text{max}}}
   $$

---

## SST Sensitivity Analysis

The model evaluates cyclone intensity across sea surface temperatures from $25.0^\circ\text{C}$ to $33.0^\circ\text{C}$:

| Sea Surface Temp ($T_s$) | $V_{\text{max}}$ (m/s) | $V_{\text{max}}$ (km/h) | Saffir-Simpson Category | $R_{\text{max}}$ (km) | Central Pressure ($P_{\text{min}}$) | $\Delta h$ ($h_s - h_o$) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **25.0 °C** (298.15 K) | 28.4 m/s | 102.2 km/h | Tropical Storm | 20.7 km | 966.8 hPa | 52.3 kJ/kg |
| **27.0 °C** (300.15 K) | 36.8 m/s | 132.5 km/h | **Category 1** | 17.6 km | 935.4 hPa | 84.8 kJ/kg |
| **29.0 °C** (302.15 K) | 44.5 m/s | 160.2 km/h | **Category 2** | 15.5 km | 899.4 hPa | 120.4 kJ/kg |
| **30.0 °C** (303.15 K) | 48.0 m/s | 172.8 km/h | **Category 2 / 3** | 14.7 km | 880.8 hPa | 138.9 kJ/kg |
| **31.0 °C** (304.15 K) | 51.5 m/s | 185.4 km/h | **Category 3 (Major)** | 14.0 km | 860.9 hPa | 158.0 kJ/kg |
| **33.0 °C** (306.15 K) | 57.9 m/s | 208.4 km/h | **Category 4 (Major)** | 12.8 km | 850.0 hPa | 198.1 kJ/kg |

*Results automatically exported to `hurricane_sensitivity_*.csv` and `hurricane_summary_*.csv`.*

---

## Execution Guide

### 1. Installation
Clone the repository and install required scientific dependencies:
```bash
git clone https://github.com/Abdur171/Hurricane_in_a_box_Complex_Systems_simulation.git
cd Hurricane_in_a_box_Complex_Systems_simulation

python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install numpy matplotlib seaborn pandas
```

### 2. Running the Simulation
Execute the standalone engine:
```bash
python project_script.py
```

### 3. Programmatic Usage
```python
from project_script import CorrectedHurricaneModel

# Initialize model for 30°C Sea Surface Temperature
model = CorrectedHurricaneModel(T_s=303.15, T_o=200.0)

# Compute maximum sustained intensity
v_max, r_max, p_min = model.calculate_maximum_intensity()
print(f"Maximum Winds: {v_max:.1f} m/s | Central Pressure: {p_min/100:.1f} hPa")

# Run full parameter sensitivity grid
model.run_sensitivity_analysis()
```

---

## Repository Structure

```
Hurricane_in_a_box_Complex_Systems_simulation/
├── project_script.py                  # Core thermodynamic simulation and plotting suite
├── corrected_hurricane_results_*.png  # High-resolution diagnostic multi-panel figure
├── hurricane_sensitivity_*.csv        # Full parameter sweep dataset
├── hurricane_summary_*.csv            # Key metric summary across temperature regimes
└── README.md                          # Scientific and computational documentation
```

---

## Academic Context

Developed within the **Complex Systems Simulation** curriculum at **Chalmers University of Technology**, Gothenburg, Sweden. Explores nonlinear dynamical feedback, atmospheric energy cascades, and low-order thermodynamic parameterizations.
