# Taeyoun Kim (김태연)

Undergraduate researcher at the **Signal Augmented Intelligence Lab (SAI Lab)**, Hanshin University.
I find and correct signal errors in low-cost Wi-Fi sensing, and build sensing systems from board firmware to the model.
Interested in audio source separation and spatial audio.

[Email](mailto:composedly13@hs.ac.kr) | [ORCID](https://orcid.org/0009-0003-3921-6386) | [Hugging Face](https://huggingface.co/TaeyounKim)

## Research

<table>
<tr>
<td width="38%"><a href="https://github.com/composedly13/ESP32-CSI-TimingPitfalls"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/clock-step-dark.png"><img src="assets/clock-step-light.png" width="100%" alt="The clock of one board jumps by 56 ms while the share of filled slots stays near 100%"></picture></a></td>
<td valign="top"><b>Silent SNTP Clock Steps and Spurious Inter-Node Correlation from Zero-Filled Gaps in Multi-Node ESP32 Wi-Fi Channel State Information</b><br>
<sub>Taeyoun Kim. Preprints.org, 2026.</sub><br><br>
Board clocks set over the network jumped by <b>4 to 101 ms</b> in the middle of a recording while the usual quality check still read 99.8% or more. Filling empty slots with zeros also makes the boards of an empty room look correlated (up to 0.306).<br><br>
<a href="https://doi.org/10.20944/preprints202612.2952.v1">Paper</a> | <a href="https://github.com/composedly13/ESP32-CSI-TimingPitfalls">Code</a> | <a href="https://doi.org/10.57967/hf/12806">Data</a> | <a href="https://doi.org/10.5281/zenodo.25635324">Code DOI</a> | <a href="https://www.youtube.com/watch?v=t6y8Z1N7fPc">Video</a></td>
</tr>
<tr>
<td width="38%"><a href="https://github.com/composedly13/ESP32-CSI-RippleSign"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sign-rescaling-dark.png"><img src="assets/sign-rescaling-light.png" width="100%" alt="Walking detection AUC rises from 0.389 with the raw signal to 0.822 with sign rescaling"></picture></a></td>
<td valign="top"><b>Frame-Preserving Correction of Random Ripple Sign Inversion in ESP32 Wi-Fi Channel State Information for Device-Free Human Motion Sensing</b><br>
<sub>Taeyoun Kim. Preprints.org, 2026.</sub><br><br>
With the two-antenna router studied, the ripple in ESP32 Wi-Fi CSI flips its sign at random from frame to frame, which weakens motion detection. Rescaling the flipped frames keeps every frame and raises walking detection from <b>0.389 to 0.822</b> AUC (frame-to-frame change).<br><br>
<a href="https://doi.org/10.20944/preprints202612.3149.v1">Paper</a> | <a href="https://github.com/composedly13/ESP32-CSI-RippleSign">Code</a> | <a href="https://doi.org/10.57967/hf/12770">Data</a> | <a href="https://doi.org/10.5281/zenodo.25593950">Code DOI</a> | <a href="https://www.youtube.com/watch?v=BVqrXWy6JRI">Video</a></td>
</tr>
</table>

## Conference papers

<table>
<tr><th align="left" width="412">Paper</th><th align="left" width="162">Venue</th><th align="left" width="120">Role</th><th align="left" width="152">Award</th></tr>
<tr><td><b><a href="https://github.com/composedly13/Showcase/blob/main/safewave/README.md">Wi-Fi, sound and LLM fusion for fall detection</a></b></td><td>DCS Fall 2026</td><td>First author</td><td>Gold Award <img src="assets/badge-gold.png" width="14" height="14" align="absmiddle" alt=""></td></tr>
<tr><td><b><a href="https://github.com/composedly13/Showcase/blob/main/coinflip/README.md">Ripple sign inversion in ESP32 Wi-Fi CSI</a></b></td><td>DCS Fall 2026</td><td>First author</td><td>Bronze Award <img src="assets/badge-bronze.png" width="14" height="14" align="absmiddle" alt=""></td></tr>
<tr><td><b>Spatial semantic segmentation of sound</b></td><td>KSSS Fall 2026</td><td>First author</td><td></td></tr>
<tr><td><b>Design of a multimodal fall detection system</b></td><td>DCS Summer 2026</td><td>Co-author</td><td>Bronze Award <img src="assets/badge-bronze.png" width="14" height="14" align="absmiddle" alt=""></td></tr>
</table>

## Projects

<table>
<tr><th width="66"></th><th align="left" width="300">Project</th><th align="left" width="190">My part</th><th align="left" width="290">Award</th></tr>
<tr>
<td width="66"><a href="https://github.com/composedly13/Showcase/blob/main/drrk/README.md"><img src="assets/drrk.png" width="40" height="40" alt="Drrk logo"></a></td>
<td><b><a href="https://github.com/composedly13/Showcase/blob/main/drrk/README.md">Drrk</a></b><br>Spots airport jams by luggage rattle</td>
<td>Team lead<br>Sensing, data, model</td>
<td>Grand Prize <img src="assets/badge-grand.png" width="14" height="14" align="absmiddle" alt=""><br>RAIL x AIR Hackathon</td>
</tr>
<tr>
<td width="66"><a href="https://github.com/composedly13/Aitkoo"><img src="assets/aitkoo.png" width="40" height="40" alt="Aitkoo logo"></a></td>
<td><b><a href="https://github.com/composedly13/Aitkoo">Aitkoo</a></b><br>Camera-free fall alerts for hospitals</td>
<td>Team lead<br>Firmware, CSI, model</td>
<td>Top Excellence Award <img src="assets/badge-top.png" width="14" height="14" align="absmiddle" alt=""><br>AI Hack Camp</td>
</tr>
<tr>
<td width="66"><a href="https://github.com/composedly13/GoNoGo"><img src="assets/gonogo.png" width="40" height="40" alt="GoNoGo logo"></a></td>
<td><b><a href="https://github.com/composedly13/GoNoGo">GoNoGo</a></b><br>Keeps Matter automations from clashing</td>
<td>Team lead<br>Firmware, tracing</td>
<td>Excellence Award <img src="assets/badge-excellence.png" width="14" height="14" align="absmiddle" alt=""><br>Matter AX Sprint</td>
</tr>
<tr>
<td width="66"><a href="https://github.com/composedly13/Showcase/blob/main/safewave/README.md"><img src="assets/safewave.png" width="40" height="40" alt="SafeWave logo"></a></td>
<td><b><a href="https://github.com/composedly13/Showcase/blob/main/safewave/README.md">SafeWave</a></b><br>Notices a fall by Wi-Fi and sound</td>
<td>Team lead<br>Firmware, CSI, model</td>
<td>Gold <img src="assets/badge-gold.png" width="14" height="14" align="absmiddle" alt=""> Silver <img src="assets/badge-silver-trophy.png" width="14" height="14" align="absmiddle" alt=""> Bronze <img src="assets/badge-bronze.png" width="14" height="14" align="absmiddle" alt=""><br>DCS Fall, AI·SW Festival, DCS Summer</td>
</tr>
<tr>
<td width="66"><a href="https://github.com/composedly13/Showcase/blob/main/coinflip/README.md"><img src="assets/coinflip.png" width="40" height="40" alt="Coinflip logo"></a></td>
<td><b><a href="https://github.com/composedly13/Showcase/blob/main/coinflip/README.md">Coinflip</a></b><br>Shows the CSI ripple flips like a coin</td>
<td>First author<br>Firmware, data, analysis</td>
<td>Bronze Award <img src="assets/badge-bronze.png" width="14" height="14" align="absmiddle" alt=""><br>DCS Fall</td>
</tr>
<tr>
<td width="66"><a href="https://github.com/composedly13/Showcase/blob/main/tokenrobber/README.md"><img src="assets/tokengangdo.png" width="40" height="40" alt="TokenRobber logo"></a></td>
<td><b><a href="https://github.com/composedly13/Showcase/blob/main/tokenrobber/README.md">TokenRobber</a></b><br>Predicts a coding agent's next action</td>
<td>Team member<br>Qwen3-0.6B distillation</td>
<td>Sponsor Award <img src="assets/badge-special.png" width="14" height="14" align="absmiddle" alt=""><br>AI·SW Digital Competition</td>
</tr>
<tr>
<td width="66"><a href="https://github.com/composedly13/Banjak"><img src="assets/banjak.png" width="40" height="40" alt="Banjak logo"></a></td>
<td><b><a href="https://github.com/composedly13/Banjak">Banjak</a></b><br>Turns alarms and knocks into light</td>
<td>Solo (course)<br>Firmware, server, model</td>
<td>-</td>
</tr>
<tr>
<td width="66"><a href="https://github.com/composedly13/Another"><img src="assets/another.png" width="40" height="40" alt="Another logo"></a></td>
<td><b><a href="https://github.com/composedly13/Another">Another</a></b><br>Compares hiring news with job ads</td>
<td>Team member (course)<br>Pipeline, analysis, report</td>
<td>-</td>
</tr>
</table>

---

**한국어 요약**

한신대학교 신호 증강 지능 연구실(SAI Lab) 학부연구생입니다. 와이파이 채널 상태 정보(CSI)와 소리를 다루며, 센서에서 모델로 가는 길에 생기는 신호 오류를 찾아 바로잡는 연구를 합니다. 앞으로는 음원 분리와 공간 음향을 연구하려 합니다.
