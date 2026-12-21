# Taeyoun Kim (김태연)

Undergraduate researcher at the **Signal Augmented Intelligence Lab (SAI Lab)**, Hanshin University.
I build sensing systems from end to end: firmware on the board, data collection, signal analysis and the model.
Interested in audio source separation and spatial audio.

[composedly13@hs.ac.kr](mailto:composedly13@hs.ac.kr) | [Hugging Face](https://huggingface.co/TaeyounKim)

## Projects

<table>
<tr>
<td width="50%" valign="top">
<p align="center"><img src="assets/gonogo.png" width="72" height="72" alt="GoNoGo logo"><br>
<b><a href="https://github.com/composedly13/GoNoGo">GoNoGo</a></b><br>
<sub>AI@Home Matter AX Sprint 2026, Excellence Award</sub></p>
<p>Keeps Matter automations from fighting over one light. Each command is traced to its controller, and an NPU model scores the risk of a repeat.</p>
<p><b>My part:</b> team lead; Matter light firmware, command-source tracing and the sensor nodes.</p>
<p><code>Matter</code> <code>ESP32-S3</code> <code>nRF54LM20B</code> <code>Raspberry Pi 5</code><br>
<sub>Public: firmware, hub, model and hardware test records.</sub></p>
</td>
<td width="50%" valign="top">
<p align="center"><img src="assets/aitkoo.png" width="72" height="72" alt="Aitkoo logo"><br>
<b><a href="https://github.com/composedly13/Aitkoo">Aitkoo</a></b><br>
<sub>AI Hack Camp 2026, Top Excellence Award</sub></p>
<p>Camera-free fall alerts for hospital beds. The Wi-Fi channel state information (CSI) around the bed tells lying, moving and falling apart.</p>
<p><b>My part:</b> team lead; CSI collection, firmware, model architecture and fall data analysis.</p>
<p><code>Wi-Fi CSI</code> <code>ESP32-S3</code> <code>TFLite</code> <code>Raspberry Pi 5</code><br>
<sub>Public: firmware, model, service and evaluation code.</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<p align="center"><img src="assets/drrk.png" width="72" height="72" alt="Drrk logo"><br>
<b><a href="https://github.com/composedly13/Drrk">Drrk</a></b> <code>private</code><br>
<sub>내일路 Hackathon 2026, Grand Prize</sub></p>
<p>Counts luggage carriers by the rattle of their wheels, picked up by contact microphones, to forecast crowding on Airport Railroad platforms.</p>
<p><b>My part:</b> team lead; contact-microphone sensing, recording, analysis and the model.</p>
<p><code>Contact microphone</code> <code>PyTorch</code> <code>Spring Boot</code><br>
<sub>Private: the code and the dataset are shared on request.</sub></p>
</td>
<td width="50%" valign="top">
<p align="center"><img src="assets/safewave.png" width="72" height="72" alt="SafeWave logo"><br>
<b><a href="https://github.com/composedly13/SafeWave">SafeWave</a></b> <code>private</code><br>
<sub>Capstone design, DCS Fall 2026 Gold Award</sub></p>
<p>Fall detection at home that adds an impact-sound score to the Wi-Fi CSI change measured by five ESP32-S3 boards on the walls.</p>
<p><b>My part:</b> first author of the journal paper; board firmware, CSI recording and analysis.</p>
<p><code>Wi-Fi CSI</code> <code>ESP32-S3</code> <code>YAMNet</code> <code>Raspberry Pi 5</code><br>
<sub>Private until the journal paper is published.</sub></p>
</td>
</tr>
</table>

## 2026

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/timeline-dark.png">
  <img src="assets/timeline-light.png" alt="2026 timeline: four competition awards and four conference papers">
</picture>

<details>
<summary><b>Awards and papers in full</b></summary>

**Awards**

- 2026-12: DCS Fall Conference 2026, student paper competition, **Gold Award** and **Bronze Award** (the first two papers below)
- 2026-10: AI@Home Matter AX Sprint 2026, **Excellence Award** (한국AI스마트홈산업협회장상), team 딸깍, GoNoGo
- 2026-08: 내일路 Hackathon 2026 (RAIL x AIR AI Mobility Hackathon), **Grand Prize** (인천국제공항공사 사장상, 한국철도공사 사장상), team 드르륵, Drrk
- 2026-08: AI·SW-centred University Digital Competition 2026, AI track, **Sponsor Award**, team 토큰강도
- 2026-07: DCS Summer Conference 2026, student paper competition, **Bronze Award**
- 2026-05: AI Hack Camp 2026, **Top Excellence Award** (국립중앙과학관장상), team CSI, Aitkoo
- 2025-02: Hanshin AI Art Coding Hackathon, **Top Excellence Award**

**Papers** (Korean, conference proceedings)

- T. Kim, J. Roh, M. So, D. Lee, Y. Lee, 「독거 노인 낙상 감지 시스템 구현을 위한 Wi-Fi CSI · 음향 도메인의 멀티모달과 LLM 융합 판단 성능 평가」, DCS Fall Conference 2026, pp. 323–324. Gold Award.
- T. Kim, Y. Lee, 「ESP32 기반 Wi-Fi CSI의 리플 부호 반전 분석과 대응 비교」, DCS Fall Conference 2026, pp. 546–547. Bronze Award.
- T. Kim et al., a study of spatial semantic segmentation of sound scenes (DCASE 2026 Task 4), KSSS Fall Conference 2026.
- M. So, T. Kim, J. Roh, D. Lee, Y. Lee, 「WiFi CSI 및 음향 데이터의 멀티모달 융합을 통한 독거노인 낙상 감지 시스템 설계」, DCS Summer Conference 2026. Bronze Award.

</details>

---

**한국어 요약**

한신대학교 신호 증강 지능 연구실(SAI Lab) 학부연구생입니다. 보드 펌웨어부터 데이터 수집, 신호 분석,
모델까지 센싱 시스템을 처음부터 끝까지 만들고, 음원 분리와 공간 음향을 공부하고 있습니다. 2026년에는 와이파이 채널 상태
정보로 병상 낙상을 알리는 Aitkoo(AI Hack Camp 최우수상), 캐리어 바퀴 소리로 공항철도 혼잡을 예측하는 Drrk(내일路 해커톤
대상), Matter 자동화 충돌을 막는 GoNoGo(Matter AX Sprint 우수상), 와이파이와 충격음을 결합한 낙상 감지 SafeWave(캡스톤,
DCS 추계 금상)를 만들었습니다. Drrk와 SafeWave 저장소는 비공개이며, 요청하시면 공유합니다.
