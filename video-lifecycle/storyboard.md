# Video Storyboard — Formula 1 (`S03-G7`)

> Official SCST1133 storyboard template from [video-lifecycle.html](https://drshahizan.github.io/scst1133/assessments/video-lifecycle.html).  
> **Member 3 (Scenes 6 & 7)** is complete and verified against Canva Slides 6–9. **Members 1, 2, and 4** should replace the `[TODO]` entries below with their final spoken scripts and exact sources before recording.

```text
VIDEO STORYBOARD – S03-G7 – Case study: Formula 1
Language: English   Target length: 5:00 (max 5:00)
```

| Scene | Time | Speaker | Script (what we say) | Visual on screen | Source / credit |
|---|---|---|---|---|---|
| **1** | 0:00–0:20 | All | `[TODO – All]` Introduce video title (*The Data Engineering Lifecycle: From Car Data to Race Strategy*), group code (`S03-G7`, Tech Titans), and each member's name. | **Slide 1:** Title card with group code, all 4 member names, and Carlos Sainz F1 image; each member waves on camera. | Image 1: Formula 1 (2025) |
| **2** | 0:20–0:50 | Member 1 (Seah Jia Xuan) | `[TODO – Member 1]` Explain what the data engineering lifecycle is (5 stages) and introduce Formula 1 as our case study and why telemetry data matters in racing. | **Slide 2 (`01 / INTRODUCTION`):** Speaker in corner PiP box + speaker name badge; F1 challenge, telemetry overview, 5-stage bar, and circuit photo. | Image 2: Wikipedia (Formula One) |
| **3** | 0:50–1:30 | Member 1 (Seah Jia Xuan) | `[TODO – Member 1]` **Stage 1 – Generation:** Explain where raw F1 data is created (car sensors, driver inputs, trackside systems: speed/acceleration, tyre & brake temperatures, engine & GPS). | **Slide 3 (`02 / STAGE 1`):** Speaker in PiP; 3 data-generation cards and Red Bull F1 tyre smoke photo. | Image 3: Tayaria (n.d.); `[TODO – Member 1 add factual sources]` |
| **4** | 1:30–2:00 | Member 2 (Siti Nuraishah) | `[TODO – Member 2]` **Stage 2 – Storage:** Explain how F1 stores telemetry and historical race records (database, data lake, historical storage on Amazon S3). | **Slide 4/5 (`03 / STAGE 2`):** Speaker in PiP + speaker name badge; Database, Data Lake, and Historical Storage cards. | `[TODO – Member 2 add factual & visual sources]` |
| **5** | 2:00–2:35 | Member 2 (Siti Nuraishah) | `[TODO – Member 2]` **Stage 3 – Ingestion:** Explain how car and track telemetry moves into the data platform for monitoring and processing. | **Slide 4/5 (`04 / STAGE 3`):** Speaker in PiP; 3-step ingestion flow (`01` → `02` → `03`). | Joshi *et al.* (2026) – OpenTyreF1; `[TODO – Member 2 confirm full citation]` |
| **6** | 2:35–3:11 | Member 3 (Amir Mujahid) | **Stage 4 – Transformation (Slides 6–7 · ~36 s):** *(Slide 6)* "Once the cloud stores and streams raw car data, Stage 4, Transformation, cleans and reshapes it. Pipelines align 300 sensors, fix radio gaps, and drop crash laps. AWS then combines live feeds with over 70 years of history." *(Slide 7)* "See how AWS turns raw signals into clear answers. Live speed, cornering, and weather feeds become this simple tyre-life bar on TV. Ferrari also matches pit videos to car data within 90 seconds, up to 80% faster." | **Slide 6 (`05 / STAGE 4`):** Speaker in bottom-right PiP + name badge; 3 cards (`1. CLEAN & ALIGN`, `2. COMBINE`, `3. RESHAPE`) + 5-node AWS transformation pipeline diagram. **Slide 7 (`06 / STAGE 4 · REAL F1 EXAMPLE`):** Raw Data → `Powered by AWS · MACHINE LEARNING` → zoomed Bottas `TYRE PERFORMANCE` (`100%→0%`) TV graphic + Ferrari pit review. | Amazon Web Services (2026); Formula 1 (2019); Ludovici (2025); McLaren Racing (2025); Mercedes-AMG PETRONAS F1 Team (2022); Smedley *et al.* (2020); F1 & AWS logos; original Slide 6 diagram |
| **7** | 3:11–3:47 | Member 3 (Amir Mujahid) | **Stage 5 – Serving (Slides 8–9 · ~36 s):** *(Slide 8)* "Next, Stage 5, Serving, delivers prepared data for analytics, machine learning, and live applications. Engineers monitor live dashboards, while strategists time pit stops. Broadcasters also display live graphics so fans follow every battle." *(Slide 9)* "Mercedes exchanges about 11 terabytes a weekend, reaching its UK factory in 10 milliseconds in Europe. On TV, AWS serves pit predictions in under half a second for over 820 million fans. This relies on Security protecting data and Orchestration keeping pipelines in order." | **Slide 8 (`07 / STAGE 5`):** Speaker in bottom-right PiP; `SERVING LAYER` 3-pillar hub (`LIVE ANALYTICS`, `MACHINE LEARNING`, `LIVE TV & APPS`) connected via Red/Amber/Green arrows to `RACE ENGINEERS`, `STRATEGY TEAMS`, and `FANS & BROADCASTERS`. **Slide 9 (`08 / STAGE 5 · REAL F1 IMPACT`):** `F1 Car → Pit Wall → UK Factory` schematic (`10 ms`, `~11 TB`) + zoomed `PIT STRATEGY BATTLE` TV graphic (`< 500 ms`, `820M+`) + Bridge to Undercurrents. | Amazon Web Services (2026); Figdor and Syschikov (2020); Haschemi *et al.* (2025); Mercedes-AMG PETRONAS F1 Team (2022); Reis and Housley (2022); F1 & AWS logos; original Slides 8 & 9 diagrams |
| **8** | 3:47–4:40 | Member 4 (Nur Amni Najiha) | `[TODO – Member 4]` **Undercurrents & Conclusion:** Explain **Security** (protecting sensitive team telemetry via encryption & access control) and **Orchestration** (coordinating F1 pipelines in exact order & recovering from failure), linked back to the F1 stages, then wrap up with the conclusion. | **Slide 10 (`09 / UNDERCURRENTS`):** Speaker in PiP + name badge; Security & Orchestration cards and Conclusion banner. | Reis and Housley (2022); `[TODO – Member 4 add any extra F1 sources]` |
| **9** | 4:40–5:00 | — | *(No voiceover — fade out background music cleanly)* | **Slide 11 (`10 / REFERENCES`):** Hide PiP webcam box; display full Sources & Image Credits slide. | All verified Harvard (UTM) references and image/logo credits listed on Slide 11 |

---

## Pacing Check (Max 5:00)

- **Intro + Title (Scenes 1–2):** `0:00–0:50` (50 s)
- **Member 1 (Scene 3):** `0:50–1:30` (40 s; 70 s combined with Scene 2)
- **Member 2 (Scenes 4–5):** `1:30–2:35` (65 s)
- **Member 3 (Scenes 6–7):** `2:35–3:47` (72 s — verified `152` words at ~130 WPM)
- **Member 4 (Scene 8):** `3:47–4:40` (53 s)
- **Credits (Scene 9):** `4:40–5:00` (20 s)
- **Total:** **5:00** *(adjust final chapter timestamps in [youtube-description.md](youtube-description.md) to match your edited MP4 before uploading)*
