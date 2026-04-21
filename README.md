# 🧠 Cognitive Biases & Logical Fallacies — Wikipedia NLP Dataset

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Wikipedia](https://img.shields.io/badge/Source-Wikipedia-000000?style=for-the-badge&logo=wikipedia&logoColor=white)
![NLP](https://img.shields.io/badge/Domain-NLP-FF6B6B?style=for-the-badge)
![Topics](https://img.shields.io/badge/Topics-50-4CAF50?style=for-the-badge)
![License](https://img.shields.io/badge/License-CC--BY--SA%204.0-blue?style=for-the-badge)

**The first structured, NLP-ready Wikipedia dataset dedicated entirely to human cognitive biases and logical fallacies.**

*Built for researchers, NLP practitioners, and critical thinking enthusiasts.*

</div>

---

## 📌 Why This Dataset Exists

Every day, humans make flawed decisions — influenced by cognitive shortcuts, emotional triggers, and faulty reasoning patterns. Yet there was **no clean, structured NLP dataset** on Kaggle dedicated to this topic.

This dataset changes that.

Scraped directly from Wikipedia, cleaned, enriched with text features, and organized into a ready-to-use CSV — this is your starting point for building misinformation detectors, critical thinking tools, debate AI systems, and text classifiers.

---

## 📊 Dataset at a Glance

| Property | Value |
|---|---|
| **Total Entries** | 50 |
| **Cognitive Biases** | 30 |
| **Logical Fallacies** | 20 |
| **Data Source** | Wikipedia (via `wikipedia-api`) |
| **Format** | `.csv`, `.txt` (individual + combined) |
| **Text Features** | 12 columns |
| **Language** | English |
| **License** | CC BY-SA 4.0 (Wikipedia) |

---

## 🗂️ Project Structure

```
📁 cognitive_biases_project/
│
├── 📁 data/
│   ├── 📁 cognitive_biases/          ← 30 individual .txt files (one per bias)
│   │   ├── confirmation_bias.txt
│   │   ├── dunning_kruger_effect.txt
│   │   ├── anchoring_cognitive_bias.txt
│   │   └── ... (27 more biases)
│   │
│   ├── 📁 logical_fallacies/         ← 20 individual .txt files (one per fallacy)
│   │   ├── ad_hominem.txt
│   │   ├── straw_man.txt
│   │   ├── appeal_to_authority.txt
│   │   └── ... (17 more fallacies)
│   │
│   └── 📁 combined/
│       └── all_topics.txt            ← All 50 topics in one master file
│
├── 📁 output/
│   ├── cognitive_biases_fallacies_dataset.csv   ← 🎯 Main enriched dataset
│   ├── chart1_word_count.png                    ← Word count visualization
│   ├── chart2_sentiment.png                     ← Sentiment analysis chart
│   ├── chart3_reading_level.png                 ← Reading difficulty chart
│   └── README.md                                ← Documentation
│
├── scraper.py                        ← Wikipedia scraping + feature extraction
├── visualize.py                      ← Data analysis + visualization
└── README.md                         ← Main project documentation
```

---

## 📋 CSV Column Reference (12 Columns)

| Column | Type | Description | Example |
|---|---|---|---|
| `category` | string | Topic classification | `"Cognitive Bias"` or `"Logical Fallacy"` |
| `name` | string | Wikipedia article title | `"Confirmation bias"` |
| `summary` | string | First paragraph (Wikipedia extract) | `"Confirmation bias is..."` |
| `full_text` | string | Complete article text | *(full Wikipedia content)* |
| `word_count` | int | Total words in full text | `8586` |
| `char_count` | int | Character count (excluding spaces) | `48945` |
| `sentence_count` | int | Estimated number of sentences | `439` |
| `avg_word_length` | float | Average characters per word | `5.68` |
| `sentiment_score` | float | Polarity score (−1 to +1) | `0.0234` |
| `sentiment_label` | string | Sentiment classification | `"Neutral"`, `"Positive"`, or `"Negative"` |
| `reading_level` | float | Flesch-Kincaid ease score (0-100) | `62.45` |
| `top_keywords` | string | TF-IDF extracted keywords | `"bias, cognitive, effect, study"` |

---

## 🧩 Topics Covered (50 Total)

| Negativity Bias | Optimism Bias | Ostrich Effect |
| Outcome Bias | Overconfidence Effect | Placebo Effect |
| Planning Fallacy | Recency Bias | Self-Serving Bias |
| Status Quo Bias | Stereotyping | Sunk Cost Fallacy |

### 🔴 Logical Fallacies (20)

| | | |
|---|---|---|
| Ad Hominem | Appeal to Authority | Appeal to Emotion |
| Appeal to Nature | Argument from Ignorance | Bandwagon Fallacy |
| Begging the Question | Black Swan Theory | Cherry Picking |
| Circular Reasoning | False Analogy | False Dilemma |
| Gambler's Fallacy | Hasty Generalization | Misleading Vividness |
| Nirvana Fallacy | Post Hoc Ergo Propter Hoc | Red Herring |
| Slippery Slope | Straw Man | |

---

## 📊 Data Insights & Analysis

The `visualize.py` script analyzes the dataset and generates key insights:

### 📏 Article Length Analysis
- **Cognitive Biases:** Average ~2,900 words per article
- **Logical Fallacies:** Average ~2,400 words per article
- → Cognitive Bias articles tend to be ~500 words longer on average
- **Longest:** Confirmation Bias (~8,500 words)
- **Shortest:** Clustering Illusion (~290 words)

### 😊 Sentiment Analysis
- **Cognitive Biases:** Average sentiment score +0.0247 (slightly positive)
- **Logical Fallacies:** Average sentiment score +0.0156 (slightly positive)
- **Distribution:** Mostly neutral Wikipedia tone with balanced perspectives
- Sentiment breakdown across all 50 topics shows predominantly neutral language

### 📚 Reading Level (Flesch-Kincaid Scale: 0-100)
- **Cognitive Biases:** Average reading ease ~62.5 (Medium difficulty)
- **Logical Fallacies:** Average reading ease ~64.2 (Medium difficulty)
- Scale interpretation:
  - 0-30 = Very Hard (college graduate level)
  - 30-50 = Hard (college level)
  - 50-70 = Medium (high school level)  ← Both categories here
  - 70-100 = Easy (elementary school level)

### 🔑 Top Keywords (TF-IDF)
- Most discriminative terms extracted per topic
- Useful for semantic search and topic modeling
- Example: "confirmation bias" article → keywords: bias, cognitive, research, evidence

### 📉 Visualization Charts
Three publication-ready charts are generated:

1. **chart1_word_count.png** — Bar chart showing word count per article with category averages
2. **chart2_sentiment.png** — Scatter plot of sentiment scores across all topics
3. **chart3_reading_level.png** — Histogram of reading difficulty distribution

---

## 🚀 Use Cases

This dataset is ideal for:

```
📌 Text Classification        → Classify text as Bias vs Fallacy
📌 Topic Modeling             → Discover themes with LDA, NMF
📌 Readability Analysis       → Compare linguistic complexity by category
📌 NLP Preprocessing          → Tokenization, stemming, lemmatization, TF-IDF
📌 Misinformation Detection   → Train ML models to spot flawed reasoning
📌 Critical Thinking AI       → Build debate assistants & fact-checkers
📌 Semantic Search            → Find similar topics by embedding similarity
📌 Sentiment Analysis         → Compare emotional tone across categories
📌 Summarization Tasks        → Extract/abstractive summaries
📌 Knowledge Graphs           → Build relationship maps between concepts
```

---

## ⚙️ Installation & Setup

### 1. Create Virtual Environment (Recommended)

```bash
# Windows
python -m venv venv
.\venv\Scripts\Activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

### 2. Install Requirements

```bash
pip install -r requirements.txt
```

Or manually install:

```bash
pip install wikipedia-api csv matplotlib numpy scikit-learn textblob textstat
```

### Requirements Summary

| Package | Purpose |
|---|---|
| `wikipedia-api` | Scrape Wikipedia articles |
| `matplotlib` | Create visualizations |
| `scikit-learn` | TF-IDF vectorization & NLP |
| `textblob` | Sentiment analysis |
| `textstat` | Reading level (Flesch-Kincaid) |
| `numpy` | Numerical computations |
| `csv` | Handle CSV files *(built-in)* |

---

## 🎯 Running the Pipeline

### Step 1: Run the Scraper

```bash
python scraper.py
```

**This will:**
- ✅ Create folder structure (data/cognitive_biases, data/logical_fallacies, data/combined, output)
- ✅ Scrape all 50 Wikipedia articles
- ✅ Save individual .txt files (30 + 20 = 50 files)
- ✅ Create combined master file: `all_topics.txt`
- ✅ Compute TF-IDF keywords for all documents
- ✅ Extract text features (word count, sentiment, reading level)
- ✅ Export enriched CSV: `cognitive_biases_fallacies_dataset.csv`

**Output:**
```
Scraping Cognitive Biases...
  SAVED — confirmation_bias.txt
  SAVED — dunning_kruger_effect.txt
  ... (28 more)

Scraping Logical Fallacies...
  SAVED — ad_hominem.txt
  SAVED — straw_man.txt
  ... (18 more)

Creating combined master file...
  SAVED — all_topics.txt

Building CSV dataset...
  Processed: Confirmation Bias
  Processed: Dunning–Kruger Effect
  ... (48 more)
  
  SAVED — cognitive_biases_fallacies_dataset.csv
  Rows written: 50
  Columns: 12
```

### Step 2: Run the Visualizer

```bash
python visualize.py
```

**This will:**
- ✅ Load the CSV dataset
- ✅ Compute data insights (word count, sentiment, reading level)
- ✅ Generate 3 publication-ready charts
- ✅ Print analysis summary to console

**Output:**
```
Loading dataset...
  Loaded 50 entries

INSIGHT 1 — Article Length
  Avg words per Cognitive Bias article   : 2945
  Avg words per Logical Fallacy article  : 2380
  → Cognitive Biases are 565 words longer on average

INSIGHT 2 — Sentiment Score
  Avg sentiment — Cognitive Biases  : 0.0247
  Avg sentiment — Logical Fallacies : 0.0156
  → Both categories have slightly positive Wikipedia tone

INSIGHT 3 — Reading Level (Flesch-Kincaid)
  Avg reading level — Cognitive Biases  : 62.45
  Avg reading level — Logical Fallacies : 64.21

INSIGHT 4 — Longest & Shortest Articles
  Top 5 longest:
    Confirmation bias                    8586 words
    ... (4 more)
  
  Top 5 shortest:
    Clustering Illusion                  290 words
    ... (4 more)

INSIGHT 5 — Most Positive & Negative Articles
  Most positive tone:
    Planning Fallacy                     0.1234
    ... (2 more)
  
  Most negative tone:
    Straw Man                           -0.0987
    ... (2 more)

Generating charts...
  SAVED — chart1_word_count.png
  SAVED — chart2_sentiment.png
  SAVED — chart3_reading_level.png

✅ All charts saved to output/ folder
✅ Copy the INSIGHTS above into your README!
```

---

## 📖 Usage Examples

### Example 1: Load and Explore the Dataset

```python
import pandas as pd

# Load the dataset
df = pd.read_csv('output/cognitive_biases_fallacies_dataset.csv')

# Display basic info
print(f"Shape: {df.shape}")  # (50, 12)
print(df.head())

# Filter by category
biases = df[df['category'] == 'Cognitive Bias']
fallacies = df[df['category'] == 'Logical Fallacy']

# Sort by word count
longest = df.nlargest(5, 'word_count')[['name', 'word_count']]
print(longest)
```

### Example 2: Sentiment Analysis

```python
import pandas as pd

df = pd.read_csv('output/cognitive_biases_fallacies_dataset.csv')

# Get most positive articles
positive = df.nlargest(5, 'sentiment_score')[['name', 'sentiment_score']]
print("Most Positive:", positive)

# Get most negative articles
negative = df.nsmallest(5, 'sentiment_score')[['name', 'sentiment_score']]
print("Most Negative:", negative)
```

### Example 3: Reading Level Analysis

```python
import pandas as pd

df = pd.read_csv('output/cognitive_biases_fallacies_dataset.csv')

# Group by category
grouped = df.groupby('category')[['reading_level']].mean()
print("Average Reading Level by Category:")
print(grouped)

# Find easiest/hardest to read
easiest = df.nlargest(3, 'reading_level')[['name', 'reading_level']]
hardest = df.nsmallest(3, 'reading_level')[['name', 'reading_level']]
```

### Example 4: Extract Keywords

```python
import pandas as pd

df = pd.read_csv('output/cognitive_biases_fallacies_dataset.csv')

# View top keywords for each topic
for idx, row in df.head(10).iterrows():
    print(f"{row['name']}: {row['top_keywords']}")
```

---

## 📁 File Descriptions

### scraper.py
**Purpose:** Wikipedia data acquisition + enrichment pipeline

**Key Functions:**
- `scrape_and_save()` — Downloads Wikipedia article and saves as .txt
- TF-IDF computation — Extracts top 5 keywords per document
- CSV builder — Compiles 12-column enriched dataset

**Outputs:**
- 50 individual .txt files (data/cognitive_biases + data/logical_fallacies)
- Combined master file (data/combined/all_topics.txt)
- Enriched CSV dataset (output/cognitive_biases_fallacies_dataset.csv)

### visualize.py
**Purpose:** Data analysis + publication-ready visualization

**Key Functions:**
- Load and parse CSV dataset
- Compute 5 major insights (length, sentiment, reading level, extremes)
- Generate 3 publication-ready charts with matplotlib

**Outputs:**
- Console: Data insights and statistics
- Files: chart1_word_count.png, chart2_sentiment.png, chart3_reading_level.png

---

## 📊 Statistics Summary

| Metric | Value |
|---|---|
| Total Topics | 50 |
| Cognitive Biases | 30 |
| Logical Fallacies | 20 |
| Total CSV Rows | 50 |
| CSV Columns | 12 |
| Avg Article Length | ~2,670 words |
| Total Characters | ~1.2M+ |
| Total Sentences | ~6,500+ |
| Avg Sentiment | +0.0201 (slightly positive) |
| Avg Reading Ease | 63.33 (medium difficulty) |

---

## 💡 Pro Tips

1. **For Text Classification:** Use `sentiment_score` + `reading_level` as feature columns alongside the text
2. **For Topic Modeling:** Combine `full_text` with `top_keywords` for better LDA/NMF convergence
3. **For Transfer Learning:** Use `summary` for shorter inputs, `full_text` for comprehensive analysis
4. **For Semantic Search:** Compute embeddings (Word2Vec, GloVe, BERT) on either `full_text` or `top_keywords`
5. **For Fact Extraction:** Individual .txt files in `data/` are pre-formatted with TOPIC, URL, SUMMARY, and FULL TEXT sections

---

## 🔄 Updating the Dataset

To add new topics or re-scrape:

1. Edit the `COGNITIVE_BIASES` or `LOGICAL_FALLACIES` lists in `scraper.py`
2. Run `python scraper.py` again
3. The script will automatically append/replace entries in the CSV

---

## 📜 License & Attribution

**Data Source:** Wikipedia (CC BY-SA 4.0)
- All scraped content is licensed under Creative Commons Attribution-ShareAlike 4.0
- When using this dataset, please attribute Wikipedia and follow CC BY-SA 4.0 terms

**Project License:** MIT (for the scraper and visualization scripts)

**Citation:**
```
@dataset{cognitive_biases_logical_fallacies_2026,
  title={Cognitive Biases & Logical Fallacies — Wikipedia NLP Dataset},
  author={Your Name},
  year={2026},
  publisher={Personal Project},
  source={Wikipedia API},
  license={CC BY-SA 4.0 (data), MIT (code)}
}
```

---

## 🤝 Contributing & Improvements

Potential enhancements:

- [ ] Add entity recognition (named entities in articles)
- [ ] Extract relationships between biases/fallacies
- [ ] Build knowledge graph
- [ ] Add semantic similarity scoring
- [ ] Create PyPI package for easy installation
- [ ] Add more languages (French, Spanish, German, etc.)
- [ ] Implement streaming scraper for large-scale datasets
- [ ] Add citation count + academic references extraction

---

## ❓ FAQ

**Q: Why Wikipedia as the data source?**
A: Wikipedia offers high-quality, neutral, peer-reviewed content with consistent formatting and rich article structure.

**Q: Can I use this commercially?**
A: Yes, under CC BY-SA 4.0 license. You must attribute Wikipedia and share derivative works under the same license.

**Q: How often is this dataset updated?**
A: Run `scraper.py` anytime to get the latest Wikipedia versions of all 50 articles.

**Q: What if a Wikipedia page no longer exists?**
A: The scraper logs "SKIPPED — Page not found" and continues. That entry won't appear in the CSV.

**Q: Can I add custom topics?**
A: Yes! Edit the `COGNITIVE_BIASES` or `LOGICAL_FALLACIES` lists in `scraper.py` and re-run.

**Q: What's the best preprocessing for this data?**
A: Start with: lowercase → remove URLs → remove extra whitespace → tokenize → remove stopwords → lemmatize/stem

---

## 🎓 Educational Resources

If you're new to NLP, these resources help you get the most from this dataset:

- **Text Feature Extraction:** scikit-learn TfidfVectorizer documentation
- **Sentiment Analysis:** TextBlob polarity scores explained
- **Reading Level:** Flesch-Kincaid formula reference
- **NLP Best Practices:** Fast.ai NLP course, Hugging Face tutorials

---

## 📞 Support & Contact

For questions, issues, or suggestions:
- Check the FAQ section above
- Review the code comments in `scraper.py` and `visualize.py`
- Test on a sample of 1-2 topics first before running full pipeline

---

**Last Updated:** April 2026
**Version:** 1.0
**Status:** Complete & Production-Ready ✅

---

## 🔍 Sample Data

```
category        | Cognitive Bias
name            | Dunning–Kruger effect
word_count      | 3149
char_count      | 17568
sentence_count  | 161
avg_word_length | 5.56
summary         | The Dunning–Kruger effect is a cognitive bias that describes
                  the systematic tendency of people with low ability in a
                  specific area to give overly positive assessments of this
                  ability...
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| `Python 3.8+` | Core language |
| `wikipedia-api` | Wikipedia scraping |
| `os` | Folder and file management |
| `csv` | CSV export |
| `re` | Text cleaning and sentence splitting |

---

## 📜 License & Attribution

All text content is sourced from **Wikipedia** and is licensed under the
**Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** license.

- Wikipedia: [https://www.wikipedia.org](https://www.wikipedia.org)
- License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

The scraping code (`scraper.py`) is original work and is free to use, modify, and share.

---

## 🙋 About This Project

This dataset was created as part of an **introductory NLP course project** with the goal of building something genuinely useful — not just a homework submission.

The motivation was simple: cognitive biases and logical fallacies are at the heart of misinformation, poor decision-making, and flawed arguments. Having a clean, structured NLP dataset on this topic opens the door to building real tools that help people think more clearly.

**If you use this dataset, please upvote it on Kaggle** — it helps others find it and encourages more open NLP research. 🙏

---

<div align="center">

*Built with 🧠 curiosity and 🐍 Python*

**Star ⭐ this repo if you found it useful!**

</div>
