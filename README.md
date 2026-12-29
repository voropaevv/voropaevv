<!--
Profile README for github.com/voropaevv.
The cursor-reactive Matrix implementation runs on GitHub Pages from /docs.
-->

<p align="center">
  <a href="https://voropaevv.github.io/voropaevv/">
    <img src="assets/matrix-profile.svg" alt="Matrix-style Computer Vision Engineer profile for Vlad Voropaev" width="100%" />
  </a>
</p>

<h1 align="center">Vlad Voropaev</h1>

<p align="center">
  <strong>Computer Vision Engineer</strong><br />
  Industrial Video Analytics · Object Detection · Object Tracking · Pose, PPE &amp; Zone Analytics · OCR
</p>

<p align="center">
  I build multi-camera vision systems from dataset design and held-out evaluation through RTSP integration, tracking, pose logic, field iteration, and event evidence
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/thevladvoropaev/"><code>LinkedIn</code></a>
  <a href="https://ieeexplore.ieee.org/document/10467698"><code>IEEE Xplore</code></a>
  <a href="https://voropaevv.github.io/voropaevv/"><code>Portfolio</code></a><br />
  <a href="mailto:thevladvoropaev@gmail.com">Email</a> ·
  <a href="https://voropaevv.github.io/voropaevv/Vlad_Voropaev_Computer_Vision_Engineer_Resume.pdf">Resume (PDF)</a>
</p>

<p align="center">
  <a href="https://voropaevv.github.io/voropaevv/">
    <img src="assets/open-live-version.svg" alt="Open interactive Matrix Computer Vision profile" />
  </a>
</p>

## Selected Impact

- **[Crane operator safety](https://voropaevv.github.io/voropaevv/#work)** — I built a six-camera system that became a paid client customization. Its detector reached **0.920&nbsp;mAP&#64;0.50** on a held-out test set
- **[Roboflow Trackers 2.7.2](https://github.com/roboflow/trackers/releases/tag/2.7.2)** — My **5 merged PRs** fixed numerical errors in OC-SORT and IoU calculations, plus a bug that could give a tracker a perfect score even when it stopped early
- **[RF-DETR 1.14.2](https://github.com/roboflow/rf-detr/releases/tag/1.14.2)** — I fixed a matching bug. A detection exactly at the IoU threshold now counts as a match with or without an unrelated crowd annotation

## Impact Ledger

| Project & role | Contribution & evidence |
| :--- | :--- |
| **Jelluvi**<br>Creator | Built a [browser extension](https://github.com/voropaevv/local-ai-chat-exporter) that exports AI chats to nine formats without uploading them to a server |
| **NeuroQuest**<br>First author | Built the video-to-comic pipeline and presented the [IEEE paper](https://doi.org/10.1109/ACDSA59508.2024.10467698) at ACDSA 2024 |
| **Trackers**<br>OSS contributor | Fixed box area overflow and motion direction errors in OC-SORT ([#695](https://github.com/roboflow/trackers/pull/695), [#704](https://github.com/roboflow/trackers/pull/704)), widened coordinates before overlap calculations ([#696](https://github.com/roboflow/trackers/pull/696), [#700](https://github.com/roboflow/trackers/pull/700)) and rejected misaligned frames before scoring ([#699](https://github.com/roboflow/trackers/pull/699)) |
| **RF-DETR**<br>OSS contributor | Applied the same float32 threshold to boxes and masks with or without crowd annotations. Excluded undefined IoU from matches ([#1970](https://github.com/roboflow/rf-detr/pull/1970)) |

The [Trackers 2.7.2 release notes](https://github.com/roboflow/trackers/releases/tag/2.7.2) list my fixes first under "Contributors". Of the 16 PRs in "What's Changed" by authors other than Borda and bots, 5 were mine

## Industrial Computer Vision

**Crane operator safety vision system**

Owned a six-camera system end to end: built a **1,163-image / 7,499-object** dataset, trained YOLOv8m, and reached **0.932 precision**, **0.878 recall**, **0.920 mAP@0.50**, and **0.707 mAP@0.50:0.95** on a held-out test set. Implemented active-view selection, ByteTrack identities, pose-based wrist-to-pendant association, helmet checks, temporal voting, and saved event evidence; the work became a paid client customization.

**Industrial safety video analytics**

Co-developed modular RTSP analytics for PPE, danger zones, tracking and counting, equipment use, and worker activity. Offline PPE validation reached **0.906 mAP@0.50** and **0.772 mAP@0.50:0.95** on **579 images / 1,748 objects**.

**Multi-camera pilots and low-resolution CCTV**

Reviewed **17,696 CCTV frames from eight camera feeds** and curated **1,156 relevant frames** for a multi-camera industrial pilot, with view-specific zones designed to reduce long-range and duplicate detections. Built a worker-activity prototype using detection, tracking, pose, fixed zones, temporal stabilization, repeat-alert suppression, reason labels, and image/video evidence.

**Image preprocessing at Shtrih-M**

Built an adaptive Bayer-to-RGB preprocessing pipeline in Python and OpenCV for self-service scales. Compared it with the existing pipeline on the same images, keeping the recognizer weights fixed to isolate the effect of preprocessing

## Research to System

**[NeuroQuest — Automatic generation of neurocomics](https://doi.org/10.1109/ACDSA59508.2024.10467698)**

Built an end-to-end RTSP-to-comic system combining detection, tracking, face and action recognition, scene interpretation, language and image generation, and PDF assembly. First author, lead writer, and oral presenter at ACDSA 2024.

`video → perception → scene understanding → narrative → generated comic`

## Open-Source Engineering

**[Jelluvi](https://github.com/voropaevv/local-ai-chat-exporter)** — a local-first browser extension for exporting AI conversations to nine portable formats without telemetry, accounts, or remote rendering, demonstrating TypeScript, browser APIs, testing, and privacy-conscious product engineering.

## Engineering Stack

- **Vision:** object detection, object tracking, multi-camera analytics, pose estimation, PPE and zone analytics, OCR, image preprocessing
- **ML:** Python, PyTorch, OpenCV, Ultralytics YOLO, TensorFlow, ByteTrack, Deep SORT, NumPy
- **Systems:** RTSP, FastAPI, Docker, PostgreSQL, GPU inference, dataset design, held-out evaluation, error analysis

<details>
<summary>Educational and historical public archive</summary>

- [Word Solver CV](https://github.com/voropaevv/words_solver_cv) — personal educational Computer Vision/OCR portfolio artifact
- [Specific questions of data analysis](https://github.com/voropaevv/specific_questions_of_DA)
- [Data science competitions](https://github.com/voropaevv/ds_competitions)
- [Applied information security tasks](https://github.com/voropaevv/applied_tasks_of_information_security)
- [Technical article: computer vision word solver](https://habr.com/ru/articles/576820/)

These repositories preserve earlier learning and public engineering history.

</details>

<p align="center">
  <sub>Vlad Voropaev · Computer Vision Engineer</sub>
</p>
