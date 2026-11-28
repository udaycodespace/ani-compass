<h1 align="center">Ani Compass</h1>
 
<p align="center">
  <b>You just finished your favorite anime. Now what?</b>
  <br>
  Type its name. Get the next ones.
</p>
<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-f97316?style=flat-square&logo=scikitlearn&logoColor=white">
  <img alt="Pandas" src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white">
  <img alt="NLTK" src="https://img.shields.io/badge/NLTK-16a34a?style=flat-square">
  <img alt="No watch history" src="https://img.shields.io/badge/no%20watch%20history-7c3aed?style=flat-square">
</p>
<p align="center">
  <img src="./project-overview.webp" alt="Ani Compass project overview" width="560">
</p>

## What is this?
 
Ani Compass finds your next anime from the story alone. Type one anime you like and it shows others with a similar plot. No account, no ratings, no watch history.
 
## How it works
 
The work happens in two parts. The first part is done once. The second part runs every time you ask.
 
```mermaid
flowchart TB
    subgraph once ["Done once: learn from the data"]
        direction LR
        D[("15,000 anime<br/>and their summaries")]:::data --> W["Turn words<br/>into numbers<br/>(TF-IDF)"]:::num
        W --> G["Sort anime into<br/>groups of similar<br/>stories<br/>(K-Means)"]:::group
    end
 
    subgraph every ["Every time: answer you"]
        direction LR
        Q(["You type<br/>a title"]):::user --> F{"Spelled<br/>right?"}:::ask
        F -->|"no, fix it<br/>(fuzzy match)"| M["Find the<br/>closest title"]:::fix
        F -->|yes| M
        M --> L["Look up its<br/>group"]:::look
        L --> R(["Anime from<br/>the same group"]):::out
    end
 
    G -. "groups are reused" .-> L
 
    style once fill:#faf5ff,stroke:#c4b5fd,color:#4c1d95
    style every fill:#f0fdf4,stroke:#86efac,color:#14532d
 
    classDef data fill:#e2e8f0,stroke:#475569,color:#0f172a
    classDef num fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef group fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef user fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef ask fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    classDef fix fill:#fce7f3,stroke:#db2777,color:#831843
    classDef look fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef out fill:#dcfce7,stroke:#16a34a,color:#14532d
```
 
| Idea | What it does |
|:--|:--|
| TF-IDF | Gives more weight to words that make a story special |
| K-Means | Puts anime with alike stories in the same group |
| Fuzzy matching | "Bleech" still finds "Bleach" |
| Content-based | Looks at the anime itself, not at other viewers |
 
## Try it
 
```bash
git clone https://github.com/udaycodespace/ani-compass.git
cd ani-compass
```
 
Open `notebooks/Unsupervised_Anime_Recommendation_System.ipynb` and run:
 
```python
get_recommendations("Naruto")
get_recommendations("Bleach")
get_recommendations("Bleech")   # spelling mistake, still works
```
 
## The data
 
The data is the Top 15,000 Ranked Anime list from Kaggle, with two small changes.
 
| Change | Detail |
|:--|:--|
| New file name | `anime_2025.csv` |
| Removed column | `japanese_name` |
 
<p align="center">
  Made by <a href="https://github.com/udaycodespace">Somapuram Uday</a>
</p>
 
