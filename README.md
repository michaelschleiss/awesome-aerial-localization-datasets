# Awesome Aerial Localization Datasets [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

A curated list for **aerial/UAV visual localization, VPR, and terrain‑relative navigation (TRN)**, plus supporting VO/SLAM datasets.
Each dataset appears once with compact tags; scale/size is in prose.
For 6‑DoF datasets, a short GT source note is included in prose.

## Contents

- [Legend](#legend)
- [Retrieval / VPR (2-3 DoF)](#retrieval--vpr-2-3-dof)
- [Visual Localization / TRN (6 DoF)](#visual-localization--trn-6-dof)
- [Vector-map Localization (UAV↔map)](#vector-map-localization-uavmap)
- [VO / SLAM](#vo--slam)
- [FPV Drone Racing](#fpv-drone-racing)
- [Novel Sensing Modalities](#novel-sensing-modalities)
- [Benchmarks / Surveys](#benchmarks--surveys)
- [Planetary / Analog](#planetary--analog)
- [Announced (not yet released)](#announced-not-yet-released)
- [Related (out of scope)](#related-out-of-scope)

## Legend

- **Task:** <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>VO/SLAM</kbd>
- **DoF:** <kbd>2-3DoF</kbd> <kbd>6DoF</kbd> <kbd>6DoF-traj</kbd>
- **Realism:** <kbd>real</kbd> <kbd>synth</kbd> <kbd>hybrid</kbd>
- **Query↔Ref:** <kbd>UAV↔sat</kbd> <kbd>UAV↔ortho+DSM</kbd> <kbd>UAV↔LoD</kbd> <kbd>aircraft↔ortho+DSM</kbd> <kbd>space↔sat</kbd> <kbd>UAV↔map</kbd>
- **Modalities:** <kbd>RGB</kbd> <kbd>RGB+IMU</kbd> <kbd>RGB+LiDAR</kbd> <kbd>RGB+LiDAR+IMU</kbd> <kbd>thermal</kbd> <kbd>events</kbd> <kbd>SAR</kbd> <kbd>SPAD</kbd>
---

## Retrieval / VPR (2-3 DoF)

### Real‑world

- **University‑1652** (ACM MM 2020) — drone↔satellite benchmark over 72 universities (also includes ground images). Drone views are rendered from Google Earth 3D models.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>hybrid</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2002.12186) · [\[ACM\]](https://dl.acm.org/doi/10.1145/3394171.3413896) · [\[Project\]](https://github.com/layumi/University1652-Baseline)<br>

- **Boson‑Nighttime** (IROS 2023) — nighttime thermal UAV queries matched to RGB satellite tiles, ~50k pairs.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2306.02994) · [\[IEEE\]](https://ieeexplore.ieee.org/document/10342068) · [\[Project\]](https://github.com/arplaboratory/satellite-thermal-geo-localization)<br>

- **Thermal‑UAV / SCC‑Loc** (arXiv 2026) — multi‑temporal nadir thermal UAV sequences (DJI Matrice 4T, Changsha) matched to satellite orthophoto + DSM references, 11.9k images.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2604.03120) · [\[Project\]](https://github.com/FloralHercules/SCC-Loc) · [\[Dataset\]](https://huggingface.co/datasets/FloralHercules/Thermal-UAV)<br>

- **M3T‑UAV** (IEEE GRSM 2026) — aligned UAV visible / UAV infrared / satellite‑map triplets across varied scenes and time gaps, with DEMs. Partial release: a training subset and the full test set.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd> <kbd>thermal</kbd><br>
  [\[IEEE\]](https://doi.org/10.1109/mgrs.2026.3693921) · [\[Project\]](https://github.com/JinHaiXu0322/M3T-UAV) · [\[Dataset\]](https://pan.baidu.com/s/1QLIX-fV52vjsi-0Pz8_idw?pwd=bbmw)<br>

- **FoundLoc / Nardo‑Air** (arXiv 2023) — UAV trajectories with satellite refs for GNSS‑denied localization; seasonal/lighting changes.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB+IMU</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2310.16299) · [\[Project\]](https://anyloc.github.io/FoundLoc/) · [\[Code\]](https://github.com/AnyLoc/AnyLoc) · [\[Dataset\]](https://drive.google.com/drive/u/1/folders/1CweSoePAxo7znoHMJmy5Ntn3CJqQrZ_u)<br>

- **SUES‑200** (TCSVT 2023) — multi‑height UAV↔satellite retrieval over 200 urban locations, 24k images.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2204.10704) · [\[IEEE\]](https://ieeexplore.ieee.org/document/10054158) · [\[Project\]](https://github.com/Reza-Zhu/SUES-200-Benchmark)<br>

- **AerialVL** (RA‑L 2024) — 11 UAV sequences (~70 km) with satellite patches; retrieval + alignment + VO; 18k images.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>VO/SLAM</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB+IMU</kbd><br>
  [\[IEEE\]](https://doi.org/10.1109/LRA.2024.3441491) · [\[Project\]](https://github.com/hmf21/AerialVL)<br>

- **DenseUAV** (TIP 2024) — low‑altitude nadir UAV↔satellite over 14 campuses, 27k images.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2201.09201) · [\[IEEE\]](https://ieeexplore.ieee.org/document/10376356) · [\[Project\]](https://github.com/Dmmm1997/DenseUAV)<br>

- **EarthLoc** (CVPR 2024) — ISS astronaut photos localized by retrieval against a global Sentinel‑2 database.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>space↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2403.06758) · [\[CVF\]](https://openaccess.thecvf.com/content/CVPR2024/html/Berton_EarthLoc_Astronaut_Photography_Localization_by_Indexing_Earth_from_Space_CVPR_2024_paper.html) · [\[Project\]](https://github.com/gmberton/EarthLoc)<br>

- **IML‑Net / ZHcity750** (Remote Sensing 2024) — multi‑domain drone↔satellite retrieval (Harbin + Zurich) with multi‑temporal satellite views.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[MDPI\]](https://www.mdpi.com/2072-4292/16/7/1249)<br>

- **SatLoc** (Remote Sensing 2025) — SatLoc dataset for UAV↔satellite localization in GNSS‑denied environments (plus SatLoc‑Fusion baseline).<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[MDPI\]](https://www.mdpi.com/2072-4292/17/17/3048) · [\[Project\]](https://github.com/ameth64/SatLoc) · [\[Dataset\]](https://pan.quark.cn/s/1cdf996537cc) (code yYuP)<br>

- **UAV‑VisLoc** (arXiv 2024) — sequential UAV↔satellite localization: 15k images in 30 flights (21 real over China, 9 cropped from OpenAerialMap orthoimages on six continents), 118k+ satellite tiles, RGB + infrared.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>hybrid</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2405.11936) · [\[Project\]](https://github.com/IntelliSensing/UAV-VisLoc) · [\[Dataset\]](https://zenodo.org/records/24442075)<br>

- **AnyVisLoc** (CVPR Findings 2026) — low‑altitude multi‑view UAV queries with satellite + local 2.5D references; 20k images. Its benchmark also covers prior datasets and introduces the PDM@K metric.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2503.10692) · [\[Project\]](https://github.com/UAV-AVL/Benchmark)<br>

- **AstroLoc** (ICCV 2025) — APL training corpus (300k footprint‑labeled astronaut photos) and extended eval sets.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>space↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2502.07003) · [\[Project\]](https://astro-loc.github.io/)<br>

- **LASED** (RA‑L 2025) — Estonia aerial VPR with orthophoto references and strong seasonal/year gaps; 1M images.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2507.15089) · [\[Project\]](https://github.com/ipapap/Visual-Place-Recognition-for-Large-Scale-UAV-Applications)<br>

- **CAEVL** (WACV 2026) — high‑altitude UAV↔satellite retrieval with non‑nadir views and artifacts.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2512.02737) · [\[Project\]](https://tristan-amadei.github.io/caevl) · [\[Dataset\]](https://zenodo.org/records/19223815) (password by email)<br>

- **ThermalGen satellite‑aerial RGB‑T** (NeurIPS 2025) — aligned thermal and satellite map mosaics (DJI day, Bosonplus day/night, Boson night) for thermal↔satellite training and localization.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2509.24878) · [\[Project\]](https://xjh19971.github.io/ThermalGen) · [\[Dataset\]](https://huggingface.co/datasets/xjh19972/ThermalGen-Dataset)<br>

- **AE‑VPR (QD01/QD02)** (arXiv 2026) — nadir UAV queries over rural Qingdao at 100–650 m (814 + 470 images) with multi‑date satellite maps; two synthetic sets (CT01/02) included.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2602.23872) · [\[Project\]](https://github.com/VictoireWood/AE-VPR) · [\[Dataset\]](https://pan.baidu.com/s/1BkaELLkf6qgfYrB-U-h4dQ?pwd=3vbh)<br>

- **AirLock+** (WACV 2026) — 7 flights over Austin (21.5 km, 118–452 m) with nadir video, per‑frame GPS and aligned Mapbox/OSM/NAIP maps; car GPS for target geolocation on five. No camera orientation.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[CVF\]](https://openaccess.thecvf.com/content/WACV2026/papers/Deng_AirLock_Scaling_UAV-to-Satellite_Image_Registration_for_Target_Geolocalization_and_Geospatial_WACV_2026_paper.pdf) · [\[Project\]](https://airlock-wacv2026.github.io/) · [\[Dataset\]](https://huggingface.co/datasets/zhiyundeng/AirLock-WACV2026)<br>

- **MAFS / SWA‑PF** (arXiv 2025) — multi‑altitude (100–500 m) UAV flight segments with GPS and semantic satellite maps; only 3 of 15 sites released so far (4 GB, password 8888).<br>
  <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2509.13795) · [\[Project\]](https://github.com/YuanJiayuuu/SWA-PF) · [\[Dataset\]](https://pan.baidu.com/s/1mAgo7E3PUKMRWt2XhnNSNQ?pwd=8888)<br>

- **XIAN‑Visloc** (ISPRS J. 2026) — 21 DJI flights (81 km, 9.9k images) over Xi'an and Weinan matched to Google satellite maps; two Weinan flights held out for testing. GT: GPS.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[ISPRS\]](https://doi.org/10.1016/j.isprsjprs.2026.04.054) · [\[Project\]](https://github.com/VERYBC/UCVL) · [\[Dataset\]](https://huggingface.co/datasets/VERYBC/XIAN_Visloc)<br>

- **Thermal‑Oblique / ScalLoc** (arXiv 2026) — oblique thermal UAV sequences (day/night, 150–250 m, 216 sequences, 28k frames) localized on 2D satellite maps; gated download.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2610.14866) · [\[Project\]](https://github.com/FloralHercules/ScalLoc) · [\[Dataset\]](https://huggingface.co/datasets/FloralHercules/Thermal-Oblique)<br>

- **IR‑VL328** (Chin. J. Aeronaut. 2026) — nighttime infrared UAV↔visible satellite retrieval over 328 scenes of one Nanjing campus.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2511.02489) · [\[DOI\]](https://doi.org/10.1016/j.cja.2026.104451) · [\[Project\]](https://github.com/liutao23/ODGNNLoc) · [\[Dataset\]](https://huggingface.co/datasets/happyPHD/IR-VL328)<br>

- **RealUAV (SAVL)** (Remote Sensing 2025) — 15 UAV flight sequences at 200 m (24 km, 6,044 localization instances, 7 scene types) matched to georeferenced satellite imagery. Request by academic email.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[MDPI\]](https://doi.org/10.3390/rs17142408) · [\[Project\]](https://github.com/Arancew/RealUAV)<br>

- **ContinuScenes** (NeurIPS 2026) — near‑nadir UAV images with aligned georeferenced maps: two re‑annotated UAV‑VisLoc scenes (1,506 images) and two Swiss scenes, Zurich and Zuchwil (6,364). Poses: position and heading.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2611.29276) · [\[Project\]](https://github.com/ZhouWeikun/Continuloc) · [\[Dataset\]](https://huggingface.co/datasets/wk666/ContinuScenes)<br>

- **Aalto SIVL** (RA‑L 2022) — aligned overhead images of the same areas across months and years, for training season‑invariant UAV‑to‑map matching. Not flight data: Google Earth images cannot be redistributed, so you re‑export them by hand from the provided placemarks.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2110.01967) · [\[IEEE\]](https://doi.org/10.1109/LRA.2022.3191038) · [\[Project\]](https://github.com/aalto-intelligent-robotics/sivl)<br>

### Synthetic / digital‑twin / game

- **VDUAV** (Sensors 2024) — digital‑twin nadir UAV↔satellite retrieval from real 3D city models, 12k images.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>synth</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[MDPI\]](https://www.mdpi.com/1424-8220/24/21/6905)<br>

- **GTA‑UAV / Game4Loc** (AAAI 2025) — game‑rendered UAV↔satellite benchmark with large viewpoint/appearance variation.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>synth</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2409.16925) · [\[AAAI\]](https://ojs.aaai.org/index.php/AAAI/article/view/32409) · [\[Project\]](https://yux1angji.github.io/game4loc)<br>

- **KoSim‑GL** (Electronics 2026) — AirSim UAV↔satellite benchmark over Daejeon, 100–600 m, nadir + 4 oblique cameras; 2.45M drone images.<br>
  <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>synth</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[MDPI\]](https://www.mdpi.com/2079-9292/15/12/2720) · [\[Project\]](https://github.com/ahn-heejin/KoSim-GL) · [\[Dataset\]](https://huggingface.co/datasets/hhhuugging/KoSim-GL)<br>

---

## Visual Localization / TRN (6 DoF)

### Real / Hybrid

- **AirLoc** (arXiv 2023) — aerial‑to‑ground 6‑DoF localization via render‑and‑compare; 1.4k queries with day/night, textured mesh reference. GT: SfM.<br>
  <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>real</kbd> <kbd>UAV↔mesh</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2302.06287) · [\[Project\]](https://github.com/Choyaa/Render2Loc) · [\[Dataset\]](https://1drv.ms/f/s!Annq4fi6Z184gmgK5KEFVgOft0Yr?e=wAVKn9)<br>

- **CrossLoc** (CVPR 2022) — real + rendered aerial queries localized to geodata references. GT: SfM (real) / exact (synth).<br>
  <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>hybrid</kbd> <kbd>UAV↔ortho+DSM</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2112.09081) · [\[CVF\]](https://openaccess.thecvf.com/content/CVPR2022/html/Yan_CrossLoc_Scalable_Aerial_Localization_Assisted_by_Multimodal_Synthetic_Data_CVPR_2022_paper.html) · [\[Project\]](https://crossloc.github.io) · [\[Dataset\]](http://datadryad.org/stash/dataset/doi:10.5061/dryad.mgqnk991c)<br>

- **ALTO** (IROS 2022) — helicopter nadir imagery over ~410 km with ortho+LiDAR references. GT: GNSS/INS.<br>
  <kbd>TRN</kbd> <kbd>VPR</kbd> <kbd>6DoF</kbd> <kbd>hybrid</kbd> <kbd>aircraft↔ortho+DSM</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2207.12317) · [\[Project\]](https://github.com/MetaSLAM/ALTO)<br>

- **VPAIR / VP‑Air** (IROS 2022) — high‑altitude aircraft nadir queries over 107 km localized to ortho+DSM; dense depth. GT: GNSS/INS + rendered depth.<br>
  <kbd>TRN</kbd> <kbd>VPR</kbd> <kbd>6DoF</kbd> <kbd>hybrid</kbd> <kbd>aircraft↔ortho+DSM</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2205.11567) · [\[Project\]](https://github.com/AerVisLoc/vpair)<br>

- **LoD‑Loc / Swiss‑EPFL** (NeurIPS 2024) — real UAV queries localized against LoD2/LoD3 city models via wireframe alignment. GT: photogrammetry/SfM.<br>
  <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>hybrid</kbd> <kbd>UAV↔LoD</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2410.12269) · [\[OpenReview\]](https://openreview.net/forum?id=PqlKliEXyJ) · [\[Project\]](https://victorzoo.github.io/LoD-Loc.github.io/)<br>

- **OrthoLoC** (NeurIPS 2025) — UAV↔ortho+DSM localization across 47 regions, 16k images. GT: SfM+RTK.<br>
  <kbd>TRN</kbd> <kbd>VPR</kbd> <kbd>6DoF</kbd> <kbd>hybrid</kbd> <kbd>UAV↔ortho+DSM</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2509.18350) · [\[OpenReview\]](https://openreview.net/forum?id=VcUmuGXhaI) · [\[Project\]](https://deepscenario.github.io/OrthoLoC)<br>

- **Leaving the City (LTC)** (ECCV 2026) — six aerial flights (2022–2024) over unstructured terrain in Germany for cross‑season localization against state orthophotos + DSMs; nadir global‑shutter grayscale camera with GNSS/INS, IMU, barometer, magnetometer and land‑cover masks. GT: GNSS/INS.<br>
  <kbd>TRN</kbd> <kbd>VPR</kbd> <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>aircraft↔ortho+DSM</kbd> <kbd>RGB+IMU</kbd><br>
  [\[Springer\]](https://link.springer.com/chapter/10.1007/978-3-032-37261-1_7) · [\[Project\]](https://ltc.cvg.cit.tum.de/)<br>

- **AerialExtreMatch** (RA‑L 2026) — extreme‑view benchmark; localization set of 264 real UAV queries (DJI M300 RTK) against UAV‑built and satellite DOM/DSM, plus synthetic matching sets. GT: photogrammetric (Render2Loc).<br>
  <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>hybrid</kbd> <kbd>UAV↔ortho+DSM</kbd> <kbd>RGB</kbd><br>
  [\[IEEE\]](https://doi.org/10.1109/LRA.2026.3673915) · [\[Project\]](https://xecades.github.io/AerialExtreMatch/) · [\[Dataset\]](https://huggingface.co/datasets/Xecades/AerialExtreMatch-Localization)<br>

- **AirZoo / AirZoo‑Real** (ECCV 2026) — RTK‑tagged UAV queries with DOM/DSM and satellite references (Changsha). The paper’s synthetic training renders (about 4.5 TB) are on gated Hugging Face, non‑commercial. GT: RTK (translation).<br>
  <kbd>TRN</kbd> <kbd>VPR</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔ortho+DSM</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2604.26567) · [\[Project\]](https://nudt-sawlab.github.io/AirZoo/) · [\[AirZoo‑Real\]](https://huggingface.co/datasets/RingoWRW97/AirZoo-Real) · [\[AirZoo‑Data\]](https://huggingface.co/datasets/choyaa/AirZoo-Data)<br>

- **AerialMegaDepth** (CVPR 2025) — pseudo‑synthetic aerial renders (Google Earth) co‑registered with real MegaDepth ground photos over 137 scenes (~132k images) for aerial‑ground pose and reconstruction. GT: render poses + registration.<br>
  <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>hybrid</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2504.13157) · [\[Project\]](https://aerial-megadepth.github.io/) · [\[Dataset\]](https://huggingface.co/datasets/kvuong2711/aerialmegadepth)<br>

- **SemCityLockeD / SemCityLoc** (ECCV 2026) — low‑altitude urban‑canyon UAV imagery (oblique + nadir) localized against LoD1–LoD3 semantic city models (TUM campus). GT: RTK/GCP‑supported poses. The release so far has images and LoD models but no pose file.<br>
  <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>real</kbd> <kbd>UAV↔LoD</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2606.27444) · [\[Project\]](https://albertchen98.github.io/SemCityLoc/) · [\[Dataset\]](https://huggingface.co/datasets/DevinEaston/SemCityLockeD)<br>

- **ChangAnPark (RIM)** (Knowledge‑Based Systems 2026) — 2,383 real UAV queries against views rendered from an SfM mesh built about a year earlier; vegetation, water and seasonal change. GT: RTK position, orientation from image metadata. Access on manual approval, non‑commercial.<br>
  <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>hybrid</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2607.20116) · [\[Elsevier\]](https://doi.org/10.1016/j.knosys.2026.117027) · [\[Project\]](https://github.com/curious-energy/RIM) · [\[Dataset\]](https://huggingface.co/datasets/s7er/ChangAnPark)<br>

- **TUM2TWIN** (ISPRS J. 2026) — TUM city campus with RTK‑georeferenced UAV photographs, aerial orthophoto, satellite data and LoD2/LoD3 building models. A digital‑twin benchmark, not packaged for localization.<br>
  <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔LoD</kbd> <kbd>RGB</kbd><br>
  [\[ISPRS\]](https://doi.org/10.1016/j.isprsjprs.2025.12.013) · [\[arXiv\]](https://arxiv.org/abs/2505.07396) · [\[Project\]](https://tum2t.win) · [\[Dataset\]](https://zenodo.org/records/14548134)<br>

### Synthetic / rendered

- **MatrixCity** (ICCV 2023) — large‑scale synthetic city (28 km², UE5) with 67k aerial + 452k street images; exact poses, depth, normals. Designed for neural rendering but aerial subset useful for localization training.<br>
  <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>synth</kbd> <kbd>UAV↔mesh</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2309.16553) · [\[CVF\]](https://openaccess.thecvf.com/content/ICCV2023/html/Li_MatrixCity_A_Large-scale_City_Dataset_for_City-scale_Neural_Rendering_and_ICCV_2023_paper.html) · [\[Project\]](https://city-super.github.io/matrixcity/) · [\[Code\]](https://github.com/city-super/MatrixCity)<br>

- **UAVD4L** (3DV 2024) — real UAV query sequences (five trajectories, 50–200 m) localized against a textured 3D model, with rendered training data (includes LoD extension). GT: 6‑DoF from manual tie‑point registration.<br>
  <kbd>TRN</kbd> <kbd>VPR</kbd> <kbd>6DoF</kbd> <kbd>hybrid</kbd> <kbd>UAV↔LoD</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2401.05971) · [\[IEEE\]](https://www.computer.org/csdl/proceedings-article/3dv/2024/624500b574/1XIqBZFkKju) · [\[Project\]](https://github.com/RingoWRW/UAVD4L)<br>

- **MovingDrone / OrthoTrack** (ECCV 2026) — rendered UAV video over 21 Berlin regions (194 sequences, 343k frames, 64–1,183 m) with multi‑year orthophotos and DSMs. GT: synthetic exact.<br>
  <kbd>TRN</kbd> <kbd>VO/SLAM</kbd> <kbd>6DoF</kbd> <kbd>synth</kbd> <kbd>UAV↔ortho+DSM</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2606.25245) · [\[Project\]](https://orthotrack.ethz.ch/) · [\[Code\]](https://github.com/cvg/orthotrack)<br>

- **SkyReg** (ECCV 2026) — pixel‑wise drone↔satellite geo‑registration with per‑pixel lat/lon, metric depth and 6‑DoF poses; >100k Google Earth‑rendered drone views. GT: render poses + LiDAR/SfM depth.<br>
  <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>synth</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2608.28891) · [\[Project\]](https://github.com/dshatwell23/skyreg-dataset) · [\[Dataset\]](https://www.crcv.ucf.edu/data1/SkyReg/)<br>

- **PiLoT** (CVPR 2026) — million‑scale synthetic UAV trajectories with RGB, depth and exact poses for direct registration to geo‑referenced 3D maps; varied weather and lighting. GT: synthetic exact.<br>
  <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>synth</kbd> <kbd>UAV↔mesh</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2603.20778) · [\[Project\]](https://nudt-sawlab.github.io/PiLoT/) · [\[Code\]](https://github.com/nudt-sawlab/PiLoT) · [\[Dataset\]](https://huggingface.co/datasets/choyaa/PiLoT-data)<br>

- **Sky2Ground** (CVPR 2026) — 51 sites with co‑registered satellite, aerial (200–800 m) and ground renders with depth and poses, plus real web images.<br>
  <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>hybrid</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2603.13740) · [\[Project\]](https://sky2ground2026.github.io/sky2ground/) · [\[Dataset\]](https://huggingface.co/datasets/letsGoBlind/Sky2Ground)<br>

---

## Vector-map Localization (UAV↔map)

- **UAV2MAP / VecMapLocNet** (ISPRS J. 2025) — UAV views over seven cities localized against vectorized maps (imagery reportedly from Google Earth flight simulation), plus a real‑scene test set.<br>
  <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>hybrid</kbd> <kbd>UAV↔map</kbd> <kbd>RGB</kbd><br>
  [\[ISPRS\]](https://doi.org/10.1016/j.isprsjprs.2025.04.009) · [\[Project\]](http://map.geovisuallocalization.com/index.html) · [\[Dataset\]](https://pan.baidu.com/s/15ns9nzwidcEcxLxqake5Ug?pwd=rn8j)<br>

---

## VO / SLAM

### Real‑world

- **EuRoC MAV** (IJRR 2016) — indoor micro‑aerial visual‑inertial dataset (stereo+IMU) with motion‑capture / Leica GT, 11 sequences.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[IJRR\]](https://doi.org/10.1177/0278364915620033) · [\[Dataset\]](https://doi.org/10.3929/ethz-b-000690084)<br>

- **Blackbird** (ISER 2018) — aggressive indoor VIO flights with high‑rate motion‑capture GT.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/1810.01987) · [\[Springer\]](https://link.springer.com/chapter/10.1007/978-3-030-33950-0_12) · [\[Dataset\]](http://blackbird-dataset.mit.edu/)<br>

- **VID Dataset** (arXiv 2021) — visual‑inertial‑dynamical multirotor flights with external‑force GT.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2103.11152) · [\[Project\]](https://github.com/ZJU-FAST-Lab/VID-Dataset)<br>

- **NTU‑VIRAL** (IJRR 2022) — multi‑sensor UAV state‑estimation benchmark (dual LiDAR, stereo, UWB).<br>
  <kbd>VO/SLAM</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2202.00379) · [\[IJRR\]](https://journals.sagepub.com/doi/10.1177/02783649211052312) · [\[Dataset\]](https://ntu-aris.github.io/ntu_viral_dataset/)<br>

- **GRACO** (RA‑L 2023) — ground–aerial cooperative SLAM (UGV+UAV) with GNSS/INS GT and inter‑robot loops.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd><br>
  [\[IEEE\]](https://ieeexplore.ieee.org/document/10008011/) · [\[Dataset\]](https://sites.google.com/view/graco-dataset)<br>

- **MARS‑LVIG** (IJRR 2024) — downward‑looking aerial LiDAR‑visual‑inertial SLAM, 21 sequences with RTK GT.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd><br>
  [\[IJRR\]](https://journals.sagepub.com/doi/abs/10.1177/02783649241227968) · [\[Dataset\]](https://mars.hku.hk/dataset.html)<br>

- **MUN‑FRL** (IJRR 2024) — long‑range VIL aerial odometry (DJI M600 + Bell 412) with RTK‑GNSS.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2310.08435) · [\[IJRR\]](https://journals.sagepub.com/doi/10.1177/02783649241238358) · [\[Dataset\]](https://mun-frl-vil-dataset.readthedocs.io/en/latest/)<br>

- **UAVScenes** (ICCV 2025) — semantic multi‑task extension of MARS‑LVIG with frame‑wise labels (~120k frames).<br>
  <kbd>VO/SLAM</kbd> <kbd>VPR</kbd> <kbd>TRN</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2507.22412) · [\[CVF\]](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_UAVScenes_A_Multi-Modal_Dataset_for_UAVs_ICCV_2025_paper.html) · [\[Project\]](https://github.com/sijieaaa/UAVScenes)<br>

- **InGVIO Fixed‑Wing** (arXiv 2022) — fixed‑wing flights (easy/medium/hard) with stereo vision, IMU and raw GNSS as ROS bags; download password in the project README.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2210.15145) · [\[Project\]](https://github.com/ChangwuLiu/InGVIO) · [\[Dataset\]](https://cloud.tsinghua.edu.cn/d/65ecf6768563421faaed/)<br>

- **M3ED** (CVPRW 2023) — event‑based SLAM; only the Falcon (quadrotor) sequences are aerial (indoor, outdoor, forest), with stereo events, frame cameras, LiDAR and IMU.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd> <kbd>events</kbd><br>
  [\[CVF\]](https://openaccess.thecvf.com/content/CVPR2023W/EventVision/html/Chaney_M3ED_Multi-Robot_Multi-Sensor_Multi-Environment_Event_Dataset_CVPRW_2023_paper.html) · [\[Project\]](https://m3ed.io/) · [\[Dataset\]](https://m3ed.io/download/) · [\[SLAM Challenge\]](https://m3ed.io/slam_challenge/)<br>

- **MultiFly** (arXiv 2026) — low‑altitude (30/50 m) UAV flights over four suburban scenes with RGB, thermal, LiDAR, radar, RTK/INS poses and semantic labels; 17k synchronized samples.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2610.10359) · [\[Project\]](https://markus-42.github.io/multifly/) · [\[Dataset\]](https://huggingface.co/datasets/Fraunhofer-IVI-Ingolstadt/MultiFly)<br>

- **SegFly / OccuFly** (ECCV 2026 / CVPR 2026) — one set of flights released two ways: nine scenes around Ingolstadt at 30–50 m, urban, industrial and rural, all seasons. OccuFly has 20k+ RGB samples with a camera pose and depth map per frame; SegFly reuses that imagery with 2D labels, GPS and flight angles in image metadata, and adds thermal for four scenes (15k RGB‑thermal pairs). Built for semantic perception; no IMU stream or reference maps seen. CC BY‑NC‑SA.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB</kbd> <kbd>thermal</kbd><br>
  [\[SegFly\]](https://arxiv.org/abs/2603.17920) · [\[Project\]](https://markus-42.github.io/publications/2026/segfly/) · [\[Dataset\]](https://huggingface.co/datasets/markus-42/SegFly) · [\[OccuFly\]](https://arxiv.org/abs/2512.20770) · [\[Project\]](https://markus-42.github.io/publications/2026/occufly/) · [\[Dataset\]](https://huggingface.co/datasets/markus-42/OccuFly)<br>

- **PanoAir** (arXiv 2026) — panoramic UAV visual‑inertial SLAM: 17 sequences (15.8 km, day/night) with dual‑fisheye 30 Hz, IMU 1 kHz and RTK trajectories.<br>
  <kbd>VO/SLAM</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2604.00852) · [\[Project\]](https://github.com/YYWumm/PanoAir) · [\[Dataset\]](https://drive.google.com/drive/folders/1bpEvIG8duxgAJkuRhN4_eMlmg634q-1l)<br>

- **ForVis** (arXiv 2026) — stereo‑inertial quadrotor flights over meadow, above and under forest canopy (12 sequences); RTK GT for the 6 open and above‑canopy flights, loop closure only under canopy.<br>
  <kbd>VO/SLAM</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2609.35482) · [\[Dataset\]](https://drive.google.com/drive/folders/1T3nJRqQwyy-msXUD_-oBVeV6XnQXUZ76)<br>

- **EvMAPPER** (ICRA 2025) — downward‑looking event + RGB + IMU flights at 35–40 m, day and night; built for orthomapping, GNSS positions only (no pose GT).<br>
  <kbd>VO/SLAM</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd> <kbd>events</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2409.18120) · [\[IEEE\]](https://doi.org/10.1109/icra55743.2025.11128544) · [\[Project\]](https://evmapper.fcladera.com) · [\[Dataset\]](https://tnl.treescope.org/EvMAPPER/)<br>

- **KARI VTOL** (KSAS 2024) — multicopter nadir visual‑inertial flight with radar altimeter and LiDAR; a single ROS bag. GT: RTK GNSS.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd><br>
  [\[KSAS abstract, Korean, p. 202\]](https://ksas.or.kr/proceedings/2024b/data/2024%EB%85%84%EB%8F%84%EC%B6%94%EA%B3%84%ED%95%99%EC%88%A0%EB%8C%80%ED%9A%8C_%EB%85%BC%EB%AC%B8%EC%A7%91_All_v2.pdf) · [\[Dataset\]](https://zenodo.org/records/13937484)<br>

- **FIReStereo** (RA‑L 2025) — stereo thermal drone flights in forests, including poor visibility, with LiDAR and IMU; built for depth perception, pose reference from SLAM (no RTK).<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2409.07715) · [\[IEEE\]](https://doi.org/10.1109/LRA.2025.3536278) · [\[Project\]](https://firestereo.github.io) · [\[Dataset\]](https://github.com/firestereo/firestereo)<br>

- **Caltech Aerial RGB‑Thermal** (ECCV 2024) — aerial (and some ground) RGB‑thermal sequences over natural terrain in the US with GPS and IMU; built mainly for segmentation.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2403.08997) · [\[Project\]](https://github.com/aerorobotics/caltech-aerial-rgbt-dataset) · [\[Dataset\]](https://data.caltech.edu/records/cks6g-ps927)<br>

- **AGT‑CV** (ECCVW 2026) — synchronized UAV (RGB, thermal, GPS; 30 m) and ground-robot (LiDAR, stereo, IMU, GPS) views of off-road terrain in four environments, ~13k frames. No UAV IMU; built for collaborative perception.<br>
  <kbd>VO/SLAM</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2605.06478) · [\[Project\]](https://www.cs.drexel.edu/imaple/AGT-CV/) · [\[Dataset\]](https://research.coe.drexel.edu/shared/ece/imaple/AGT-CV)<br>

- **Zurich Urban MAV** (IJRR 2017) — 2 km urban MAV flight at 5–15 m with RGB, GPS, IMU and Street View references for appearance‑based localization.<br>
  <kbd>VPR</kbd> <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[IJRR\]](https://doi.org/10.1177/0278364917702237) · [\[Dataset\]](https://rpg.ifi.uzh.ch/zurichmavdataset.html) · [\[Air‑ground matching set, JFR 2015\]](https://rpg.ifi.uzh.ch/data/air-ground-data.tar.gz)<br>

- **MVSEC** (RA‑L 2018) — stereo event cameras with frames, IMU and LiDAR; includes indoor hexacopter flights (other sequences are ground vehicles).<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd> <kbd>events</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/1801.10202) · [\[Dataset\]](https://daniilidis-group.github.io/mvsec/download/)<br>

- **MILUV** (IJRR 2026) — indoor flights of three quadrotors with stereo (D435i) and downward cameras, two IMUs, laser height and UWB ranging; some runs without AprilTags. GT: motion capture.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[IJRR\]](https://doi.org/10.1177/02783649251405898) · [\[arXiv\]](https://arxiv.org/abs/2504.14376) · [\[Project\]](https://decargroup.github.io/miluv/) · [\[Dataset\]](https://doi.org/10.25452/figshare.plus.28386041.v1)<br>

- **CTU MRS SLAM Datasets** (RA‑L 2021) — real UAV flights in the DARPA SubT Finals site (9, LiDAR + two cameras), Bull Rock Cave (2, LiDAR + IMU) and a sparse forest (1.25 km, LiDAR + IMU + RGB‑D). GT: LiDAR registration to 3D maps; GPS/RTK in the forest.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd><br>
  [\[IEEE\]](https://doi.org/10.1109/LRA.2021.3098304) · [\[Dataset\]](https://github.com/ctu-mrs/slam_datasets)<br>

- **Kagaru Airborne Stereo** (FSR 2012) — radio‑controlled fixed‑wing flight over farmland with downward stereo cameras (750 mm baseline) and IMU; in‑flight vibration degrades the stereo calibration by about 10 px. GT: XSens INS/GPS.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[IJRR, related\]](https://doi.org/10.1177/0278364915581194) · [\[Dataset\]](https://michaelwarren.info/docs/datasets/kagaru-airborne-stereo/)<br>

- **MESSI** (TMLR 2025) — downward‑looking urban drone imagery over two Israeli cities at 30–100 m plus descents from ~120 to 10 m, 2525 images. Built for semantic segmentation. GT: 6‑DoF from RTK INS/GPS, orientation from a magnetometer.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2505.08589) · [\[TMLR\]](https://openreview.net/forum?id=ayWqZ1wyIv) · [\[Project\]](https://isl.cs.technion.ac.il/research/messi-dataset/) · [\[Dataset\]](https://drive.google.com/drive/folders/1KKKE3QRbXDS-oTKi5N_MKlK2Eid_zKFd)<br>

- **Båtvik Seasonal** (IROS 2024) — six nadir drone flights on the same ~3.5 km route at ~100 m over coastal Finland (forest, sea, few buildings) across seasons and lighting, with IMU and autopilot telemetry. GT: flight‑controller EKF poses.<br>
  <kbd>VPR</kbd> <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2401.04791) · [\[Project\]](https://acl.mit.edu/SOS-Match/) · [\[Loader\]](https://github.com/mit-acl/Batvik-seasonal-dataset-loader) · [\[Dataset\]](https://www.dropbox.com/scl/fo/he8rq4ucgywmoha2y95zp/h?rlkey=cwt7q9whl4koelo4raiaptlfg&dl=0)<br>

- **TSDN** (Remote Sensing 2025) — aerial RGB and thermal infrared captures of the same scene at five times of day (00, 10, 14, 18, 22 h). Built for thermal 3D reconstruction; useful for thermal matching across the day. Non‑commercial research use.<br>
  <kbd>VO/SLAM</kbd> <kbd>real</kbd> <kbd>RGB</kbd> <kbd>thermal</kbd><br>
  [\[MDPI\]](https://doi.org/10.3390/rs17020335) · [\[Project\]](https://github.com/porcofly/ThermalGS-and-TSDN-Dataset) · [\[Dataset\]](https://1drv.ms/u/s!AuxIu5p3iyOxiGeExKUHh35V4HWB?e=8UA0IM)<br>

- **SkyEvents** (ICLR 2026) — outdoor UAV event + RGB flights at 70–100 m, day and dusk, for 3D reconstruction. The paper also describes LiDAR and 45 sequences; the hosted download lists only raw events and RGB video (no LiDAR or pose files).<br>
  <kbd>VO/SLAM</kbd> <kbd>real</kbd> <kbd>RGB</kbd> <kbd>events</kbd><br>
  [\[ICLR\]](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cc75ca6acb6b8cf71af625a7a241027c-Abstract-Conference.html) · [\[Project\]](https://github.com/Anthony-ECPKN/SkyEvent) · [\[Dataset\]](https://huggingface.co/datasets/Anthony-HKUST/SkyEvent)<br>

- **WHU Aerial Video** (Sensors 2024) — two 4K UAV videos at 200 m over a campus (regular and irregular routes; 914 and 368 keyframes), DJI M300 RTK. GT: 6‑DoF keyframe poses from surveyed ground control points.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB</kbd><br>
  [\[MDPI\]](https://doi.org/10.3390/s24103039) · [\[Dataset\]](http://gpcv.whu.edu.cn/data/WHU_Areial_Video_Dataset.html)<br>

- **Low‑Altitude UAV Visual‑Inertial** (IEEE Sensors J. 2024) — 28 UAV sequences with stereo cameras, IMU and laser rangefinder. GT: RTK.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[IEEE\]](https://doi.org/10.1109/jsen.2024.3488289) · [\[Project\]](https://github.com/boomzoeycy/A-Low-Altitude-UAV-Dataset-based-on-Visual-Inertial-Navigation) · [\[Dataset\]](https://pan.baidu.com/s/1mK5Ixudt45v80QBJZTVtGQ?pwd=penx)<br>

- **BAMBI** (NeurIPS 2026) — 389 paired nadir UAV RGB and thermal videos (~45 h) over forests and forest edges in Austria, built for wildlife monitoring. Per‑frame position and attitude from the flight logs; pose accuracy not stated.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB</kbd> <kbd>thermal</kbd><br>
  [\[NeurIPS\]](https://neurips.cc/virtual/2026/poster/139191) · [\[Project\]](https://github.com/bambi-eco/Dataset) · [\[Dataset\]](https://doi.org/10.5281/zenodo.21874826)<br>

- **UAVLight** (CVPR 2026) — 18 scenes flown along repeated geo‑referenced UAV paths at several times of day, with COLMAP‑style camera poses, point clouds and meshes. Built for illumination‑robust 3D reconstruction. CC BY‑NC‑SA.<br>
  <kbd>VO/SLAM</kbd> <kbd>real</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2511.21565) · [\[Dataset\]](https://huggingface.co/datasets/dukang92/UAVLight)<br>

- **AerialMetric** (ECCV 2026) — over 65k UAV image–depth pairs from real oblique and nadir captures plus a synthetic split, built for metric depth. Camera poses from photogrammetric reconstruction are provided for 42 oblique scenes.<br>
  <kbd>VO/SLAM</kbd> <kbd>hybrid</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2606.29716) · [\[Project\]](https://kuieless.github.io/AerialMetric-ECCV2026-page/) · [\[Dataset\]](https://huggingface.co/datasets/Kuiee/AerialMetric-ECCV2026)<br>

- **METU‑VisTIR** (CVPRW 2024) — UAV visible and thermal images (DJI Mavic 3T), 6 scenes under cloudy and sunny conditions, 2,948 images. Built for cross‑modal matching. GT: camera poses from SfM, not georeferenced. CC BY‑NC‑SA.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF</kbd> <kbd>real</kbd> <kbd>RGB</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2404.09692) · [\[Project\]](https://github.com/OnderT/XoFTR) · [\[Dataset\]](https://drive.google.com/file/d/1Sj_vxj-GXvDQIMSg-ZUJR0vHBLIeDrLg/view)<br>

- **MONET** (CVPRW 2023) — thermal drone video over two rural sites, built for detecting people and vehicles. Coarse telemetry poses (GPS, altitude, UAV and gimbal angles) for 41,358 of 52,777 frames.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2304.05417) · [\[Project\]](https://github.com/fabiopoiesi/monet_dataset)<br>

### Synthetic / sim

- **Mid‑Air** (CVPRW 2019) — synthetic low‑altitude drone VO/SLAM sequences with dense GT.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>synth</kbd> <kbd>RGB</kbd><br>
  [\[CVF\]](https://openaccess.thecvf.com/content_CVPRW_2019/html/UAVision/Fonder_Mid-Air_A_Multi-Modal_Dataset_for_Extremely_Low_Altitude_Drone_Flights_CVPRW_2019_paper.html) · [\[IEEE\]](https://ieeexplore.ieee.org/document/9025697/) · [\[Dataset\]](http://midair.ulg.ac.be)<br>

- **TartanAir** (IROS 2020) — large photorealistic sim VO/SLAM benchmark (30 env, 1037 sequences).<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>synth</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2003.14338) · [\[IEEE\]](https://ieeexplore.ieee.org/document/9341801/) · [\[Dataset\]](http://theairlab.org/tartanair-dataset)<br>

---

## FPV Drone Racing

- **UZH‑FPV Drone Racing** (ICRA 2019) — high‑speed racing sequences with RGB + event camera + IMU.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd> <kbd>events</kbd><br>
  [\[IEEE\]](https://ieeexplore.ieee.org/document/8793887/) · [\[Dataset\]](https://fpv.ifi.uzh.ch/)<br>

- **TII Drone Racing / Race Against the Machine** (RA‑L 2024) — autonomous and human‑piloted racing flights (over 21 m/s) with camera, IMU, control inputs, battery voltage and labelled gates. GT: motion capture.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[IEEE\]](https://doi.org/10.1109/LRA.2024.3371288) · [\[Project\]](https://github.com/tii-racing/drone-racing-dataset)<br>

- **FWAF‑VID** (RA‑L 2025) — aggressive flapping‑wing visual‑inertial flights, outdoor (RTK) and indoor; downloads on Quark cloud with a partial Google Drive mirror.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[IEEE\]](https://doi.org/10.1109/LRA.2025.3560856) · [\[Project\]](https://github.com/JizhouJiang-HITSZ/FWAF-VID)<br>

---

## Novel Sensing Modalities

Listed for the sensor; some are not flight data.

- **3MOS** (Visual Intelligence 2025) — optical‑SAR image matching: 113k 256×256 pairs from five SAR satellites (3.5–12.5 m) over eight scene types, manually registered. Satellite imagery only, no flight data; relevant to SAR‑to‑optical navigation.<br>
  <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>space↔sat</kbd> <kbd>SAR</kbd> <kbd>RGB</kbd><br>
  [\[Springer\]](https://link.springer.com/article/10.1007/s44267-025-00091-0) · [\[Project\]](https://github.com/3M-OS/3MOS) · [\[Dataset\]](https://1drv.ms/u/c/fef40436afe2e5bb/IQD0Bm2gmBd2QLBilr-oHMCgAQh5ppF1Ne5BxUwMr4y2F-Q?e=DJD7Ww) · [\[Baidu\]](https://pan.baidu.com/s/1QvwUu4CECaaTVe8KlkdhZg?pwd=wr7y)<br>

- **SOMA‑1M** (arXiv 2026) — pixel‑aligned SAR‑optical pairs (Sentinel‑1, PIESAT‑1, Capella, Google Earth; 0.5–10 m) from 1,466 locations. 1.3M pairs described; downloads offered are a test set and a 0.1M subset (request form, non‑commercial). No flight data.<br>
  <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>space↔sat</kbd> <kbd>SAR</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2602.05480) · [\[Project\]](https://github.com/PeihaoWu/SOMA-1M) · [\[Test set\]](https://drive.google.com/file/d/1IFCk6YSKrctfvB9LdeLq8ouvzK7stuK6/view) · [\[Request\]](https://docs.google.com/forms/d/e/1FAIpQLSc5TexquSYWTnLtJJzUJ28KnZAJrWjjzaOAC5s9gvkHemelhA/viewform)<br>

- **SPICE‑HL³** (Sci. Data 2026) — rover in an indoor lunar polar‑lighting lab with a single‑photon (SPAD) camera alongside stereo RGB‑inertial, monochrome and wheel odometry; 88 sequences, 1.3M images. Ground rover, included for the SPAD camera. GT: motion capture.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd> <kbd>SPAD</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2506.22956) · [\[Sci Data\]](https://doi.org/10.1038/s41597-026-06668-8) · [\[Project\]](https://github.com/spaceuma/spice-hl3) · [\[Dataset\]](https://zenodo.org/records/13970078)<br>

---

## Benchmarks / Surveys

- **UAVPairs** (ISPRS J. 2025) — match pair retrieval benchmark for large‑scale UAV images; 21.6k images, 30 scenes, SfM‑derived geometric similarity.<br>
  <kbd>VPR</kbd> <kbd>real</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2505.22098) · [\[ISPRS\]](https://doi.org/10.1016/j.isprsjprs.2025.09.008) · [\[Project\]](https://github.com/json87/UAVPairs) · [\[Dataset\]](https://data.mendeley.com/datasets/2x67rch5ys/2)<br>
- **Aerial VPR Survey** (arXiv 2024) — comprehensive survey on visual place recognition for aerial imagery.<br>
  [\[arXiv\]](https://arxiv.org/abs/2406.00885) · [\[Project\]](https://github.com/prime-slam/aero-vloc)<br>
---

## Planetary / Analog

- **INSANE** (IJRR 2024) — multi‑sensor MAV dataset with Mars‑analog outdoor flights.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+IMU</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2210.09114) · [\[IJRR\]](https://journals.sagepub.com/doi/10.1177/02783649241227245) · [\[Dataset\]](https://www.aau.at/en/smart-systems-technologies/control-of-networked-systems/datasets/insane-dataset/)<br>

- **JointLoc** (IROS 2024) — planetary UAV localization dataset (mostly sim, small Ingenuity subset).<br>
  <kbd>TRN</kbd> <kbd>VO/SLAM</kbd> <kbd>6DoF</kbd> <kbd>hybrid</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2405.07429) · [\[IEEE\]](https://ieeexplore.ieee.org/document/10802040/) · [\[Project\]](https://github.com/LuoXubo/JointLoc)<br>

- **LuSNAR** (TGRS 2024) — multi‑scene simulated lunar benchmark supporting SLAM/navigation/segmentation.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>synth</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2407.06512) · [\[Project\]](https://github.com/zqyu9/LuSNAR-dataset)<br>

- **MARs / Luna‑1** (ECCV 2024) — Moon crater landmark recognition dataset (5,067 templates + 2,161 nav frames with LRO spacecraft poses).<br>
  <kbd>VPR</kbd> <kbd>6DoF</kbd> <kbd>synth</kbd> <kbd>space↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2410.05182) · [\[Springer\]](https://link.springer.com/chapter/10.1007/978-3-031-73039-9_13) · [\[Project\]](https://droneslab.github.io/mars/) · [\[Code\]](https://github.com/droneslab/Luna-1) · [\[Dataset\]](https://drive.google.com/drive/folders/1LAKXcr60-Vmd53Lt1aAzd3X7QOAPynZC)<br>

- **Martian‑Mars / MARTIAN** (arXiv 2025) — synthetic Mars rotorcraft TRN dataset rendered from HiRISE maps under diverse illumination.<br>
  <kbd>TRN</kbd> <kbd>6DoF</kbd> <kbd>synth</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2502.09795) · [\[Project\]](https://github.com/nasa-jpl/martian) · [\[Code\]](https://github.com/nasa-jpl/mbl_mars) · [\[Dataset\]](https://doi.org/10.48577/jpl.7JFBOE)<br>

- **WHU‑PA3D** (ISPRS Archives 2025) — planetary‑analog field dataset (Qaidam Basin): 8 ground‑rover sequences (LiDAR, camera, IMU) and 22 UAV sequences with 6,334 RGB–thermal pairs. GT: PPK 6‑DoF trajectories for the rover; GNSS only for the UAV. Access by request form.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd> <kbd>thermal</kbd><br>
  [\[ISPRS\]](https://doi.org/10.5194/isprs-archives-XLVIII-G-2025-725-2025) · [\[Project\]](https://github.com/DCSI2022/WHU-PA3D)<br>

- **CAVERS** (RA‑L 2026) — natural karst‑cave SLAM with RGB‑D, thermal, LiDAR and IMU in darkness and LED light (24 sequences); captured from the ground (handheld and rover), which does not matter in this setting. GT: motion capture.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>real</kbd> <kbd>RGB+LiDAR+IMU</kbd> <kbd>thermal</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2604.15052) · [\[IEEE\]](https://ieeexplore.ieee.org/document/11661750) · [\[Project\]](https://github.com/spaceuma/cavers) · [\[Dataset\]](https://doi.org/10.5281/zenodo.19367714)<br>

- **CRESENT‑365** (Astrodynamics 2026) — year‑long simulated lunar mapping orbit, 15k PANGU renders with varying sun angles for crater‑based navigation. GT: crater annotations and attitude quaternions (no separate position file).<br>
  <kbd>TRN</kbd> <kbd>synth</kbd> <kbd>space↔sat</kbd> <kbd>RGB</kbd><br>
  [\[Springer\]](https://doi.org/10.1007/s42064-025-0294-0) · [\[arXiv\]](https://arxiv.org/abs/2509.20748) · [\[Dataset\]](https://zenodo.org/records/23021341)<br>

- **ELOPE** (npj Space Exploration 2026) — 93 simulated event‑camera lunar descents (~3 km to 150 m) with IMU and rangefinder for egomotion estimation; test‑split position and velocity are withheld. GT: synthetic.<br>
  <kbd>VO/SLAM</kbd> <kbd>6DoF-traj</kbd> <kbd>synth</kbd> <kbd>events</kbd><br>
  [\[Springer\]](https://www.nature.com/articles/s44453-026-00033-0) · [\[Dataset\]](https://zenodo.org/records/15421707)<br>

---

## Announced (not yet released)

Worth watching: the authors promise a release, but there is nothing to download yet.

- **ObliqueUAV** (arXiv 2026) — real oblique UAV video (139 videos, 145k frames sampled at 1 fps, 149–255 m, pitch −41° to −27°) localized on satellite maps, with DSMs. GT: RTK/inertial poses. Release promised upon publication.<br>
  <kbd>TRN</kbd> <kbd>VPR</kbd> <kbd>6DoF</kbd> <kbd>real</kbd> <kbd>UAV↔sat</kbd> <kbd>RGB</kbd><br>
  [\[arXiv\]](https://arxiv.org/abs/2612.04930)<br>

- **SkyPin** (Drones 2026) — UAV visible and thermal infrared imagery from eight environments for locating ground targets on 2.5D reference maps. GT: RTK coordinates of the targets. Dataset and code promised.<br>
  <kbd>TRN</kbd> <kbd>2-3DoF</kbd> <kbd>real</kbd> <kbd>UAV↔ortho+DSM</kbd> <kbd>RGB</kbd> <kbd>thermal</kbd><br>
  [\[MDPI\]](https://doi.org/10.3390/drones10070500)<br>

---

## Related (out of scope)

Not aerial localization in the sense used above, listed for reference.

- **CS‑Wild‑Places / HOTFormerLoc** (CVPR 2025) — lidar place recognition with ground queries against aerial lidar maps in four dense forests. Relevant only for dense‑forest VPR.<br>
  [\[arXiv\]](https://arxiv.org/abs/2503.08140) · [\[Project\]](https://csiro-robotics.github.io/HOTFormerLoc/) · [\[Dataset\]](https://data.csiro.au/collection/csiro:64896)<br>

- **LunarLoc** (RSSW 2025) — 17 simulated lunar rover traverses (stereo, IMU, ground‑truth 6‑DoF) for object‑centred global localization, matching boulder segments against a map from an earlier session. Ground rover, not aerial.<br>
  [\[arXiv\]](https://arxiv.org/abs/2506.16940) · [\[Project\]](https://github.com/mit-acl/lunarloc-data) · [\[Dataset\]](https://github.com/Robaire/LunarLoc/releases)<br>

- **SubT‑MRS** (CVPR 2024) — multi‑robot SLAM in smoke, dust, snow and darkness with LiDAR, fisheye, thermal and IMU; the drone sequences in its benchmark tables are simulated, the real ones are mostly ground platforms.<br>
  [\[arXiv\]](https://arxiv.org/abs/2307.07607) · [\[Project\]](https://superodometry.com/datasets)<br>

---

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.
