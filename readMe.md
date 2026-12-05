# RV Amplifier SR (Rev 1)

A single-channel (mono) Class-AB audio power amplifier built around the **TDA2030**, powered by a dedicated dual-rail linear power supply using **LM317** and **LM337** voltage regulators. Designed in KiCad 10 and pre-verified using real `.wav` audio processing in **LTspice** alongside equivalent circuit checking in **NI Multisim**.

<p align="center">
  <img src="Plot/3D%20View.png" alt="3D PCB Render">
</p>

---

## Key Specifications

| Parameter | Specification |
| :--- | :--- |
| **Amplifier IC** | TDA2030 (Mono Class-AB) |
| **Voltage Gain** | $\approx 33.4\text{ V/V}$ ($\sim 30.5\text{ dB}$, set by $22\text{ k}\Omega$ / $680\ \Omega$) |
| **Input Interface** | 3.5 mm Stereo Jack (`SJ1-3525N`) summed to mono via $1\text{ k}\Omega$ resistors |
| **Nominal Input Level** | $0.53\text{ V}_{\text{RMS}}$ ($\approx 0.75\text{ V}_{\text{peak}}$) |
| **Volume Control** | External $10\text{ k}\Omega$ potentiometer via 3-pin screw terminal (`RV1`) |
| **Load Impedance** | $8\ \Omega$ speaker (`LS1`) |
| **AC Transformer Input** | $15\text{–}0\text{–}15\text{ V}_{\text{RMS}}$ center-tapped (`J1`) |
| **Regulated DC Rails** | $\pm 16.9\text{ V}$ dual-rail (`LM317` / `LM337`) |
| **Overcurrent Protection** | Dual `T2AL250V` ($2\text{ A}$ slow-blow) 5×20 mm fuses (`F1`, `F2`) |
| **Recommended Heatsinks** | $25 \times 23 \times 16\text{ mm}$ TO-220 heatsinks (`U1`, `U2`, `U3`) |

---

## Circuit Architecture

<p align="center">
  <img src="Plot/RV_Amplifier_SR.svg" alt="Schematic">
</p>

1. **Dual-Rail Linear Power Supply (`LM317` & `LM337`)**
   * Rectifies a $15\text{–}0\text{–}15\text{ V}_{\text{RMS}}$ center-tapped AC supply through a `GBU4A` bridge rectifier (`D1`) and dual $4700\ \mu\text{F}$ bulk filter capacitors (`C1`, `C4`).
   * Protected on both DC rails by `T2AL250V` slow-blow fuses (`F1`, `F2`) and full `1N4007` reverse-bias / discharge protection diodes (`D2`–`D7`).
   * Regulated to $\pm 16.9\text{ V}$ ($V_{\text{out}} = 1.25\text{ V} \times \left(1 + \frac{1500}{120}\right)$) with $10\ \mu\text{F}$ adjust-pin bypass capacitors (`C2`, `C5`) and $100\text{ nF}$ output decoupling (`C3`, `C6`).

2. **Audio Input & TDA2030 Output Stage**
   * Mixes Left and Right channels from the 3.5 mm AUX jack (`J3`) into a mono feed through `R5` and `R6` ($1\text{ k}\Omega$), routed to an external $10\text{ k}\Omega$ volume potentiometer (`RV1`).
   * AC-coupled via `C14` ($1\ \mu\text{F}$) with a $22\text{ k}\Omega$ ground reference (`R7`).
   * Includes local supply decoupling (`220\ \mu\text{F}` + `100\text{ nF}` on both `+VS` and `-VS`), flyback clamp diodes (`D8`, `D9`) for inductive speaker protection, and a Zobel network (`R10` = $1\ \Omega$, `C11` = $220\text{ nF}$) for high-frequency stability.

---

## Simulation Verification

### LTspice
<p align="center">
  <img src="Plot/LTspice.png" alt="LTspice Simulation">
</p>

### NI Multisim
<p align="center">
  <img src="Plot/NI%20Multisim.png" alt="NI Multisim Simulation">
</p>

---

## Bill of Materials (BOM)

| Designator | Qty | Value | Package / Footprint | Description |
| :--- | :---: | :--- | :--- | :--- |
| `C1, C4` | 2 | `4700uF` | `CP_Radial_D25.0mm_P10.00mm_SnapIn` | Bulk electrolytic filter capacitor |
| `C9, C12` | 2 | `220uF` | `CP_Radial_D10.0mm_P5.00mm` | Local rail electrolytic decoupling |
| `C10` | 1 | `22uF` | `CP_Radial_D5.0mm_P2.50mm` | Feedback DC-blocking capacitor |
| `C2, C5` | 2 | `10uF` | `CP_Radial_D5.0mm_P2.50mm` | Regulator ADJ ripple rejection capacitor |
| `C14` | 1 | `1uF` | `C_Disc_D5.0mm_W2.5mm_P2.50mm` | Input AC-coupling capacitor |
| `C11` | 1 | `220nF` | `C_Disc_D5.0mm_W2.5mm_P2.50mm` | Zobel network capacitor |
| `C3, C6, C8, C13` | 4 | `100nF` | `C_Disc_D5.0mm_W2.5mm_P2.50mm` | High-frequency bypass capacitor |
| `D1` | 1 | `GBU4A` | `Diode_Bridge_Vishay_GBU` | Single-phase bridge rectifier |
| `D2–D9` | 8 | `1N4007` | `D_DO-41_SOD81_P10.16mm_Horizontal` | Protection & flyback clamp diodes |
| `F1, F2` | 2 | `T2AL250V` | `Fuseholder_Cylinder-5x20mm_Schurter_0031_8201` | 5×20 mm fuse holder + 2 A slow-blow fuse |
| `J1` | 1 | `15-0-15 Vrms` | `TerminalBlock_Phoenix_MKDS-1,5-3_1x03_P5.00mm` | 3-pin AC power input terminal block |
| `RV1` | 1 | `10K` | `TerminalBlock_Phoenix_MKDS-1,5-3_1x03_P5.00mm` | 3-pin external potentiometer terminal block |
| `LS1` | 1 | `Speaker - 8Ω` | `TerminalBlock_Phoenix_MKDS-1,5-2_1x02_P5.00mm` | 2-pin speaker output terminal block |
| `J3` | 1 | `3.5mm Audio` | `Jack_3.5mm_CUI_SJ1-3525N_Horizontal` | Stereo 3.5 mm TRS audio input jack |
| `R10` | 1 | `1R` | `R_Axial_DIN0516_L15.5mm_D5.0mm_P25.40mm` | Zobel damping resistor (high wattage) |
| `R1, R4` | 2 | `120R` | `R_Axial_DIN0309_L9.0mm_D3.2mm_P15.24mm` | Regulator reference resistor |
| `R2, R3` | 2 | `1K5` | `R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm` | Regulator voltage-set resistor |
| `R5, R6` | 2 | `1K` | `R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm` | Stereo-to-mono summing resistors |
| `R7, R8` | 2 | `22K` | `R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm` | Input bias & feedback resistors |
| `R9` | 1 | `680R` | `R_Axial_DIN0207_L6.3mm_D2.5mm_P10.16mm` | Gain-setting resistor |
| `U1` | 1 | `LM317` | `TO-220-3_Vertical` | Positive adjustable linear regulator |
| `U2` | 1 | `LM337` | `TO-220-3_Vertical` | Negative adjustable linear regulator |
| `U3` | 1 | `TDA2030` | `TO-220-5_P3.4x3.7mm_StaggerOdd_Lead3.8mm` | 14 W–18 W Hi-Fi audio power amplifier IC |
