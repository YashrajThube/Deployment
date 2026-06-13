# 🎵 Machine Music Playlist Generation System

## 📌 Overview

The Machine Music Playlist Generation System is an AI-powered music recommendation platform developed using Python, Flask, Librosa, and Machine Learning. The system analyzes uploaded audio files, extracts musical features, predicts music genres, and generates personalized playlists using similarity-based recommendation techniques.

This project combines Audio Signal Processing, Machine Learning, and Web Development to create an intelligent music recommendation experience.

---

## 🚀 Features

* 🎵 Upload Audio Files (MP3, WAV, FLAC, M4A, OGG)
* 🔍 Search Songs by Title or Artist
* 🎸 Genre-Based Playlist Generation
* 🤖 Music Genre Classification using Logistic Regression
* 🎯 Similar Song Recommendation using K-Nearest Neighbors (KNN)
* 🎧 Audio Feature Extraction using Librosa
* 📊 CSV Playlist Export
* 📄 JSON Playlist Export
* 🔗 YouTube Search Integration
* 🎼 Spotify Search Integration
* 📱 Responsive User Interface

---

## 🏗️ System Architecture

![System Architecture](architecture/system-architecture.png)

---

## ⚙️ Technology Stack

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend

* Flask
* Flask-CORS

### Machine Learning

* Scikit-Learn
* Logistic Regression
* K-Nearest Neighbors (KNN)

### Audio Processing

* Librosa

### Data Processing

* Pandas
* NumPy

### Model Storage

* Pickle (.pkl)
* Joblib

---

## 🎵 Audio Features Extracted

The system extracts the following audio features:

### Rhythm Features

* Tempo

### Energy Features

* RMS Mean

### Signal Features

* Zero Crossing Rate (ZCR)

### Frequency Features

* Spectral Rolloff

### MFCC Features

* MFCC 1 to MFCC 13

### Chroma Features

* Chroma 1 to Chroma 12

### Spectrogram Features

* Mel Spectrogram Mean

---

## 🔄 Project Workflow

```text
User Uploads Audio
        ↓
Audio Feature Extraction
        ↓
Feature Mapping
        ↓
Feature Scaling
        ↓
Genre Classification
(Logistic Regression)
        ↓
Song Similarity Matching
(KNN Recommendation Engine)
        ↓
Metadata Matching
        ↓
Playlist Generation
        ↓
YouTube & Spotify Links
        ↓
Final Recommended Playlist
```

---

## 📂 Project Structure

```text
Machine-Music-Playlist-Generation-System/

├── app.py
├── app1.py
├── requirements.txt
├── README.md
├── LICENSE
├── .gitignore
│
├── architecture/
│   └── system-architecture.png
│
├── screenshots/
│
├── artifacts/
│   ├── feature_cols.json
│   ├── fma_nn.pkl
│   ├── fma_scaler.pkl
│   ├── fma_clf.pkl
│   ├── nn.joblib
│   └── scaler.joblib
│
├── templates/
│
├── fma_features_processed.csv
└── fma_song_metadata.csv
```

---

## 📊 Dataset Information

This project uses the Free Music Archive (FMA) Dataset.

Dataset Components:

* Audio Feature Dataset
* Song Metadata Dataset

Metadata Includes:

* Track ID
* Song Title
* Artist Name
* Genre
* Audio Features

---

## 📸 Screenshots

### Home Page

![Home Page](screenshots/home-page.png)

### Upload Audio

![Upload Audio](screenshots/upload-audio.png)

### Search Song

![Search Song](screenshots/search-song.png)

### Genre Recommendation

![Genre Recommendation](screenshots/genre-playlist.png)

### Generated Playlist

![Generated Playlist](screenshots/generated-playlist.png)

---

## 🔌 API Endpoints

| Endpoint            | Method | Description                           |
| ------------------- | ------ | ------------------------------------- |
| /                   | GET    | Home Page                             |
| /generate-playlist  | POST   | Generate Playlist from Uploaded Audio |
| /search-song        | POST   | Search Songs                          |
| /recommend-by-genre | POST   | Genre-Based Playlist Generation       |
| /get-genres         | GET    | Get Available Genres                  |
| /download-csv       | POST   | Download Playlist as CSV              |
| /download-json      | POST   | Download Playlist as JSON             |

---

## 💻 Installation

### Clone Repository

```bash
git clone https://github.com/YashrajThube/Machine-Music-Playlist-Generation-System.git
```

### Move into Project Directory

```bash
cd Machine-Music-Playlist-Generation-System
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Application

```bash
python app1.py
```

### Open Browser

```text
http://127.0.0.1:5000
```

---

## 🔮 Future Enhancements

* Deep Learning Recommendation Models
* Spotify API Integration
* User Authentication
* Personalized User Profiles
* Cloud Deployment
* Real-Time Music Streaming
* Mobile Application

---

## 👨‍💻 Author

**Yashraj Anil Thube**



GitHub: https://github.com/YashrajThube

---

## 📜 License

This project is licensed under the MIT License.
