<h1 align="center">Javier Guerrero Solís</h1>

<p align="center">
Biomedical engineer and independent researcher in Málaga, Spain. I check what medical-device standards and design rules
actually guarantee, using proofs, circuit simulation and open clinical data. Every project starts with a pass/fail
criterion written before the analysis, and I publish the ideas that fail along with the ones that work.
</p>

<p align="center">
  <a href="https://jguerrerosolis.github.io"><b>Website</b></a> ·
  <a href="https://orcid.org/0009-0003-9755-0120">ORCID</a> ·
  <a href="mailto:j.guerrerosolis.research@gmail.com">Email</a>
</p>

---

<h2 align="center"><a href="https://github.com/jguerrerosolis/iec-60601-2-25-st-fidelity">iec-60601-2-25-st-fidelity</a></h2>

<p align="center">
  <a href="https://github.com/jguerrerosolis/iec-60601-2-25-st-fidelity">
    <img src="assets/st-impulse-map.png" width="100%"
         alt="Measured ST level of a +200 microvolt elevation after a beat-gated median filter, by heart rate and ST-T duration. The elevation is erased at heart rates up to 40 to 90 beats per minute, depending on the ST-T duration.">
  </a>
</p>

<p align="center">
When is the IEC 60601-2-25 impulse test enough to protect the ST segment? An exact bound for linear baseline filters,
counterexamples for beat-gated methods, and an evaluation on 600 PTB-XL records that one script reproduces.
<br />
<a href="https://doi.org/10.5281/zenodo.24720864"><img src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24720864-blue?style=flat-square" alt="Zenodo DOI 10.5281/zenodo.24720864"></a>
</p>

### Other work

- [**biomedical-kill-tests**](https://github.com/jguerrerosolis/biomedical-kill-tests) · Ten device ideas run against a kill criterion fixed in advance, each with its script, its numbers and the reason it failed.
- **ecg-overload-recovery** · Recovery time of a 3.3 V ECG front-end after an overload pulse: closed-form bounds, LTspice and MIT-BIH. The usual τ·ln(V/V_tol) rule turns out not to bound it in either direction. *Coming soon.*
- **microwave-muscle-compression** · Whether a microwave antenna can sense deep muscle compression in a lying patient, with finite elements, openEMS and Cramér-Rao bounds. *Coming soon.*
