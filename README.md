# Araç İçi Otonom ve Sürücülü Ortamlarda EEG & fNIRS Tabanlı Isı, Duygu Durumu ve Kullanıcı Davranışının Makine Öğrenmesi ile Analizi

[![GitHub Pages](https://img.shields.io/badge/Canl%C4%B1%20Portal-GitHub%20Pages-0ea5e9?style=for-the-badge)](https://can-gokce.github.io/eeg-fnirs-in-cabin-ml-research/)
[![Araştırma Haritası](https://img.shields.io/badge/Etkile%C5%9Fimli%20Harita-research__map.html-10b981?style=for-the-badge)](https://can-gokce.github.io/eeg-fnirs-in-cabin-ml-research/engresearch/research_map.html)
[![Model Council](https://img.shields.io/badge/Model%20Council-comparison__report.html-8b5cf6?style=for-the-badge)](https://can-gokce.github.io/eeg-fnirs-in-cabin-ml-research/model-council/comparison_report.html)

**EngResearch** (çok-disiplinli akademik literatür ve patent doğrulama) ve **Model Council** (çift-kör çoklu model akran değerlendirmesi) metodolojileriyle hazırlanmış, tamamen doğrulanmış ve çevrimdışı çalışabilen araştırma dosyası.

> **English Abstract:** *A verified multi-disciplinary engineering literature, patent landscape, and double-blind multi-model peer-review dossier examining in-cabin **EEG and fNIRS** technologies for analyzing **thermal comfort**, **emotional/affective state**, and **user behavior** across **manual (SAE L0–L2)** and **autonomous (SAE L3–L5)** driving using **machine learning**. Covers **28 verified papers** (26 peer-reviewed + 2 clearly labeled preprints), **22 Google Patents-verified filings** across Automotive, Mechatronics, Electrical-Electronics, and Mechanical Engineering, and **6 counter-search-verified research gaps**.*

---

## Görsel İlişki ve Araştırma Açığı Haritası

[![Araştırma İlişki ve Açık Haritası](engresearch/research_map.png)](https://can-gokce.github.io/eeg-fnirs-in-cabin-ml-research/engresearch/research_map.html)

---

## Hızlı Erişim (Canlı GitHub Pages)

- **[Araştırma Portalı (`index.html`)](https://can-gokce.github.io/eeg-fnirs-in-cabin-ml-research/)**
- **[Etkileşimli İlişki ve Açık Haritası (`research_map.html`)](https://can-gokce.github.io/eeg-fnirs-in-cabin-ml-research/engresearch/research_map.html)**
- **[Model Council Çift-Kör Karşılaştırma Raporu (`comparison_report.html`)](https://can-gokce.github.io/eeg-fnirs-in-cabin-ml-research/model-council/comparison_report.html)**

---

## Kapsam ve Doğrulama Özeti

| Boyut | Doğrulanan Kapsam |
| :--- | :--- |
| **Akademik Literatür** | **28 çalışma** (`P1–P22` çekirdek + 6 destekleyici/ters-arama) — **26 hakemli** + **2 hakemsiz ön-baskı** (`P17` arXiv `10.48550/arXiv.2512.09190`, `P23`/`S1` SSRN `10.2139/ssrn.7518013`). Tüm DOI'ler Crossref/OpenAlex ile doğrulandı. |
| **Patent & IP Peyzajı** | **22 doğrulanmış patent** (`Google Patents`, `0` engel/CAPTCHA; `PatentsView` API anahtarsız olduğundan atlandı). Ters aramada ek olarak `US11383721B2` (Honda) ve `US10922567B2` (Affectiva) incelendi. |
| **Mühendislik Disiplinleri** | Otomotiv (`14/22`), Mekatronik (`14/22`), Elektrik-Elektronik (`17/22`) ve Makina (`6/22` — en zayıf temsil edilen alan). Dört disiplini birlikte kapsayan çekirdek makale bulunmamaktadır. |
| **Anahtar Standartlar** | `ISO 26262` (ASIL), `ISO 21448 (SOTIF)`, `CISPR 25` (emisyon) / `ISO 11452` (EMI bağışıklığı), `Euro NCAP DMS/OMS (2026+)`, `ASHRAE 55 / ISO 7730` ve `ISO 14505`. |

---

## Temel Bulgular

1. **Parçalanmış Literatür (Silo Etkisi):** Hakemli literatürde geçişken araç kabininde *ısı durumu × duygu durumu × aktif (L0–L2) vs. otonom (L3–L5) sürüş davranışını* eşzamanlı EEG+fNIRS ve kapalı çevrim ML ile birleştiren çalışma yoktur.
2. **Ölçülen Çok-Modlu Kazanım:** EV yolcu taşıt tutmasında (`P4`) EEG bant öznitelikleri ve fNIRS oksijenasyonunun GCN füzyonu F1 skorunda tek başına EEG'ye göre **+%11.4**, fNIRS'e göre **+%8.2** iyileşme raporlamıştır (*mutlak yüzde puan/göreli yüzde ayrımı tam metinden doğrulanmalıdır*). Aktif sürüş ısıl algıyı modüle eder (`P9`).
3. **Optik Fizik ve Karıştırıcı Ayrıştırma:** Prefrontal `Δ[HbO]/Δ[HbR]` ve frontal EEG bantları ısıl rahatsızlık, duygusal stres ve bilişsel yük altında örtüşür (*tanımlanamazlık / unidentifiability*). Sıcak stresi terleme/empedans kaymasına, soğuk stresi `EMG` gürültüsüne yol açar; güneş NIR ve DMS/OMS IR LED girişimine karşı **kısa-mesafe (`short-separation`) optot + `lock-in` modülasyon + çok-görevli öğrenme (`MTL`)** önerilir.
4. **Akademi vs. Patent (FTO Uyarıları):** `Toyota/TEMNA` (4), `Hyundai/Kia/Mobis` (4), `Lear` (2) ve `GM` (2) başlık/koltuk entegrasyonu ve CAN/kamera bağlamsallaştırmasında öndedir. `PAT6` (`US20210153792A1`) `A1` kodu taşıdığından nihai B-serisi tescil teyit edilmelidir; `PAT9` İstem 2 bağımlı istemdir; `PAT1`'de EEG tarifnamededir; `PAT2` Çin faydalı modelidir; `SPAT6` `Ceased` yalnızca PCT fazıdır; `SPAT4`/`SPAT5` devam ailesi ve önceki teknik etkisi taşıyabilir.

---

## Model Council Çift-Kör Skor Tablosu

Oturum ID: `mc_20261231_091520_d8208c` — Mod: **Tam Çapraz Çift-Kör Değerlendirme (`peer_review`)**

| # | Model | Doğruluk (55%) | Kapsam (25%) | Netlik (20%) | Genel Puan | Akran Puanı | Borda | 1.'lik |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **Gemini Helium (XHigh)** *(Response B)* | **9.13** | **9.47** | **9.37** | **9.26** | **9.24** | **6** | **3/3** |
| **2** | **Orchestrator (Neon)** *(Response A)* | 8.17 | 8.97 | 8.93 | 8.52 | 8.58 | 1 | 0/3 |
| **3** | **Gemini Neon (XHigh)** *(Response C)* | 8.40 | 8.47 | 8.70 | 8.48 | 8.46 | 2 | 0/3 |
| — | *opus 5.5 high* *(Response D)* | — | — | — | *Hata (erişilebilir model listesinde yok)* | — | — | — |

> *Şeffaflık Notu:* Seçilen `opus 5.5 high` modeli çalışma oturumundaki erişilebilir `invoke_subagent` model listesinde bulunmadığından çalıştırılmamış ve oturumda hata olarak kaydedilmiştir.

---

## Önceliklendirilmiş ve Ters Arama ile Doğrulanmış 6 Araştırma Açığı

Öncelik skoru: `0.4 × Özgünlük (N) + 0.35 × Etki (I) + 0.25 × Uygulanabilirlik (F)` (1–5 ölçeği). Her açık **OpenAlex** ve **Google Patents** ters aramalarıyla test edilmiştir.

| Sıra | ID | Kategori | Araştırma Açığı | Doğrulama | N / I / F | Skor |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: |
| **1** | **G1** | `unexplored_intersection` | Geçişken Araç Kabininde Isı × Duygu × Bilişsel Yük × SAE L0–L5 Çift-Modlu (EEG+fNIRS) Kapalı Çevrim Ayrıştırma | `NARROWED_GAP` | 5 / 5 / 3 | **4.50** |
| **2** | **G2** | `validation_testing_gap` | Gerçek EV Yol Koşullarında Titreşim, Güneş NIR, CISPR 25/ISO 11452 ve SOTIF Doğrulama Protokolü | `CONFIRMED_GAP` | 4 / 5 / 4 | **4.35** |
| **3** | **G3** | `academic_patent_gap` | OEM IP Kümelerine Karşılık Açık Bilimde Güven-Kalibreli L3 Devralma (TOR) ve Kapalı Çevrim Güvenlik Mimarisi | `NARROWED_GAP` | 4 / 5 / 3 | **4.10** |
| **4** | **G4** | `trl_scalability_gap` | Eksik-Modalite Dayanıklı, Kişiden Bağımsız ve Gömülü ECU'ya Ölçeklenebilir Çok-Modlu Füzyon Boru Hattı | `CONFIRMED_GAP` | 4 / 4 / 4 | **4.00** |
| **5** | **G5** | `hardware_material_bottleneck` | Otomotiv Sınıfı Güneş/IR ve Hareket Dayanımlı Kuru/Kapasitif EEG + Kısa-Mesafe Lock-In Seyrek fNIRS Donanımı | `NARROWED_GAP` | 5 / 4 / 2 | **3.90** |
| **6** | **G6** | `unexplored_intersection` | SAE L3–L5 Yolcularında EV Taşıt Tutması × Isıl Konfor × Duygu/Güven İçin Hareket-HVAC Eş-Optimizasyonu | `CONFIRMED_GAP` | 4 / 4 / 3 | **3.75** |

---

## Depo Yapısı

```text
eeg-fnirs-in-cabin-ml-research/
├── .nojekyll
├── README.md                          # Proje özeti ve tablolar
├── index.html                         # GitHub Pages açılış portalı (çevrimdışı/CDN'siz)
├── engresearch/
│   ├── research_map.html              # Etkileşimli ilişki ve araştırma açığı haritası
│   ├── research_map.png               # Yayın kalitesinde statik harita (PNG)
│   ├── research_map.svg               # Vektörel statik harita (SVG)
│   ├── report.md                      # Mermaid diyagramlı tam araştırma raporu
│   ├── references.bib                 # Doğrulanmış BibTeX kaynakçası
│   └── knowledge_graph.json           # Yapılandırılmış bilgi grafiği
└── model-council/
    ├── comparison_report.html         # Etkileşimli çift-kör karşılaştırma raporu
    ├── comparison_report.md           # Tam sentez ve hakem değerlendirme Markdown raporu
    ├── council_session.json           # Ham oturum, yanıt ve skor verileri
    └── peer_review_prompt.md          # Anonimleştirilmiş Response A/B/C değerlendirme metni
```

- **EngResearch Raporları:** [report.md](engresearch/report.md) · [references.bib](engresearch/references.bib) · [knowledge_graph.json](engresearch/knowledge_graph.json) · [research_map.html](engresearch/research_map.html) · [research_map.svg](engresearch/research_map.svg)
- **Model Council Raporları:** [comparison_report.md](model-council/comparison_report.md) · [comparison_report.html](model-council/comparison_report.html) · [council_session.json](model-council/council_session.json) · [peer_review_prompt.md](model-council/peer_review_prompt.md)
