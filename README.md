<h1 align="center">Javier Guerrero Solís</h1>

<p align="center">
Biomedical engineer and independent researcher in Málaga, Spain. I check what medical-device standards and design rules actually guarantee, with proofs, circuit simulation and open clinical data, and I publish the ideas that fail next to the ones that work.
</p>

<p align="center">
  <a href="https://jguerrerosolis.github.io"><b>jguerrerosolis.github.io</b></a>&nbsp;&nbsp;
  <a href="https://github.com/jguerrerosolis"><img src="assets/social/github.svg" width="32" height="32" alt="GitHub" align="center"></a>&nbsp;
  <a href="https://orcid.org/0009-0003-9755-0120"><img src="assets/social/orcid.svg" width="32" height="32" alt="ORCID" align="center"></a>&nbsp;
  <a href="mailto:j.guerrerosolis.research@gmail.com"><img src="assets/social/mail.svg" width="32" height="32" alt="Email" align="center"></a>
</p>

<p align="center">
  <a href="https://jguerrerosolis.github.io/#st"><img src="assets/prints/st-fidelity.png" width="12%" alt="Labelled ECG beat before and after the filter: the +200 µV ST elevation is gone afterwards"></a>
  <a href="https://jguerrerosolis.github.io/#kill-tests"><img src="assets/prints/kill-tests.png" width="12%" alt="Chart of the share of its pass line that each of the ten kill tests reached"></a>
  <a href="https://jguerrerosolis.github.io/#overload"><img src="assets/prints/ecg-overload.png" width="12%" alt="Labelled ECG trace clipped at the supply rail by an overload, with the recovery time marked"></a>
  <a href="https://jguerrerosolis.github.io/#microwave"><img src="assets/prints/microwave.png" width="12%" alt="Labelled cross-section of a thigh with skin and fat, muscle, bone and a compressed zone, above an antenna"></a>
  <a href="https://jguerrerosolis.github.io/#oref0"><img src="assets/prints/oref0.png" width="12%" alt="Labelled temp basal cut into 30-min chunks: after a basal change, the last chunk is dropped and counted insulin on board falls below the real value"></a>
  <a href="https://jguerrerosolis.github.io/#bandage"><img src="assets/prints/bandage.png" width="12%" alt="Bandage wave kill test: share of legs within 5 mmHg against its pass line"></a>
  <a href="https://jguerrerosolis.github.io/#catheter"><img src="assets/prints/catheter.png" width="12%" alt="Catheter rings kill test: 94.7 % of withdrawals told apart against a 95 % pass line"></a>
</p>

---

<h2 align="center"><a href="https://github.com/jguerrerosolis/iec-60601-2-25-st-fidelity">IEC 60601-2-25 ST fidelity</a></h2>

<p align="center">
  <a href="https://github.com/jguerrerosolis/iec-60601-2-25-st-fidelity">
    <img src="assets/prints/st-fidelity.png" width="45%" alt="Labelled ECG beat before (grey) and after (red) a beat-gated median filter: the +200 µV ST elevation is gone afterwards">
  </a>
</p>

<p align="center">
When does the electrocardiograph impulse test protect the ST segment? Exact bounds for linear filters, and a beat-gated filter that passes the test while hiding about half of the ST elevations.
<br />
Under review. <a href="https://doi.org/10.5281/zenodo.24720864">Code on Zenodo.</a>
<br /><br />
</p>

### Other work

- [**biomedical-kill-tests**](https://github.com/jguerrerosolis/biomedical-kill-tests) · One collection of ten device ideas, each tested against a kill criterion fixed in advance. For each one: the idea, how it was tested, what came out and why it was abandoned, with the code. · [Site](https://jguerrerosolis.github.io/#kill-tests)
- [**oref0-bugs**](https://github.com/jguerrerosolis/oref0-bugs) · Software bugs in oref0, the open-source algorithm behind OpenAPS, each with a reproduction. The main one: a long temp basal can lose its last 30-minute chunk from insulin on board. Exact loss condition proved in Lean 4, a closed-loop replay of the real code with SMB, and a six-line fix with a regression test. · [Site](https://jguerrerosolis.github.io/#oref0)
- **ecg-overload-recovery** · How long a 3.3 V ECG front-end takes to recover from an overload, with closed-form bounds, LTspice and MIT-BIH. *Coming soon.*
- **microwave-muscle-compression** · Can a microwave antenna under a lying patient sense deep muscle compression? Finite elements, openEMS and Cramér-Rao bounds. *Coming soon.*

<details>
<summary>Citation and reuse</summary>

<br />

Code in these repositories is MIT-licensed unless a repository says otherwise. If you use a result or a figure, please cite the paper or the Zenodo record and link to [jguerrerosolis.github.io](https://jguerrerosolis.github.io).

</details>
