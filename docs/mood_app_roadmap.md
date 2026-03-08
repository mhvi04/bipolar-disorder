# MOOD app roadmap (gebaseerd op deze repo)

## Doel
Een praktische route om van onderzoekscode naar een bruikbare MOOD-app te gaan,
met focus op:
1) betrouwbare mood-inschatting,
2) privacy-by-design,
3) iteratieve verbetering met meetbare KPI's.

---

## 1) Productdefinitie

### 1.1 Output van de app
Gebruik twee outputs naast elkaar:
- **Continue score**: mood op 1-10 schaal (SoMS-achtig).
- **Banding / categorie**: bijvoorbeeld `down`, `stable`, `elevated`.

### 1.2 Meetdoel
- Primair: kwaliteit van mood-voorspelling op continue schaal (bv. CCC/MAE).
- Secundair: gebalanceerde classificatiekwaliteit (UAR/F1), passend bij class imbalance.

---

## 2) Modelstrategie in fasen

### Fase A — MVP (2-6 weken)
Start met klassieke modellen en late fusion:
- Modellen: `SVM` en `Random Forest`.
- Features:
  - audio: MFCC/eGeMAPS,
  - video: AUs/gaze/pose,
  - tekst: transcript + doc2vec (fallback wanneer camera uitstaat).
- Fusion: late fusion met eenvoudige gewichten.

**Waarom:** snel te implementeren, uitlegbaar, en sluit aan op bestaande baseline-richting.

### Fase B — Verbetering (6-12 weken)
- Voeg deep feature learning toe (DDAE/Fisher Vector + DNN).
- Vergelijk single-, bi- en multimodale setup met identieke evaluatie.
- Introduceer calibratie per gebruiker (persoonlijke baseline).

### Fase C — Productierijp (12+ weken)
- Model monitoring (drift, confidence, missing modality rates).
- Fallback policies (audio-only, text-only).
- Klinische guardrails en transparantie in UX.

---

## 3) Data- en privacy-architectuur

### 3.1 Datastromen
- Input: audio/video (optioneel) + tekst + korte self-report check-in.
- Featurelaag:
  - on-device waar mogelijk,
  - server-side alleen afgeleide features opslaan (minimale raw opslag).
- Inference service:
  - retourneert score + band + confidence.

### 3.2 Privacy-by-design
- Expliciete opt-in per modaliteit (tekst/audio/video).
- Korte retentie voor raw data; langere retentie alleen voor geaggregeerde metrics.
- Mogelijkheid tot “privacy mode” (tekst-only).

---

## 4) Aanbevolen experimentmatrix

### 4.1 Modality matrix
- Text-only
- Audio-only
- Video-only
- Audio+Text
- Audio+Video
- Volledig multimodaal

### 4.2 Evaluatie
- Classificatie: UAR, F1, confusion matrix.
- Regressie/continu: CCC, MAE.
- Robustness: prestaties bij ontbrekende modaliteiten.

### 4.3 Prioritering op basis van bestaande resultaten
- Start met combinaties die historisch sterk waren:
  - eGeMAPS + FAUs,
  - Deep + FAUs,
  - text fallback met dbow/doc2vec.

---

## 5) API-contract (MVP voorstel)

### POST `/v1/mood/infer`
Request:
- `user_id` (pseudoniem)
- `timestamp`
- `text`
- `audio_features` (optioneel)
- `video_features` (optioneel)

Response:
- `mood_score` (1-10)
- `mood_band` (`down|stable|elevated`)
- `confidence` (0-1)
- `explanations` (top features/modaliteiten)

---

## 6) KPI's voor productbeslissingen

### Model-KPI
- UAR/F1 (banding)
- CCC/MAE (continue score)
- Missing-modality degradatie < vooraf bepaalde drempel

### Product-KPI
- Daily check-in completion rate
- 7/30-dagen retentie
- Latency p95 inferentie
- % gebruikers in privacy mode

---

## 7) Risico's en mitigatie

- **Class imbalance** → stratified splits, class weighting, UAR als kernmetric.
- **Domain shift** (andere taal/populatie) → periodieke hertraining + drift alerts.
- **Overclaiming in mentale gezondheid** → duidelijke disclaimers: ondersteunend, niet diagnostisch.
- **Gebruikersvertrouwen** → transparante uitleg en instellingen per modaliteit.

---

## 8) Eerste sprintvoorstel (praktisch)

Week 1:
- Definieer labelschaal en UX-copy voor check-ins.
- Bouw text-only baseline endpoint.

Week 2:
- Voeg audiofeatures toe + late fusion met tekst.
- Zet evaluatierapportage op (UAR/F1/CCC).

Week 3:
- Voeg videofeatures toe (AUs/gaze/pose) en fallback-logica.
- Start A/B met “privacy mode” versus “full mode”.

Week 4:
- Calibratie per gebruiker (rolling baseline).
- Release kandidaat met monitoring-dashboard.
