# QEEG Multi-Band Brain Topography Comparison Analysis

This repository contains a clinical and spatial interpretation framework for evaluating multi-band Quantitative Electroencephalography (QEEG) brain topography maps. The analysis focuses on three primary frequency bands: **Theta (4–8 Hz)**, **Alpha (8–12 Hz)**, and **Beta (12–30 Hz)**, based on absolute power ($\mu\text{V}^2$) distribution.

---

## 🗺️ Topographical Overview

The comparison maps map absolute power across nineteen standard scalp electrode locations (10-20 system), highlighting regional neurophysiological dynamics:

```
          [ Fp1 ]   [ Fp2 ]
      [ F7 ]  [ F3 ] [ Fz ] [ F4 ]  [ F8 ]
      [ T3 ]  [ C3 ] [ Cz ] [ C4 ]  [ T4 ]
      [ T5 ]  [ P3 ] [ Pz ] [ P4 ]  [ T6 ]
              [ O1 ]   [ O2 ]
```

---

## 📊 Band-by-Band Clinical Interpretation

### 1. Theta Band (4–8 Hz): Left-Frontal Hypercoupling & Focal Elevation
* **Spatial Distribution:** Highly localized "hotspot" ($28\text{--}32\,\mu\text{V}^2$) peaking over the left frontal-central region, specifically targeting **F3** and **Cz**. The rest of the cortex exhibits low baseline power ($< 10\,\mu\text{V}^2$), with an isolated mild elevation around the right temporal region (**T4**).
* **Clinical Significance:** * **Cortical Underarousal:** Focal frontal theta elevations in awake adults are frequently associated with localized slowing, characteristic of attentional dysregulation or executive function deficits (e.g., ADHD phenotypes).
  * **Structural/Functional Anomalies:** Because the presentation is asymmetric and highly focal rather than diffuse, it warrants cross-referencing with patient history for localized post-concussive slowing, minor traumatic brain injury (mTBI), or compensatory network loading.

### 2. Alpha Band (8–12 Hz): Intact Posterior Dominant Rhythm (PDR)
* **Spatial Distribution:** Maximum scale saturation (approaching $40\,\mu\text{V}^2$) concentrated entirely over the posterior poles, maximizing symmetrically across the occipital (**O1**, **O2**) and parietal (**Pz**) regions. Frontal and central channels remain well-attenuated.
* **Clinical Significance:**
  * **Thalamocortical Looping:** This represents a classic, highly functional **Posterior Dominant Rhythm (PDR)**. 
  * **State Verification:** The absolute power intensity strongly confirms an **eyes-closed resting state** protocol during this recording segment. The clean boundary between quiet frontal zones and highly reactive occipital zones denotes excellent spatial differentiation and standard thalamic gating mechanisms.

### 3. Beta Band (12–30 Hz): Symmetrical Bilateral Frontal Activation
* **Spatial Distribution:** The global cortical background is uniformly quiet (dark blue, $0\text{--}5\,\mu\text{V}^2$). However, distinct, symmetrical islands of elevated fast-wave power ($15\text{--}18\,\mu\text{V}^2$) emerge over the bilateral frontal quadrants (**F3** and **F4**).
* **Clinical Significance:**
  * **Cognitive Processing & Hyperarousal:** Frontal fast-wave beta activity is an indicator of active mental processing, evaluation, or high-vigilance/anxiety states.
  * **The "Mixed" Frontal Profile:** The concurrent presentation of elevated localized *Theta* (slowing) and elevated *Beta* (hyperarousal) within the same frontal networks suggests a complex neurofunctional profile, often seen when a patient utilizes high cognitive effort/anxiety to compensate for underlying executive underarousal.

---

## 🔍 Analytical Checklist for Clinical Review

| Frequency Band | Key Electrode Sites | Absolute Power Range | Primary Interpretation |
| :--- | :--- | :--- | :--- |
| **Theta (4–8 Hz)** | `F3`, `Cz` | $28	ext{--}32\,\mu	ext{V}^2$ | Focal left-frontal slowing / Executive function inquiry |
| **Alpha (8–12 Hz)** | `O1`, `O2`, `Pz` | $35	ext{--}40\,\mu	ext{V}^2$ | Healthy, robust Posterior Dominant Rhythm (Eyes Closed) |
| **Beta (12–30 Hz)** | `F3`, `F4` | $15	ext{--}18\,\mu	ext{V}^2$ | Symmetrical frontal hyperarousal / Compensatory cognitive effort |

---

## 🛠️ Data & Visualization Specs
* **Metric:** Absolute Power ($P = \mu	ext{V}^2$)
* **Colorbar Scale:** Linear gradient from $0\,\mu	ext{V}^2$ (Deep Blue) to $40\,\mu	ext{V}^2$ (Deep Dark Red).
* **Mapping Framework:** 2D Spline interpolation over a standard spherical head model.
