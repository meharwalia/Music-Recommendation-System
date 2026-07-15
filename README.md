# Music Recommendation System (KNN & Gemini)

A Python-based recommendation engine that analyzes a public Spotify playlist, processes its tracks, and uses K-Nearest Neighbors (KNN) to recommend matching songs from a local music dataset.

---

## 🚀 How It Works

The system operates in four main steps:

### 1. Spotify Playlist Extraction
The script connects to the official Spotify Web API using the **Spotipy** library and Spotify OAuth flow, fetching track names and artists from the provided playlist link.

### 2. Metadata Scraping & Classification
For each song in the playlist, the engine:
* Scrapes popularity metrics (listeners and scrobble count) from **Last.fm**.
* Uses **Google Gemini API (`gemini-2.5-flash`)** to dynamically classify the track's genre and estimate its BPM.

### 3. Metric Averaging
Calculates the aggregate features of the playlist:
* Average BPM
* Average popularity (ratio of scrobbles to listeners)
* Most frequent genres and artists

### 4. KNN Search & Filtering
Builds a K-Nearest Neighbors model using Euclidean distance to compare the playlist's average feature vector against all candidate songs in a pre-cleaned dataset (`dataset_clean.csv`). It filters out tracks already in the input playlist and outputs the top 5 best recommendations.

---

## 🛠 Setup & Usage

### 1. Prerequisites
Install the required Python packages:
```bash
pip install requests beautifulsoup4 numpy google-genai python-dotenv
```

### 2. Configuration
Create a `.env` file in the root directory and add your Google Gemini API key and Spotify Developer credentials:
```env
api_key=YOUR_GEMINI_API_KEY
client_id=YOUR_SPOTIFY_CLIENT_ID
client_secret=YOUR_SPOTIFY_CLIENT_SECRET
```

### 3. Running the Recommender
Execute the script:
```bash
python3 musicRecommender.py
```
When prompted, paste a public Spotify playlist link (e.g. `https://open.spotify.com/playlist/...`).

---

## 🎵 Sample Test Playlists

Use these placeholders to save your favorite Spotify playlist links for testing:

* **Sample Playlist 1:** `https://open.spotify.com/playlist/23o6NTtLxErCx5dxX3QeUo?si=e2aa41685a5f4f2a`
* **Sample Playlist 2:** `https://open.spotify.com/playlist/0tUmBYEtxLMs1OkmPjw235?si=1000291ae3d54ec4`
* **Sample Playlist 3:** `https://open.spotify.com/playlist/6Xnv8e19HdxHonfFtOaWj9?si=fc37601ed2154612`