# Taeyoun Kim (김태연)

Undergraduate researcher at the **Signal Augmented Intelligence Lab (SAI Lab)**, Hanshin University.
I find and correct signal errors in low-cost Wi-Fi sensing, and build sensing systems from board firmware to the model.
Interested in audio source separation and spatial audio.

[Email](mailto:composedly13@hs.ac.kr) | [ORCID](https://orcid.org/0009-0003-3921-6386) | [Hugging Face](https://huggingface.co/TaeyounKim)

## Research

<table>
<tr>
<td width="38%" valign="top"><a href="https://github.com/composedly13/ESP32-CSI-TimingPitfalls"><img src="assets/fig-timingpitfalls.png" width="100%" alt="Clock steps of two boards in one recording"></a></td>
<td valign="top"><b>Silent SNTP Clock Steps and Spurious Inter-Node Correlation from Zero-Filled Gaps in Multi-Node ESP32 Wi-Fi Channel State Information</b><br>
<sub>Taeyoun Kim. Preprint, 2026.</sub><br><br>
Board clocks set over the network jumped by <b>4 to 101 ms</b> in the middle of a recording while the usual quality check still read 99.8% or more. Filling empty slots with zeros also makes the boards of an empty room look correlated (up to 0.306).<br><br>
<a href="https://github.com/composedly13/ESP32-CSI-TimingPitfalls">Code</a> | <a href="https://doi.org/10.57967/hf/12806">Data</a> | <a href="https://doi.org/10.5281/zenodo.25635325">Code DOI</a></td>
</tr>
<tr>
<td width="38%" valign="top"><a href="https://github.com/composedly13/ESP32-CSI-RippleSign"><img src="assets/fig-ripplesign.png" width="100%" alt="Walking detection by method: raw 0.389, sign rescaling 0.822"></a></td>
<td valign="top"><b>Frame-Preserving Correction of Random Ripple Sign Inversion in ESP32 Wi-Fi Channel State Information for Device-Free Human Motion Sensing</b><br>
<sub>Taeyoun Kim. Preprint, 2026.</sub><br><br>
With the two-antenna router studied, the ripple in ESP32 Wi-Fi CSI flips its sign at random from frame to frame, which weakens motion detection. Rescaling the flipped frames keeps every frame and raises walking detection from <b>0.389 to 0.822</b> AUC (frame-to-frame change).<br><br>
<a href="https://github.com/composedly13/ESP32-CSI-RippleSign">Code</a> | <a href="https://doi.org/10.57967/hf/12770">Data</a> | <a href="https://doi.org/10.5281/zenodo.25593950">Code DOI</a></td>
</tr>
</table>

## Conference papers

- **Wi-Fi, sound and LLM fusion for fall detection at home**, DCS Fall 2026, first author. <img src="assets/badge-gold.png" width="14" height="14" align="absmiddle" alt=""> Gold Award. [Summary](https://github.com/composedly13/Showcase/blob/main/safewave/README.md)
- **Ripple sign inversion in ESP32 Wi-Fi CSI**, DCS Fall 2026, first author. <img src="assets/badge-bronze.png" width="14" height="14" align="absmiddle" alt=""> Bronze Award. [Summary](https://github.com/composedly13/Showcase/blob/main/coinflip/README.md)
- **Spatial semantic segmentation of sound scenes (DCASE 2026)**, KSSS Fall 2026, first author.
- **Design of a multimodal fall detection system**, DCS Summer 2026, co-author. <img src="assets/badge-bronze.png" width="14" height="14" align="absmiddle" alt=""> Bronze Award.

## Projects

| Project | My part | 2026 award |
|---|---|---|
| <img src="assets/drrk.png" width="20" height="20" align="absmiddle" alt=""> **[Drrk](https://github.com/composedly13/Showcase/blob/main/drrk/README.md)**<br>Counts luggage by the rattle of its wheels to forecast crowding on airport train platforms | Team lead; sensing, recording, model | <img src="assets/badge-grand.png" width="14" height="14" align="absmiddle" alt=""> Grand Prize, RAIL x AIR Hackathon |
| <img src="assets/aitkoo.png" width="20" height="20" align="absmiddle" alt=""> **[Aitkoo](https://github.com/composedly13/Aitkoo)**<br>Camera-free fall alerts for hospital beds, from Wi-Fi CSI | Team lead; firmware, CSI collection, model | <img src="assets/badge-top.png" width="14" height="14" align="absmiddle" alt=""> Top Excellence Award, AI Hack Camp |
| <img src="assets/gonogo.png" width="20" height="20" align="absmiddle" alt=""> **[GoNoGo](https://github.com/composedly13/GoNoGo)**<br>Keeps Matter automations from fighting over one light | Team lead; Matter firmware, command tracing | <img src="assets/badge-excellence.png" width="14" height="14" align="absmiddle" alt=""> Excellence Award, Matter AX Sprint |
| <img src="assets/safewave.png" width="20" height="20" align="absmiddle" alt=""> **[SafeWave](https://github.com/composedly13/Showcase/blob/main/safewave/README.md)**<br>Notices a fall at home from Wi-Fi, sound and a language model | Firmware, Wi-Fi recording, fall model | <img src="assets/badge-silver-trophy.png" width="14" height="14" align="absmiddle" alt=""> Silver Award, AI·SW Festival |
| <img src="assets/tokengangdo.png" width="20" height="20" align="absmiddle" alt=""> **[TokenRobber](https://github.com/composedly13/Showcase/blob/main/tokenrobber/README.md)**<br>Predicts the next action of an AI coding agent with a small model | Qwen3-0.6B distillation | <img src="assets/badge-special.png" width="14" height="14" align="absmiddle" alt=""> Sponsor Award, AI·SW Digital Competition |
| <img src="assets/banjak.png" width="20" height="20" align="absmiddle" alt=""> **[Banjak](https://github.com/composedly13/Banjak)**<br>Shows alarms and knocks at home as light and screens | Solo course project |  |
| <img src="assets/another.png" width="20" height="20" align="absmiddle" alt=""> **[Another](https://github.com/composedly13/Another)**<br>Compares 56,963 hiring news articles with 3,274 job postings | Gap analysis, pipeline, report |  |

---

**한국어 요약**

한신대학교 신호 증강 지능 연구실(SAI Lab) 학부연구생입니다. 와이파이 채널 상태 정보(CSI)와 소리를 다루며, 센서에서 모델로 가는 길에 생기는 신호 오류를 찾아 바로잡는 연구를 합니다. 앞으로는 음원 분리와 공간 음향을 연구하려 합니다.
