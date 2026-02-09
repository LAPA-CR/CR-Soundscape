# **CR-Soundscape: Urban Bioacoustics & Citizen Science**

## **About the Project**

**TicoSoundscape** is a research initiative dedicated to mapping the acoustic health of Costa Rican ecosystems—from urban parks in San José to protected cloud forests.

We use **Soundscape Mapping** methodologies to analyze the relationship between three acoustic components:

1. **Biophony:** Sounds produced by biological organisms (birds, insects, amphibians).
2. **Geophony:** Non-biological natural sounds (rain, wind, thunder).
3. **Anthrophony:** Human-generated noise (traffic, sirens, construction).

By leveraging **Citizen Science**, we empower students and volunteers to collect data using their smartphones, creating a high-resolution map of biodiversity and noise pollution.

---

## **Research Lines & Student Participation**

### **Track 1: Citizen Science Data Collection**

* **Objective:** Build a massive, geolocated database of Costa Rican sounds.
* **Activities:** * **Mobile Sampling:** Students use apps (like *EchoMeter* or *Locus Map*) to record 1-minute samples in specific urban coordinates.
* **Metadata Management:** Tagging recordings with weather data, time of day, and precise GPS location.



### **Track 2: Acoustic Indices Analysis**

* **Objective:** Quantify biodiversity without identifying every single species.
* **Activities:** * Implementing **Acoustic Complexity Index (ACI)** and **Bioacoustic Index (BI)** using Python.
* Mapping how anthrophony (noise) correlates with a decrease in biophony (wildlife) in urban areas like the GAM.



### **Track 3: Species Identification (Deep Learning)**

* **Objective:** Automated identification of "indicator species."
* **Activities:** * Training **Convolutional Neural Networks (CNNs)** on Mel-spectrograms.
* Using Transfer Learning with models like **BirdNET** to adapt them to local endemic species.



---

## **Methodological Framework**

We follow the **ISO 12913** standards for soundscape studies and the **Pijanowski et al. (2011)** framework for Soundscape Ecology:

1. **Spatial Sampling:** Utilizing a grid-based approach across urban-to-rural gradients.
2. **Temporal Dynamics:** Capturing the "Dawn Chorus" (approx. 5:00 AM) and "Dusk Chorus" to monitor circadian rhythms of local fauna.
3. **Acoustic Mapping:** Creating heatmaps using GIS (Geographic Information Systems) to visualize "Quiet Sanctuaries" vs. "Acoustic Deserts."

---

## **Getting Started**

### **Prerequisites**

```bash
pip install librosa maad scikit-maad pandas matplotlib

```

*Note: `scikit-maad` (Multitemporal Analysis of Acoustic Diversity) is our primary tool for calculating ecological indices.*

### **How to Contribute**

1. **The "1-Minute Record":** Record a 60-second WAV file in a park. Save it as `YYYYMMDD_HHMM_LAT_LON.wav`.
2. **Process with Python:** Use our `scripts/extract_indices.py` to calculate the ACI of your recording.
3. **Upload:** Submit your data to our Open Map (link in internal wiki).

---

## **Repository Structure**

```bash
TicoSoundscape/
├── collection/         # Protocols for smartphone recording and Citizen Science
├── indices/            # Scripts for ACI, ADI, AEI, and NDSI calculations
├── classification/     # CNN models for bird and frog call identification
├── mapping/            # QGIS templates and Folium (Python) map generation
├── data/               # Samples and CSV metadata (linked to Zenodo/OSF)
└── docs/               # Field guides for Costa Rican species identification

```

---

## **Social & Ecological Impact**

* **Urban Planning:** Providing data to municipalities to design "Green Acoustic Corridors."
* **Conservation:** Identifying presence of endangered species in non-protected areas.
* **Education:** Teaching students to "listen" to their environment as a proxy for ecosystem health.

---

## **Collaboration**

This is an **Open Science** project. We encourage collaboration with Biology, Geography, and Electronic Engineering departments.

**Project Lead:** Marvin Coto, marvin.coto@ucr.ac.cr

**Location:** Universidad de Costa Rica, Costa Rica.

---

<!-- ### **Would you like me to:**

1. Generate a **Python script** using `scikit-maad` to calculate the **Acoustic Complexity Index (ACI)** from a WAV file?
2. Create a **Data Collection Form** (template) that students can use in the field?
3. Draft the README for the **"Voice Banking/Inclusion"** project? -->
