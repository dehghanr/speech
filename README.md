# Speech Analysis for Mild Cognitive Impairment Detection

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

This repository contains the code and analysis pipeline for automated speech analysis during a dual-task upper extremity frailty (UEF) test to identify mild cognitive impairment (MCI).

## 📋 Table of Contents
- [Overview](#overview)
- [Study Background](#study-background)
- [Repository Structure](#repository-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Speech Features](#speech-features)
- [Key Findings](#key-findings)
- [Citation](#citation)
- [Contact](#contact)
- [License](#license)

## 🔬 Overview

This project demonstrates a novel approach to cognitive screening using **speech biomarkers** captured during a brief 20-second dual-task motor assessment. By analyzing how people count backward while performing rapid arm movements, we can identify markers of cognitive decline that distinguish between cognitively healthy individuals and those with mild cognitive impairment (MCI).

### Key Innovations:
- ✅ **Non-invasive**: Uses only audio recordings
- ✅ **Scalable**: Works with everyday devices (laptops, smartphones)
- ✅ **Brief**: Only 20 seconds of recording needed
- ✅ **Automated**: End-to-end processing using AI (Whisper + custom algorithms)
- ✅ **Clinically Relevant**: AUC = 0.79 for MCI discrimination when combined with demographics

## 📖 Study Background

### Study Population
This analysis used baseline data from the **Healthy Minds for Life (HML)** study, part of the Precision Aging Network (PAN). The study enrolled **630 community-dwelling adults aged 50–79 years** across four U.S. academic sites (University of Arizona, Johns Hopkins, Emory, University of Miami).

After quality control for audio quality and automated processing, **319 participants** were included in the final analysis:
- **209 cognitively healthy** (MoCA ≥ 26)
- **110 with MCI** (MoCA 18-25)

### Dual-Task UEF Protocol
Participants performed:
1. **Motor task**: Rapid elbow flexion-extension for 20 seconds
2. **Cognitive task**: Counting backward aloud from a random two-digit number

Audio was recorded via built-in laptop/smartphone microphones during video conferencing (Zoom), making it highly scalable for remote assessments.

### Cognitive Assessment
Cognitive status was evaluated using the **Montreal Cognitive Assessment (MoCA)**:
- **Normal**: MoCA ≥ 26
- **MCI**: MoCA 18-25
- **Dementia/Severe**: MoCA < 18 (excluded)

## 📁 Repository Structure

```
speech/
├── README.md                           # This file
├── requirements.txt                    # Python dependencies
├── notebooks/
│   ├── 1_speech_transcription.ipynb   # Whisper-based speech-to-text
│   └── 2_transcript_analysis.ipynb    # Feature extraction & analysis
└── LICENSE                             # MIT License
```

## 🛠️ Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager
- ~10GB disk space for Whisper models (if using 'large' model)

### Step 1: Clone the Repository
```bash
git clone https://github.com/dehghanr/speech.git
cd speech
```

### Step 2: Create Virtual Environment (Recommended)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Additional Setup for Whisper
The Whisper model requires `ffmpeg`. Install it:

**Windows:**
```bash
# Using Chocolatey
choco install ffmpeg

# Or download from: https://ffmpeg.org/download.html
```

**macOS:**
```bash
brew install ffmpeg
```

**Linux:**
```bash
sudo apt update && sudo apt install ffmpeg
```

## 🚀 Usage

### Step 1: Speech Transcription

Use `1_speech_transcription.ipynb` to convert audio files to timestamped transcripts.

**Input:** MP3 audio files  
**Output:** Excel files with word-level transcriptions and confidence scores

```python
# Example usage in notebook
audio_path = "path/to/audio_file.mp3"
df = transcriptor(audio_path, model_size="large")
df.to_excel("transcription.xlsx", index=False)
```

**Batch processing** is supported for multiple files at once.

### Step 2: Feature Extraction & Analysis

Use `2_transcript_analysis.ipynb` to extract speech features and perform statistical analysis.

**Input:** Excel transcription files  
**Output:** 
- Speech features dataset
- Statistical analysis results
- Visualization plots

```python
# Example usage in notebook
df = pre_process(data_folder, "transcript.xlsx", confidence_threshold=0.75)
features_df = feature_extraction(df)
```

### Customization
Both notebooks contain clearly documented functions with parameters you can adjust:
- `model_size`: Whisper model size (tiny, base, small, medium, **large**)
- `confidence_threshold`: Minimum transcription confidence (default: 0.75)
- `excluded_subjects`: List of participant IDs to exclude

## 🎯 Speech Features

We extract **9 speech biomarkers** across three domains (Table 1 from paper):

### 1. Articulatory and Timing (5 features)
| Feature | Description |
|---------|-------------|
| **Articulation duration (s)** | Mean duration to articulate a single number |
| **Articulation Variability (n.u)** | Standard deviation of pronunciation duration divided by the mean, providing a normalized measure of speech rhythm variability |
| **Voice Time (s)** | Cumulative time spent actively speaking the numbers |
| **Pause Time (s)** | Cumulative time of silence between spoken numbers |
| **Voice Time Ratio (n.u)** | Ratio of voice time to the total analyzed duration (20 seconds) |

### 2. Pausing and Hesitation (2 features)
| Feature | Description |
|---------|-------------|
| **Number of long pauses (>1.5s)** | Count of hesitations longer than 1.5 seconds |
| **Longest Pause (s)** | Duration of the single longest silent interval between spoken numbers during the task |

### 3. Counting Performance (2 features)
| Feature | Description |
|---------|-------------|
| **Number of Counting** | Total count of numbers articulated within 20 seconds |
| **Number of Counting Errors** | Not following the correct backward-counting sequence, such as skipping a number, repeating a number, or mispronouncing the number |

## 📊 Key Findings

### Group Differences (Cognitively Healthy vs. MCI)
Compared to cognitively healthy individuals, those with MCI:
- ⬆️ Spoke **more slowly** (longer articulation duration)
- ⬆️ Had **more variability** in speech rhythm
- ⬆️ Experienced **more and longer pauses**
- ⬇️ Produced **fewer words** overall
- ⬇️ Had **lower voice time ratios**

All speech features were significantly associated with MoCA scores (p < 0.05).

### Discriminative Performance (AUC)
| Model | Features | AUC | 95% CI |
|-------|----------|-----|--------|
| Model 1 | Demographics only (age, sex, BMI) | 0.56 | [0.49, 0.63] |
| Model 2 | Demographics + PROs* | 0.70 | [0.64, 0.76] |
| **Model 3** | **Speech features only** | **0.72** | **[0.66, 0.78]** |
| **Model 4** | **Combined (all features)** | **0.79** | **[0.73, 0.84]** |

*PROs = Patient-reported outcomes (memory concerns, comorbidities)

### Clinical Implications
- Speech analysis during dual-task testing provides **objective, quantifiable biomarkers** of cognitive function
- Can be deployed **remotely** using everyday technology (laptops, smartphones)
- Suitable as a **first-line screening tool** to triage adults for further cognitive evaluation
- Combines well with traditional demographics and patient-reported outcomes

## 📄 Citation

If you use this code or methodology in your research, please cite our paper:

```bibtex
@article{dehghan2025speech,
  title={Speech Analysis During Dual-Task Upper Extremity Frailty Test for Mild Cognitive Impairment Detection},
  author={[Authors]},
  journal={[Journal Name]},
  year={2025},
  volume={XX},
  pages={XXX-XXX},
  doi={[DOI]}
}
```

**Abstract:**  
Speech analysis is a promising, non-invasive tool for brain health monitoring, yet most protocols use single-task, clinic-based recordings. We examined whether speech features captured during a brief 20-second upper extremity frailty (UEF) dual-task test are associated with cognitive status and can help identify mild cognitive impairment (MCI). Among 319 participants (209 cognitively healthy, 110 with MCI), automated speech analysis yielded markers of global cognition, supporting its use as a scalable, remote first-line screening tool.

## 👥 Contact

**Developer:**  
**Mohammad Dehghan Rouzi**  
AI Scientist at UCLA Health  
📧 Email: mrouzi@mednet.ucla.edu | mhm.rouzi@gmail.com  
🔗 LinkedIn: [linkedin.com/in/mohammad-dehghan-rouzi](https://www.linkedin.com/in/mohammad-dehghan-rouzi/)  
💻 GitHub: [@dehghanr](https://github.com/dehghanr)

**Study Information:**  
- Healthy Minds for Life (HML) Study
- Precision Aging Network (PAN)
- Grant: 5U19AG065169

## 📋 Requirements

### Core Dependencies
- Python 3.8+
- whisper-timestamped
- pandas
- numpy
- scipy
- matplotlib
- seaborn
- openpyxl

See `requirements.txt` for complete list with versions.

## 🔒 Data Availability

Due to privacy regulations and IRB restrictions, the raw audio data and participant identifiers cannot be publicly shared. The code provided here can be applied to similar datasets following the same protocol.

**To use this code with your own data:**
1. Collect audio recordings during the dual-task UEF test (20 seconds)
2. Run `1_speech_transcription.ipynb` on your audio files
3. Run `2_transcript_analysis.ipynb` to extract features and analyze

## ⚖️ License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

This work was supported by:
- **Precision Aging Network (PAN)**, NIH Grant 5U19AG065169
- **Healthy Minds for Life (HML)** Study Team
- Participants from University of Arizona, Johns Hopkins University, Emory University, and University of Miami
- MindCrowd platform (https://mindcrowd.org/)

Special thanks to the research coordinators and participants who made this study possible.

---

## 🐛 Issues and Contributions

If you encounter any issues or have suggestions for improvements:
1. Check existing [Issues](https://github.com/dehghanr/speech/issues)
2. Open a new issue with detailed description
3. Contributions via pull requests are welcome!

## 📚 Additional Resources

- [OpenAI Whisper](https://github.com/openai/whisper)
- [Whisper-Timestamped](https://github.com/linto-ai/whisper-timestamped)
- [Montreal Cognitive Assessment (MoCA)](https://www.mocatest.org/)
- [Precision Aging Network](https://precisionaging.arizona.edu/)

---

**Last Updated:** January 2026

