# EEG ve fNIRS ile Araç İçi Otonom ve Sürücülü Isı, Duygu Durumu ve Kullanıcı Davranışı ML Analizi

> **Oluşturulma:** 2026-12-31T09:31:24.823154+00:00  
> **Mühendislik Alanları:** Otomotiv Mühendisliği, Mekatronik Mühendisliği, Elektrik-Elektronik Mühendisliği, Makina Mühendisliği  
> **Özet Metrikler:** 28 makale • 22 patent • 22 düğüm • 6 araştırma açığı önerisi

## 1. Yönetici Özeti

Bu sentez raporu, EngResearch çok-disiplinli doğrulama süreci ve Model Council çift-kör akran değerlendirmesi (Oturum: mc_20261231_091520_d8208c; Gemini Helium (XHigh) 9.26/10, Orchestrator (Neon) 8.52/10, Gemini Neon (XHigh) 8.48/10) kapsamında 28 doğrulanmış akademik çalışma (22 çekirdek + 6 destekleyici/ters-arama; 2 hakemsiz ön-baskı açıkça etiketlenmiş) ve 22 Google Patents-doğrulanmış patenti birleştirir. Temel bulgular: (1) Hakemli literatürde geçişken araç kabininde ısı durumu × duygu durumu × aktif-vs-otonom sürüş davranışını eşzamanlı EEG+fNIRS ve kapalı çevrim ML ile ayrıştıran bir çalışma henüz yoktur (S1 SSRN ve P17 arXiv hakemsiz ön-baskılardır). (2) EV yolcu taşıt tutmasında EEG+fNIRS GCN füzyonu F1 skorunda EEG'ye göre +%11.4, fNIRS'e göre +%8.2 artış raporlamıştır (P4). (3) Çekirdek 22 makalede eee (17), automotive (14) ve mechatronics (14) ağırlıklı iken mechanical disiplini (6/22) en zayıf halkadır. (4) Toyota, Hyundai/Kia/Mobis, Lear ve GM patentleri temassız başlık algılama ve CAN/kamera bağlamsallaştırmasında akademinin önündedir; ancak CISPR 25/ISO 11452 EMC, güneş/DMS IR paraziti, eksik-modalite dayanıklılığı ve ISO 21448 (SOTIF) doğrulaması her iki tarafta da kritik araştırma açığıdır.

### Metodoloji ve Kapsam Notları

Hibrit EngResearch + Model Council (mc_20261231_091520_d8208c) iş akışı ile yürütüldü. Tüm DOİ'ler Crossref (ve arXiv:2512.09190 için OpenAlex) üzerinden engresearch_verify_doi ile doğrulandı; atıf sayıları Crossref değerleridir (P17 hariç OpenAlex). Hakemsiz ön-baskılar (P17 arXiv, P23/S1 SSRN) açıkça etiketlenmiştir. PatentsView API anahtarı bulunmadığından (no_api_key) tüm patentler Google Patents (engresearch_fetch_google_patent) ile doğrulandı (0 engel/CAPTCHA). Hukuki statü notları: PAT6 (US20210153792A1) Granted statüsüyle birlikte A1 yayım kodu taşır (nihai B-serisi teyit edilmelidir); PAT2 (CN219903983U) Çin faydalı modelidir; PCT WO 'Ceased' yalnızca uluslararası fazın sona erdiğini gösterir; 'Pending' henüz tescilli hak değildir; 'Abandoned'/'Withdrawn' devam ailesi içerebilir ve önceki teknik oluşturur. Kullanıcının seçtiği 'opus 5.5 high' modeli bu Antigravity oturumunun erişilebilir invoke_subagent listesinde bulunmadığından hata olarak kaydedildi. Çift-kör hakem puanları: Gemini Helium (XHigh) 9.26 (akran 9.24, Borda 6, 3/3 1.'lik), Orchestrator (Neon) 8.52 (akran 8.58, Borda 1), Gemini Neon (XHigh) 8.48 (akran 8.46, Borda 2).

## 2. İlişki ve Araştırma Açığı Haritası

- **Etkileşimli harita (çevrimdışı, pan/zoom/filtre):** [research_map.html](./research_map.html)
- **Yüksek çözünürlüklü görsel:** [research_map.png](./research_map.png) • [research_map.svg](./research_map.svg)
- **Kaynakça (BibTeX):** [references.bib](./references.bib) • **Yapılandırılmış grafik:** [knowledge_graph.json](./knowledge_graph.json)

![Research Relationship & Gap Map](./research_map.png)

```mermaid
flowchart LR
    classDef central fill:#4f46e5,stroke:#c7d2fe,stroke-width:3px,color:#ffffff;
    classDef subtopic fill:#1d4ed8,stroke:#93c5fd,stroke-width:1.5px,color:#f8fafc;
    classDef method fill:#0d9488,stroke:#5eead4,stroke-width:1.5px,color:#f8fafc;
    classDef application fill:#059669,stroke:#6ee7b7,stroke-width:1.5px,color:#f8fafc;
    classDef patent_cluster fill:#d97706,stroke:#fcd34d,stroke-width:2px,color:#fffbeb;
    classDef research_gap fill:#be123c,stroke:#fda4af,stroke-width:2.5px,stroke-dasharray:6 4,color:#fff1f2;
    subgraph central_grp["Ana Araştırma Odağı"]
        n_central(["Kabin İçi EEG-fNIRS ve ML"])
    end
    subgraph subtopic_grp["Yerleşik Alt Başlıklar ve Uygulamalar"]
        n_thermal["Isı Konforu ve HVAC"]
        n_emotion["Kabin İçi Duygu Durumu"]
        n_behavior["Otonom Devralma ve Davranış"]
        n_hardware["Hibrit EEG-fNIRS Donanımı"]
        n_modes["Sürücülü vs Otonom Farkları"]
        a_tor["Otonom L3-L5 Devralma"]
        a_hvac["Kişisel EV İklimlendirme"]
        a_dms["Adaptif HMI ve DMS/OMS"]
    end
    subgraph method_patent_grp["Yöntemler ve Patent Kümeleri"]
        m_fusion["Çok-Modlu Derin Füzyon"]
        m_domain["Kişiler-Arası Alan Uyarlama"]
        m_artifact["Artefakt ve Optik Telafi"]
        m_confound["Karıştırıcı Ayrıştırma MTL"]
        p_hvac[["OEM Biyometrik HVAC Patentleri"]]
        p_headrest[["Başlık-Koltuk EEG Patentleri"]]
        p_auto[["Otonom Sürücü Durumu Patentleri"]]
    end
    subgraph gap_grp["Araştırılmamış Açıklar / Fırsatlar"]
        g_1{"Isı-Duygu-Mod Ayrıştırma Açığı"}
        g_2{"EV EMC ve SOTIF Test Açığı"}
        g_3{"Güven-Kalibreli TOR Açığı"}
        g_4{"Eksik-Modalite ECU Açığı"}
        g_5{"Güneş-Dirençli Başlık Sensörü"}
        g_6{"Taşıt Tutması-HVAC Eş-Kontrol"}
    end
    n_thermal -- "ısı ekseni" --> n_central
    n_emotion -- "duygu ekseni" --> n_central
    n_behavior -- "davranış ekseni" --> n_central
    n_hardware -- "donanım ekseni" --> n_central
    n_modes -- "L0-L2 vs L3-L5" --> n_central
    n_central -- "GCN/TCN/Transf." --> m_fusion
    n_emotion -- "DBJNet/EF-Net" --> m_domain
    n_hardware -- "optik/hareket" --> m_artifact
    n_thermal == "karıştırıcı örtüşme" ==> n_emotion
    n_modes == "aktif sürüş etkisi" ==> n_thermal
    n_behavior == "TOR hazırlığı" ==> a_tor
    n_thermal == "kişisel HVAC" ==> a_hvac
    n_emotion == "DMS/OMS füzyon" ==> a_dms
    n_hardware == "göze batmayan" ==> a_dms
    n_thermal -- "B60H1/00642" --> p_hvac
    n_hardware -- "A61B5/242-251" --> p_headrest
    n_behavior -- "B60W60/A61B5/18" --> p_auto
    n_emotion -- "PAT9/PAT10" --> p_auto
    m_confound -- "MTL ayrıştırma" --> g_1
    g_1 -. "eksik fNIRS+ML" .-> n_thermal
    g_1 -. "stres örtüşmesi" .-> n_emotion
    g_1 -. "aktif/otonom" .-> n_modes
    g_2 -. "CISPR25/ISO11452" .-> n_hardware
    g_2 -. "SOTIF/güneş NIR" .-> a_dms
    g_3 -. "kapalı çevrim IP" .-> p_auto
    g_3 -. "açık L3 kıyas" .-> a_tor
    g_4 -. "eksik modalite" .-> m_fusion
    g_4 -. "ECU nicemleme" .-> m_domain
    g_5 -. "short-sep lock-in" .-> m_artifact
    g_5 -. "saç/IR engeli" .-> p_headrest
    g_6 -. "yerel HVAC" .-> a_hvac
    g_6 -. "taşıt tutması" .-> a_tor
    p_hvac == "ticari HVAC" ==> a_hvac
    p_headrest == "başlık entegrasyonu" ==> a_dms
    m_fusion == "transfer öğrenme" ==> m_domain
    class n_central central;
    class n_thermal subtopic;
    class n_emotion subtopic;
    class n_behavior subtopic;
    class n_hardware subtopic;
    class n_modes subtopic;
    class m_fusion method;
    class m_domain method;
    class m_artifact method;
    class m_confound method;
    class a_tor application;
    class a_hvac application;
    class a_dms application;
    class p_hvac patent_cluster;
    class p_headrest patent_cluster;
    class p_auto patent_cluster;
    class g_1 research_gap;
    class g_2 research_gap;
    class g_3 research_gap;
    class g_4 research_gap;
    class g_5 research_gap;
    class g_6 research_gap;
```

## 3. Önerilen Araştırma Konuları ve Açık Analizi

### 1. G1 — Geçişken Araç Kabininde Isı × Duygu × Bilişsel Yük × SAE L0–L5 Çift-Modlu (EEG+fNIRS) Kapalı Çevrim Ayrıştırma

- **Açık Türü:** `unexplored_intersection`
- **İlgili Alanlar:** Otomotiv Mühendisliği, Makina Mühendisliği, Elektrik-Elektronik Mühendisliği, Mekatronik Mühendisliği
- **Skorlar:** Özgünlük `5/5` • Uygulanabilirlik `3/5` • Etki `5/5` • **Öncelik: `4.50`**
- **Açıklama:** Aktif (L0–L2) ve pasif otonom (L3–L5) sürüş rejimlerinde geçişken ısıl konfor, duygusal stres ve bilişsel yük karıştırıcılarını eşzamanlı EEG+fNIRS ve çok-görevli öğrenmeyle (MTL) ayrıştıran kapalı çevrim kontrol çerçevesi.
- **Neden Araştırılmamış / Kanıt:** NARROWED_GAP — OpenAlex ('EEG fNIRS thermal comfort emotion autonomous manual driving closed-loop HVAC') 1 ilgisiz sonuç; geniş taramada P28 (Lu et al., 2026, kabin ısısı+yol tipi EEG iş yükü; fNIRS/otonom yok) ve P23/S1 (SSRN hakemsiz ön-baskı; kapalı çevrim ML yok) bulundu. Patentte US11383721B2 (Honda) kamera/baş-hareketi odaklıdır.
- **Önerilen Metodoloji:** ISO 14505 uyumlu geçişken iklim odalı sürüş simülatöründe cinsiyet/yaş dengeli faktöriyel deney (aktif vs. L3 × ısıl koşul × duygu/yük); kısa-mesafe optotlu fNIRS + EEG; bağlam-koşullu MTL ve nedensel temsil ayrıştırması.
- **Beklenen Katkı:** Isıl rahatsızlığı duygusal stres ve iş yükünden ayıran ilk açık veri seti ve enerji-duyarlı nöro-HVAC kontrol mimarisi.
- **Çekirdek Makale / Patentler:** P6, P7, P8, P9, P10, P11, P17, P23, P24, P28, US11279204B2, CN121543017A, US10867218B2, US12612075B2, CN121411527A

### 2. G2 — Gerçek EV Yol Koşullarında Titreşim, Güneş NIR, CISPR 25/ISO 11452 ve SOTIF Doğrulama Protokolü

- **Açık Türü:** `validation_testing_gap`
- **İlgili Alanlar:** Elektrik-Elektronik Mühendisliği, Otomotiv Mühendisliği, Makina Mühendisliği
- **Skorlar:** Özgünlük `4/5` • Uygulanabilirlik `4/5` • Etki `5/5` • **Öncelik: `4.35`**
- **Açıklama:** Elektrikli araç güç elektroniği ortamında eşzamanlı EEG+fNIRS sistemlerinin emisyon (CISPR 25), bağışıklık (ISO 11452), yol titreşimi, güneş/DMS IR paraziti ve ISO 21448 (SOTIF) tetikleyici koşulları altında doğrulanması.
- **Neden Araştırılmamış / Kanıt:** CONFIRMED_GAP — OpenAlex ('EEG fNIRS CISPR 25 electric vehicle on-road solar infrared SOTIF ISO 21448') 0 sonuç; Google Patents aynı sorguda 0 eşleşme döndürdü. P22 yalnızca EEG içermekte ve EMC ölçümü yapmamaktadır.
- **Önerilen Metodoloji:** Gerçek EV test pisti ve yarı-yansız odada eşzamanlı EEG+fNIRS, ivmeölçer, NIR piranometre ve DMS/OMS IR LED çakışma kayıtları; CISPR 25/ISO 11452 ölçümü ve demografik adalet dahil SOTIF uç-durum kataloğu.
- **Beklenen Katkı:** Laboratuvar-yol boşluğunu kapatan standartlaştırılmış otomotiv nöro-algılama V&V kıyaslama protokolü.
- **Çekirdek Makale / Patentler:** P1, P2, P4, P18, P19, P21, P22, US20240400114A1, US11091168B2, EP4651800A1

### 3. G3 — OEM IP Kümelerine Karşılık Açık Bilimde Güven-Kalibreli L3 Devralma (TOR) ve Kapalı Çevrim Güvenlik Mimarisi

- **Açık Türü:** `academic_patent_gap`
- **İlgili Alanlar:** Otomotiv Mühendisliği, Mekatronik Mühendisliği
- **Skorlar:** Özgünlük `4/5` • Uygulanabilirlik `3/5` • Etki `5/5` • **Öncelik: `4.10`**
- **Açıklama:** Toyota/Lear/GM patentlerinin ötesinde, akademide tekrarlanabilir, otomasyona güven-kalibreli, EEG+fNIRS tabanlı kapalı çevrim SAE L3 devralma ve ISO 26262-9 uyumlu güvenlik mimarisi geliştirilmesi.
- **Neden Araştırılmamış / Kanıt:** NARROWED_GAP — OpenAlex 2 genel teslimat/tez (MEDIATOR 2021) döndürdü; Google Patents'te Affectiva US10922567B2 optik beyin fNIRS'i değil NIR yüz görüntüsü işlemektedir. Kapalı çevrim güven-kalibreli EEG+fNIRS TOR açık kıyaslaması eksiktir.
- **Önerilen Metodoloji:** Simülasyon ve kapalı pistte EEG tehlike/uyanıklık yanıtlarını fNIRS güven/algısal yük kestirimiyle CAN/kamera doğrulamasına bağlayan, HARA/ASIL-farkındalıklı adaptif uyarı ve MRM geçiş mimarisi.
- **Beklenen Katkı:** Tescilli OEM sistemleriyle akademik nörobilim arasındaki köprüyü kuran açık L3 TOR doğrulama çerçevesi.
- **Çekirdek Makale / Patentler:** P2, P15, P16, P18, US20240400114A1, US20210153792A1, US10867218B2, US12612075B2, CN120381272B

### 4. G4 — Eksik-Modalite Dayanıklı, Kişiden Bağımsız ve Gömülü ECU'ya Ölçeklenebilir Çok-Modlu Füzyon Boru Hattı

- **Açık Türü:** `trl_scalability_gap`
- **İlgili Alanlar:** Elektrik-Elektronik Mühendisliği, Mekatronik Mühendisliği
- **Skorlar:** Özgünlük `4/5` • Uygulanabilirlik `4/5` • Etki `4/5` • **Öncelik: `4.00`**
- **Açıklama:** Güneş ışığı veya temas kaybı altında tek modalite çöktüğünde zarif bozunma sağlayan, kişiler-arası alan uyarlamalı ve gömülü otomotiv ECU/SoC için nicemlenmiş çift-hızlı EEG+fNIRS çıkarım mimarisi.
- **Neden Araştırılmamış / Kanıt:** CONFIRMED_GAP — OpenAlex ('missing modality EEG fNIRS driving embedded ECU quantization domain adaptation') 0 sonuç; Google Patents ('missing modality' / 'sensor dropout' + EEG AND fNIRS vehicle) 0 doğrudan eşleşme döndürdü.
- **Önerilen Metodoloji:** Eğitimde modalite düşürme (modality dropout) ve SQI kapılı dikkat; Cross-Modal Transformer öğretmeninden hafif TC-ResNet/EEGNet öğrencisine bilgi damıtma, tamsayı nicemleme ve gömülü hedef gerçek zamanlı gecikme/güç profillemesi.
- **Beklenen Katkı:** Çevrimdışı yüksek kanallı laboratuvar modellerini otomotiv ECU bütçesine indiren ölçeklenebilir yazılım yığını.
- **Çekirdek Makale / Patentler:** P11, P12, P13, P19, P20, P25, US12662134B2, CN121167647A, CN121716717A, US20240227823A9

### 5. G5 — Otomotiv Sınıfı Güneş/IR ve Hareket Dayanımlı Kuru/Kapasitif EEG + Kısa-Mesafe Lock-In Seyrek fNIRS Donanımı

- **Açık Türü:** `hardware_material_bottleneck`
- **İlgili Alanlar:** Makina Mühendisliği, Elektrik-Elektronik Mühendisliği, Mekatronik Mühendisliği
- **Skorlar:** Özgünlük `5/5` • Uygulanabilirlik `2/5` • Etki `4/5` • **Öncelik: `3.90`**
- **Açıklama:** Başlık veya giyilebilir/ear-EEG formunda saç, ter, titreşim ve güneş/DMS IR ışığına dayanıklı, kısa-mesafe optotlu ve lock-in modülasyonlu hibrit EEG+fNIRS sensör mimarisi.
- **Neden Araştırılmamış / Kanıt:** NARROWED_GAP — OpenAlex ('non-contact headrest fNIRS dry EEG automotive short-separation ambient sunlight') 0 sonuç; patent literatüründe genel başlık montajı ve ortam ışığı filtreleme fikirleri olsa da kısa-mesafe lock-in + kuru EEG araç içi doğrulaması eksiktir.
- **Önerilen Metodoloji:** Çevrimdışı EEG kaynak lokalizasyonuyla seyrek kortikal bölgelere indirgenmiş optik/elektrot yerleşimi, kısa-uzun mesafeli dual-optot lock-in modülasyonu, optik bant-geçiren filtreleme ve triboelektrik/titreşim sönümleyici başlık mekaniği.
- **Beklenen Katkı:** Seri üretim araç içi kabul edilebilirlik ve sinyal bütünlüğü arasındaki donanım/malzeme darboğazını aşan prototip tasarım rehberi.
- **Çekirdek Makale / Patentler:** P21, P22, P26, P27, US12446811B2, US11091168B2, CN121716717A, US20210153792A1

### 6. G6 — SAE L3–L5 Yolcularında EV Taşıt Tutması × Isıl Konfor × Duygu/Güven İçin Hareket-HVAC Eş-Optimizasyonu

- **Açık Türü:** `unexplored_intersection`
- **İlgili Alanlar:** Otomotiv Mühendisliği, Makina Mühendisliği, Mekatronik Mühendisliği
- **Skorlar:** Özgünlük `4/5` • Uygulanabilirlik `3/5` • Etki `4/5` • **Öncelik: `3.75`**
- **Açıklama:** Otonom EV yolcularında taşıt tutması, ısıl rahatsızlık ve otomasyon güvenini aynı nörofizyolojik kestiriciden besleyerek yörünge/ivme-sarsıntı (jerk) planlayıcı ile bölgesel HVAC kontrolünü eş-optimize eden insan-merkezli döngü.
- **Neden Araştırılmamış / Kanıt:** CONFIRMED_GAP — OpenAlex ('EV motion sickness thermal comfort EEG fNIRS HVAC trajectory planning autonomous') 0 sonuç; Google Patents aynı eksende 0 doğrudan eşleşme döndürdü.
- **Önerilen Metodoloji:** P4/P15/P16 tabanlı EEG+fNIRS yolcu durum kestiricisinin çok-amaçlı MPC çerçevesinde hem sarsıntı-sınırlı otonom hız/yörünge hem de ISO 14505 uyumlu yerel HVAC ve EV batarya enerji kısıtlarına bağlanması.
- **Beklenen Katkı:** Konfor, taşıt tutması önleme, güven ve EV enerji verimliliğini birleştiren yeni otonom kabin-şasi eş-kontrol paradigması.
- **Çekirdek Makale / Patentler:** P4, P10, P15, P16, US11279204B2, CN219903983U, US12612075B2, WO2021216232A1

## 4. Akademik Literatür Matrisi

| ID | Başlık | Yazarlar | Yıl | Dergi / Konferans | Atıf | Temel Bulgu | Kısıtlar | DOI / Bağlantı |
|---|---|---|---|---|---:|---|---|---|
| P1 | Concurrent fNIRS and EEG for Brain Function Investigation: A Systematic, Methodology-Focused Review | Rihui Li, Dalin Yang, Feng Fang et al. | 2022 | Sensors | 263 | Eşzamanlı EEG ve fNIRS donanım uyumluluğu, nörovasküler eşleşme ve çok-modlu füzyon yöntemlerini sistematik derler. | Araç içi titreşim, güneş ışığı ve kabin HVAC koşulları dışındaki klinik/bilişsel paradigmalara odaklıdır. | [10.3390/s22155865](https://doi.org/10.3390/s22155865) |
| P2 | A Methodological Review of fNIRS in Driving Research: Relevance to the Future of Autonomous Vehicles | Stephanie Balters, Joseph M. Baker, Joseph W. Geeseman et al. | 2021 | Frontiers in Human Neuroscience | 37 | Taşınabilir fNIRS deney tasarımlarını ve SAE otonomi seviyelerinde bilişsel yük/insan-otomasyon etkileşimini özetler. | Tek-modlu fNIRS odaklıdır; gerçek yol testi ve standart artefakt düzeltme eksikliğine dikkat çeker. | [10.3389/fnhum.2021.637589](https://doi.org/10.3389/fnhum.2021.637589) |
| P3 | EEG/fNIRS Based Workload Classification Using Functional Brain Connectivity and Machine Learning | Jun Cao, Enara Martin Garro, Yifan Zhao | 2022 | Sensors | 66 | Fonksiyonel beyin bağlanırlığı öznitelikleriyle hibrit EEG-fNIRS çok düzeyli zihinsel iş yükü ML sınıflandırması sunar. | Gerçek yol hareket artefaktları yerine kontrollü görevlerde doğrulanmıştır. | [10.3390/s22197623](https://doi.org/10.3390/s22197623) |
| P4 | A Brain Network Analysis Model for Motion Sickness in Electric Vehicles Based on EEG and fNIRS Signal Fusion | Bin Ren, Pengyu Ren, Wenfa Luo et al. | 2024 | Sensors | 5 | EV taşıt tutması için EEG bant öznitelikleri ve fNIRS oksijenasyonunu GCN ile birleştirir (F1: EEG'ye +%11.4, fNIRS'e +%8.2). | Yolcu taşıt tutmasına odaklıdır; sürücü devralma, ısıl konfor ve çok araçlı EV EMC yoktur. | [10.3390/s24206613](https://doi.org/10.3390/s24206613) |
| P5 | Advancing Cognitive Load Detection in Simulated Driving Scenarios Through Deep Learning and fNIRS Data | Mehshan Ahmed Khan, Houshyar Asadi, Mohammad Reza Chalak Qazani et al. | 2025 | Sensors | 4 | Gece-yağmur sürüş simülatöründe N=38 katılımcıyla işitsel n-back görevlerinde fNIRS+DL bilişsel yük tespiti yapar. | Eşzamanlı EEG ve gerçek yol aydınlatma/titreşim bozulmaları yoktur. | [10.3390/s25164921](https://doi.org/10.3390/s25164921) |
| P6 | Supervised machine learning of thermal comfort under different indoor temperatures using EEG measurements | Xin Shan, En-Hua Yang | 2020 | Energy and Buildings | 84 | Farklı iç ortam sıcaklıklarında EEG spektral öznitelikleriyle denetimli ML ısıl konfor tahmini gösterir. | Geçişken/radyant asimetrik araç kabini yerine kararlı bina ortamında yürütülmüştür. | [10.1016/j.enbuild.2020.110305](https://doi.org/10.1016/j.enbuild.2020.110305) |
| P7 | A feasibility study on using fNIRS brain signals to recognize personal thermal sensation and thermal comfort conditions | P. M. Sharooni, M. Maerefat, S. A. Zolfaghari et al. | 2023 | Journal of Exposure Science & Environmental Epidemiology | 6 | 19 °C ve 28.8 °C kararlı koşullarda prefrontal fNIRS ve lojistik regresyonla kişisel ısıl his/konfor ayrımını sınar. | İki sabit sıcaklık; sürüş yükü, radyant asimetri ve EEG füzyonu yoktur. | [10.1038/s41370-023-00609-y](https://doi.org/10.1038/s41370-023-00609-y) |
| P8 | Effects of Vehicle Air Temperature on Drivers’ Cognitive Abilities Based on EEG | Xianglin Wang, Qian Yang, Yingni Zhai et al. | 2023 | Sustainability | 19 | Araç kabininde 20/23/26/30 °C'de 160 dk maruziyet ve 16 kanallı EEG (N=10 erkek) ile bilişsel etkiyi inceler. | Çok küçük tek-cinsiyet örneklem (N=10); fNIRS, yol hareketi ve kapalı çevrim ML-HVAC yoktur. | [10.3390/su15021673](https://doi.org/10.3390/su15021673) |
| P9 | Effects of driving behavior on human thermal perception and electroencephalogram in vehicles | Xin Xu, Lanping Zhao, Yuxin Hu et al. | 2025 | Transportation Research Part F: Traffic Psychology and Behaviour | 8 | Aktif sürüş davranışının araç içi ısıl algıyı ve EEG yanıtlarını doğrudan modüle ettiğini gösterir. | Eşzamanlı fNIRS veya SAE L3–L5 pasif otonom mod karşılaştırması içermez. | [10.1016/j.trf.2025.02.027](https://doi.org/10.1016/j.trf.2025.02.027) |
| P10 | State-of-the-art thermal comfort models for car cabin Environment | Bingqian Chen, Yubo Lian, Longhui Xu et al. | 2024 | Building and Environment | 67 | Geçişken araç kabininde PMV/PPD, ASHRAE 55 ve ISO 14505'ten kişiselleştirilmiş ML HVAC modellerine geçişi derler. | Kortikal nörogörüntüleme (EEG/fNIRS) boru hatlarını sınırlı derinlikte değerlendirir. | [10.1016/j.buildenv.2024.111825](https://doi.org/10.1016/j.buildenv.2024.111825) |
| P11 | Temporal Convolutional Network-Enhanced Real-Time Implicit Emotion Recognition with an Innovative Wearable fNIRS-EEG Dual-Modal System | Jiafa Chen, Kaiwei Yu, Fei Wang et al. | 2024 | Electronics | 39 | 24 fNIRS + 16 EEG kanallı giyilebilir cihaz ve TC-ResNet (TCN) ile gerçek zamanlı örtük duygu tanıma sunar. | Sürüş stresi/öfke veya kabin iklimi yerine genel duygu uyaranlarıyla doğrulanmıştır. | [10.3390/electronics13071310](https://doi.org/10.3390/electronics13071310) |
| P12 | Validation of a Light EEG-Based Measure for Real-Time Stress Monitoring during Realistic Driving | Nicolina Sciaraffa, Gianluca Di Flumeri, Daniele Germano et al. | 2022 | Brain Sciences | 64 | Simüle sürüşte (N=20) yalnızca 2 ıslak EEG sensörüyle kalibrasyonsuz gerçek zamanlı stres takibini doğrular. | Kuru/kapasitif donanım, fNIRS ve ısıl ortak değişkenler yoktur. | [10.3390/brainsci12030304](https://doi.org/10.3390/brainsci12030304) |
| P13 | Cross-Subject Emotion Recognition Brain–Computer Interface Based on fNIRS and DBJNet | Xiaopeng Si, Huang He, Jiayue Yu et al. | 2023 | Cyborg and Bionic Systems | 74 | Video uyarımlı fNIRS duygu veritabanı ve kişiler-arası genelleme için DBJNet mimarisini önerir. | Oturur video; araç hareket/güneş ışığı gürültüsü veya EEG füzyonu yoktur. | [10.34133/cbsystems.0045](https://doi.org/10.34133/cbsystems.0045) |
| P14 | Role of machine learning and deep learning techniques in EEG-based BCI emotion recognition system: a review | Priyadarsini Samal, Mohammad Farukh Hashmi | 2024 | Artificial Intelligence Review | 170 | EEG tabanlı BCI duygu tanımada ML/DL mimarilerini derler; nöral sinyallerin maskelemeye direncini vurgular. | Ağırlıklı laboratuvar veri setleri; ekolojik geçerli araç içi veri setleri sınırlıdır. | [10.1007/s10462-023-10690-2](https://doi.org/10.1007/s10462-023-10690-2) |
| P15 | Using fNIRS to Verify Trust in Highly Automated Driving | Jaume R. Perello-March, Christopher G. Burns, Roger Woodman et al. | 2023 | IEEE Transactions on Intelligent Transportation Systems | 38 | Yüksek otonom sürüşte otomasyona güvenin iki ilişkili kortikal hemodinamik mekanizmasını fNIRS ile doğrular. | Gerçek zamanlı ML sınıflandırması, EEG ve kabin çevre değişkenleri içermez. | [10.1109/tits.2022.3211089](https://doi.org/10.1109/tits.2022.3211089) |
| P16 | Safety Decision-Making for Autonomous Vehicles Integrating Passenger Physiological States by fNIRS | Xiaofei Zhang, Haoyi Zheng, Jun Li et al. | 2025 | Cyborg and Bionic Systems | 22 | Yolcu fNIRS fizyolojik durumlarını otonom araç güvenlik karar döngüsüne kapalı çevrim entegre eder. | Eşzamanlı EEG ve ısıl konfor durumları karar döngüsüne dahil edilmemiştir. | [10.34133/cbsystems.0205](https://doi.org/10.34133/cbsystems.0205) |
| P17 | Understanding Mental States in Active and Autonomous Driving with EEG | Prithila Angkan, Paul C. Hungler, Ali Etemad | 2025 | arXiv (Hakemsiz Ön-Baskı) | 0 | N=31 katılımcı ve 3 karmaşıklık düzeyinde aktif vs. otonom sürüşü EEG (yük, yorgunluk, valence, arousal) ile karşılaştırır. | Henüz hakemli değil (arXiv ön-baskı); fNIRS ve ısıl konfor değişkenleri yoktur. | [10.48550/arXiv.2512.09190](https://doi.org/10.48550/arXiv.2512.09190) |
| P18 | Multimodal signatures of takeover readiness under varying hazard and cognitive load conditions | Shiva Azimi, Yasaman Hakiminejad, Luis Gomero et al. | 2027 | Accident Analysis & Prevention (çevrimiçi 2026) | 0 | Pasif izleme, NDRT ve tehlike bağlamında devralma hazırlığının çok-modlu imzalarını inceler. | Çok yeni çalışma; dışsal tekrarlama ve açık yol SAE L3 doğrulaması sınırlıdır. | [10.1016/j.aap.2026.108911](https://doi.org/10.1016/j.aap.2026.108911) |
| P19 | Multimodal fNIRS–EEG sensor fusion: Review of data-driven methods and perspective for naturalistic brain imaging | Tomás Codina, Benjamin Blankertz, Alexander von Lühmann | 2025 | Imaging Neuroscience | 31 | Doğal beyin görüntülemesi için veri güdümlü (denetimsiz simetrik) fNIRS-EEG füzyon yöntemlerini kıyaslar. | Otomotiv kabin artefaktları, EV EMI ve gömülü ECU gerçek zamanlı kısıtlarını kapsamaz. | [10.1162/imag.a.974](https://doi.org/10.1162/imag.a.974) |
| P20 | EF-Net: Mental State Recognition by Analyzing Multimodal EEG-fNIRS via CNN | Aniqa Arif, Yihe Wang, Rui Yin et al. | 2024 | Sensors | 70 | Kişiden bağımsız (subject-independent) zihinsel durum tanıma için hibrit EEG-fNIRS EF-Net CNN sunar. | Çevrimdışı kıyaslama verisi; eksik-modalite veya hareket bozulmalı sürüş yoktur. | [10.3390/s24061889](https://doi.org/10.3390/s24061889) |
| P21 | Wireless ear EEG to monitor drowsiness | Ryan Kaveh, Carolyn Schwendeman, Leslie Pu et al. | 2024 | Nature Communications | 100 | 35 saatlik kayıtta kuru elektrotlu kablosuz kulak içi EEG (ear-EEG) ile uyuklama takibini kanıtlar. | Çevrimdışı sınıflandırma; fNIRS ve yüksek genlikli EV titreşim/EMI dayanımı yoktur. | [10.1038/s41467-024-48682-7](https://doi.org/10.1038/s41467-024-48682-7) |
| P22 | Signal Quality Comparison of Wireless Dry and Wired Wet EEG Systems in Driving Conditions | Seonghyeon Kim, Jaesik Yang, Chung-Un Kim et al. | 2025 | Transactions of the Korean Society for Noise and Vibration Engineering | 1 | Elektrikli araçta 4 gerçek yol senaryosunda kablosuz kuru vs. kablolu ıslak aktif EEG sinyal kalitesini karşılaştırır. | Yalnızca EEG; fNIRS veya CISPR 25 spektrum ölçümü içermez. | [10.5050/ksnve.2025.35.3.253](https://doi.org/10.5050/ksnve.2025.35.3.253) |
| P23 | Effects of temperature and lighting on drivers’ neural responses: Evidence from EEG and fNIRS during simulated driving | Chao Wang, Yao Xiao, Xiaojun Cheng et al. | 2026 | SSRN (Hakemsiz Ön-Baskı) | 0 | S1: Simüle sürüşte sıcaklık ve aydınlatma etkisini EEG+fNIRS ile birlikte inceleyen nadir ön-baskı. | Henüz hakemli değil (SSRN ön-baskı); kapalı çevrim ML HVAC/kontrol yoktur. | [10.2139/ssrn.7518013](https://doi.org/10.2139/ssrn.7518013) |
| P24 | Deciphering neural signatures of thermal perception: A fine-grained Electroencephalogram (EEG) analysis approach | Arash Pourghorban, Victor W-C Chang, Jin Zhou | 2025 | Measurement | 6 | S2: İç ortam ısıl algısının ince taneli EEG nöral imzalarını analiz eder. | Araç kabini dışı iç ortam odaklıdır; fNIRS ve sürüş yükü yoktur. | [10.1016/j.measurement.2025.117378](https://doi.org/10.1016/j.measurement.2025.117378) |
| P25 | Feature Alignment in Cross-Modal Transformers for Robust Multimodal Neuroimaging Classification: An EEG–fMRI and EEG–fNIRS Study | Mohammad Hosseini, Cheol-Hong Min | 2026 | IEEE Access | 0 | S4: EEG-fMRI ve EEG-fNIRS için çapraz-modal Transformer öznitelik hizalamasını önerir. | Araç içi doğrulama ve gömülü ECU nicemleme/gecikme testi yoktur. | [10.1109/access.2026.3758481](https://doi.org/10.1109/access.2026.3758481) |
| P26 | Hybrid Integrated Wearable Patch for Brain EEG-fNIRS Monitoring | Boyu Li, Mingjie Li, Jie Xia et al. | 2024 | Sensors | 19 | S5: Eş-konumlu senkronize yüzey EEG ve derin serebral fNIRS hibrit giyilebilir yamasını geliştirir. | Uzun süreli araç kabini güneş IR, ter ve titreşim testleri yoktur. | [10.3390/s24154847](https://doi.org/10.3390/s24154847) |
| P27 | A Comprehensive Review of Unobtrusive Biosensing in Intelligent Vehicles: Sensors, Algorithms, and Integration Challenges | Shiva Maleki Varnosfaderani, Mohd. Rizwan Shaikh, Mohamad Forouzanfar | 2025 | Bioengineering | 13 | S6: Akıllı araçlarda göze batmayan biyo-algılama sensörleri, algoritmaları ve entegrasyon zorluklarını derler. | Geniş fizyolojik kapsamlı olup devre düzeyinde hibrit EEG-fNIRS EMC/optik paketlemesine derinlemesine inmez. | [10.3390/bioengineering12060669](https://doi.org/10.3390/bioengineering12060669) |
| P28 | Effects of cabin thermal conditions and road type on driver workload and performance: A driving simulator study | Biao Lu, Xinyue Liu, Pengfei Zhang et al. | 2026 | Traffic Injury Prevention | 0 | Ters-arama bulgusu: Kabin ısıl koşulları ve yol tipinin EEG kaynaklı sürücü iş yükü ve performansına etkisini inceler. | Yalnızca simüle manuel sürüş EEG; fNIRS, duygu ayrıştırma ve SAE L3–L5 otonom mod yoktur. | [10.1080/15389588.2026.2682437](https://doi.org/10.1080/15389588.2026.2682437) |

## 5. Patent ve Endüstriyel Fikri Mülkiyet Matrisi

| Patent No | Başlık | Sahip (Assignee) | Yıl | CPC Kodları | Teknik Yaklaşım | Bağlantı |
|---|---|---|---|---|---|---|
| `US11279204B2` | Vehicle and method for controlling the same | Hyundai Motor Co, Kia Motors Corp | 2019 | B60H1/00642, B60H1/00735, B60H1/00814 | Döngüsel HVAC akışı değiştirerek duygu geri bildirimi en yüksek modu seçer. | [Google Patents](https://patents.google.com/patent/US11279204B2/en) |
| `CN219903983U` | Vehicle sleep assisting system and vehicle | Beijing Electric Vehicle Co Ltd | 2023 | - | Hafif kablosuz EEG geri beslemesiyle uyku destekli kabin ortamı oluşturur. | [Google Patents](https://patents.google.com/patent/CN219903983U/en) |
| `CN121543017A` | A Sleep Thermal Comfort Adaptive Regulation Method Based on EEG Neurofeedback | Hainan Medical University | 2025 | A61B5/4806, A61B5/369, A61B5/7235 | Uyku odaklı alın EEG-LSTM ısıl konfor regülasyonu. | [Google Patents](https://patents.google.com/patent/CN121543017A/en) |
| `US11511598B2` | Apparatus and method for controlling air conditioning of vehicle | LG Electronics Inc | 2019 | B60H1/00642, A61B5/01 | Mevcut otomotiv kamera-termal ML hakimiyetini temsil eder. | [Google Patents](https://patents.google.com/patent/US11511598B2/en) |
| `US20240400114A1` | Brainwave analysis for transfer of control in semi-autonomous vehicles | Toyota Motor Corp, TEMNA | 2023 | B60W60/005, A61B5/16, A61B5/18 | Kavrama başarısızlığında otonom kontrolü koruyan veya devralan AHDAS mimarisi. | [Google Patents](https://patents.google.com/patent/US20240400114A1/en) |
| `US20210153792A1` | System and method for determining the perceptual load and the level of stimulus perception of a human brain | Toyota Motor Europe NV SA, UCL Business Ltd | 2018 | A61B5/1455, A61B5/16, A61B5/18 | Beyin metabolik aktivitesiyle algısal yük/uyaran algısını kestiren optik sistem. | [Google Patents](https://patents.google.com/patent/US20210153792A1/en) |
| `CN121716717A` | Method and system for identifying brain-controlled vehicle intention of driver based on neural mechanism guidance | Jilin University | 2026 | - | Çalışma zamanında hareket/EMI dirençli fNIRS ile motor imgelem çözümü. | [Google Patents](https://patents.google.com/patent/CN121716717A/en) |
| `US12662134B2` | Driver assistance system and method using electroencephalogram | Hyundai Mobis Co Ltd | 2023 | B60W40/08, A61B5/18, A61B5/24 | Araç modu/hız penceresiyle şartlandırılmış ADAS EEG işleme. | [Google Patents](https://patents.google.com/patent/US12662134B2/en) |
| `US10867218B2` | Biometric sensor fusion to classify vehicle passenger state | Lear Corp | 2018 | G06V40/20, A61B5/165, A61B5/0205 | Kabin karşı önlemleri ve L1–L2 geçişleri için güven-ağırlıklı çok-modlu ağ. | [Google Patents](https://patents.google.com/patent/US10867218B2/en) |
| `US12612075B2` | Determining emotional state of a vehicle occupant | GM Global Technology Operations LLC | 2024 | B60W60/001, G06V20/59, A61B5/00 | Kişiselleştirilmiş otonom sürüş davranışı adaptasyonu. | [Google Patents](https://patents.google.com/patent/US12612075B2/en) |
| `CN121167647A` | Multi-mode feature fusion-based driver emotion recognition method and system | UESTC Zhongshan Institute | 2025 | - | Hafif EEGNet kodlayıcılı çok-modlu sürücü duygu tanıma. | [Google Patents](https://patents.google.com/patent/CN121167647A/en) |
| `CN120381272B` | Method and system for psychological monitoring of driver based on electroencephalogram signals | Jiangxi University of Technology | 2025 | G06F18/241, A61B5/165, A61B5/18 | Kayan pencere eşiğiyle parazit bastırmalı ADAS eskalasyonu. | [Google Patents](https://patents.google.com/patent/CN120381272B/en) |
| `US12446811B2` | Biosignal integration with vehicles and movement | Neurovigil Inc | 2024 | A61B5/165, A61B5/18, A61B5/251 | Konturlu başlık içi kablosuz kapasitif algılama. | [Google Patents](https://patents.google.com/patent/US12446811B2/en) |
| `US11733775B2` | Convenient device control apparatus for vehicle and method thereof | Hyundai Motor Co, Kia Motors Corp | 2019 | G06F3/015, B60R16/037 | Eller-serbest kabin içi aktif SSVEP arayüzü. | [Google Patents](https://patents.google.com/patent/US11733775B2/en) |
| `US11091168B2` | Autonomous driving support systems including vehicle headrest monitoring devices | TEMNA | 2019 | B60W50/0098, A61B5/163, A61B5/242 | Konum-kalibreli beyin dalgası haritası ile otonom destek. | [Google Patents](https://patents.google.com/patent/US11091168B2/en) |
| `US12358370B2` | Closed-loop real time SSVEP-based heads-up display to control in vehicle features using deep learning | TEMNA, UConn Health | 2022 | B60R1/00, A61B5/369, A61B5/725 | Kapalı çevrim derin öğrenmeli HUD-BCI. | [Google Patents](https://patents.google.com/patent/US12358370B2/en) |
| `EP4651800A1` | Method for assessing a vital parameter of a passenger, system and motor vehicle | Audi AG | 2023 | B60R16/037, A61B5/1118 | Kamera-bağlam doğrulamalı kabin vital izleme. | [Google Patents](https://patents.google.com/patent/EP4651800A1/en) |
| `US11813060B2` | System and method for biometric evoked response monitoring and feedback | Lear Corp | 2020 | A61B5/18, A61B5/369 | Algılanmayan uyarıyı tespit eden kapalı çevrim HMI. | [Google Patents](https://patents.google.com/patent/US11813060B2/en) |
| `US20240227823A9` | Emotional state assessment with dynamic use of physiological sensor responses | GM Global Technology Operations LLC | 2022 | A61B5/165, B60W50/0098 | Eksik-modalite dayanımlı duygu/stres kestirim konsepti. | [Google Patents](https://patents.google.com/patent/US20240227823A9/en) |
| `CN121411527A` | A brain-computer interface personalized local temperature control system and method | Zhejiang Sci-Tech University | 2025 | - | Kişiselleştirilmiş mikro-iklim BCI kontrol denemesi. | [Google Patents](https://patents.google.com/patent/CN121411527A/en) |
| `WO2021216232A1` | Machine learning algorithm for controlling thermal comfort | Gentherm Inc | 2021 | B60H1/00642, G06N20/20 | Topluluk öğrenmeli koltuk iklim kontrolü. | [Google Patents](https://patents.google.com/patent/WO2021216232A1/en) |
| `DE102016123159A1` | Apparatus and method for detecting a driver condition based on biometric signals of the driver | Hyundai Motor Co, Kia Motors Corp, GIST | 2016 | A61B5/18, A61B5/026 | İlk dönem hibrit çok-modlu biyometrik yorgunluk sistemi. | [Google Patents](https://patents.google.com/patent/DE102016123159A1/en) |

## 6. Disiplinlerarası Olgunluk: Akademi vs. Patent

| Düğüm | Kategori | Olgunluk | Alanlar | Makale | Patent |
|---|---|---|---|---:|---:|
| Kabin İçi EEG-fNIRS ve ML | `central` | `emerging` | Otomotiv Mühendisliği, Mekatronik Mühendisliği, Elektrik-Elektronik Mühendisliği, Makina Mühendisliği | 28 | 22 |
| Isı Konforu ve HVAC | `subtopic` | `under_explored` | Makina Mühendisliği, Otomotiv Mühendisliği, Elektrik-Elektronik Mühendisliği | 8 | 5 |
| Kabin İçi Duygu Durumu | `subtopic` | `emerging` | Elektrik-Elektronik Mühendisliği, Mekatronik Mühendisliği, Otomotiv Mühendisliği | 6 | 6 |
| Otonom Devralma ve Davranış | `subtopic` | `emerging` | Otomotiv Mühendisliği, Mekatronik Mühendisliği | 7 | 5 |
| Hibrit EEG-fNIRS Donanımı | `subtopic` | `emerging` | Elektrik-Elektronik Mühendisliği, Mekatronik Mühendisliği, Makina Mühendisliği | 5 | 5 |
| Sürücülü vs Otonom Farkları | `subtopic` | `under_explored` | Otomotiv Mühendisliği, Mekatronik Mühendisliği | 4 | 4 |
| Çok-Modlu Derin Füzyon | `method` | `well_studied` | Elektrik-Elektronik Mühendisliği, Mekatronik Mühendisliği | 7 | 3 |
| Kişiler-Arası Alan Uyarlama | `method` | `emerging` | Elektrik-Elektronik Mühendisliği, Mekatronik Mühendisliği | 4 | 2 |
| Artefakt ve Optik Telafi | `method` | `under_explored` | Elektrik-Elektronik Mühendisliği, Makina Mühendisliği, Mekatronik Mühendisliği | 4 | 2 |
| Karıştırıcı Ayrıştırma MTL | `method` | `white_space` | Elektrik-Elektronik Mühendisliği, Otomotiv Mühendisliği, Makina Mühendisliği | 1 | 0 |
| Otonom L3-L5 Devralma | `application` | `emerging` | Otomotiv Mühendisliği, Mekatronik Mühendisliği | 5 | 4 |
| Kişisel EV İklimlendirme | `application` | `under_explored` | Makina Mühendisliği, Otomotiv Mühendisliği | 3 | 4 |
| Adaptif HMI ve DMS/OMS | `application` | `emerging` | Otomotiv Mühendisliği, Mekatronik Mühendisliği, Elektrik-Elektronik Mühendisliği | 4 | 6 |
| OEM Biyometrik HVAC Patentleri | `patent_cluster` | `patent_heavy` | Otomotiv Mühendisliği, Makina Mühendisliği | 1 | 5 |
| Başlık-Koltuk EEG Patentleri | `patent_cluster` | `patent_heavy` | Mekatronik Mühendisliği, Elektrik-Elektronik Mühendisliği, Otomotiv Mühendisliği | 1 | 6 |
| Otonom Sürücü Durumu Patentleri | `patent_cluster` | `patent_heavy` | Otomotiv Mühendisliği, Elektrik-Elektronik Mühendisliği | 2 | 8 |
| Isı-Duygu-Mod Ayrıştırma Açığı | `research_gap` | `white_space` | Otomotiv Mühendisliği, Makina Mühendisliği, Elektrik-Elektronik Mühendisliği, Mekatronik Mühendisliği | 1 | 0 |
| EV EMC ve SOTIF Test Açığı | `research_gap` | `white_space` | Elektrik-Elektronik Mühendisliği, Otomotiv Mühendisliği, Makina Mühendisliği | 1 | 0 |
| Güven-Kalibreli TOR Açığı | `research_gap` | `under_explored` | Otomotiv Mühendisliği, Mekatronik Mühendisliği | 2 | 2 |
| Eksik-Modalite ECU Açığı | `research_gap` | `white_space` | Elektrik-Elektronik Mühendisliği, Mekatronik Mühendisliği | 1 | 1 |
| Güneş-Dirençli Başlık Sensörü | `research_gap` | `white_space` | Makina Mühendisliği, Elektrik-Elektronik Mühendisliği, Mekatronik Mühendisliği | 1 | 2 |
| Taşıt Tutması-HVAC Eş-Kontrol | `research_gap` | `white_space` | Otomotiv Mühendisliği, Makina Mühendisliği, Mekatronik Mühendisliği | 1 | 0 |
