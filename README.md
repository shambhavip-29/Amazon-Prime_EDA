# 🎬 Amazon Prime Movies & TV Shows — Exploratory Data Analysis (EDA)

An exploratory data analysis of the **Amazon Prime Video** catalog using Python. This project uncovers trends in content distribution, release patterns, regional availability, genre popularity, and rating breakdowns across movies and TV shows.

---

## 📌 Project Overview
Streaming platforms continuously expand their libraries to cater to diverse global audiences. The goal of this analysis is to explore the Amazon Prime Video dataset and answer key business and content questions, such as:
* What is the ratio of **Movies vs. TV Shows** on the platform?
* How has content addition evolved over the years?
* Which countries produce the most content available on Amazon Prime?
* What are the most common genres, maturity ratings, and content durations?

---

## 📂 Dataset
* **Source:** Amazon Prime Movies and TV Shows Dataset *(e.g., Kaggle)*
* **Key Features:**
  * `show_id` — Unique identifier for each title
  * `type` — Category (`Movie` or `TV Show`)
  * `title` — Name of the movie or show
  * `director` & `cast` — Key people involved
  * `country` — Country of production
  * `date_added` — Date the title was added to Amazon Prime
  * `release_year` — Original release year
  * `rating` — Maturity rating (e.g., `13+`, `16+`, `18+`, `PG-13`, `R`)
  * `duration` — Runtime in minutes (Movies) or number of seasons (TV Shows)
  * `listed_in` — Genres/categories

---

## 🛠️ Tech Stack & Libraries
* **Language:** Python 3
* **Environment:** Jupyter Notebook
* **Libraries:**
  * `Pandas` & `NumPy` — Data cleaning, manipulation, and aggregation
  * `Matplotlib` & `Seaborn` — Data visualization and statistical plotting

---

## 🔍 Key Analysis & Workflow
1. **Data Cleaning & Preprocessing:**
   * Handled missing values in columns like `director`, `cast`, `country`, and `date_added`.
   * Converted `date_added` to datetime format and extracted year/month features.
   * Split multi-value fields (`listed_in`, `country`) for accurate frequency counts.
2. **Univariate & Bivariate Analysis:**
   * Distribution of Movies vs. TV Shows.
   * Year-over-year release trends and platform growth.
   * Top content-producing countries and popular directors/actors.
   * Genre distribution and audience maturity rating breakdown.
   * Movie runtime distribution vs. TV show season counts.

---

## 📊 Key Insights
*(Update these points with your exact findings from the notebook)*
* **Content Mix:** Movies make up the majority of the Amazon Prime catalog compared to TV Shows.
* **Growth Trend:** Content releases saw a sharp upward surge in the late 2010s and early 2020s.
* **Top Markets:** The United States and India lead in total content volume on the platform.
* **Popular Genres:** Drama, Comedy, and Action/Adventure dominate the library.
* **Target Audience:** A large portion of titles fall under `13+`, `16+`, and `18+` ratings, indicating a strong focus on teen and adult audiences.

---

## 🚀 How to Run Locally
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/shambhavip-29/Amazon-Prime_EDA.git](https://github.com/shambhavip-29/Amazon-Prime_EDA.git)
   cd Amazon-Prime_EDA

2. **Install required dependencies:**

   pip install pandas numpy matplotlib seaborn jupyter

3. **Launch Jupyter Notebook:**

   jupyter notebook

   <ElicitationsGroup message="Want to customize this README further?">
  <Elicitation label="Tailor this README to my exact notebook findings" query="I will paste my Jupyter Notebook summary or key code outputs—can you update the README with my exact numbers, chart names, and findings?"/>
  <Elicitation label="Add badges and a visual structure to the README" query="Add shields.io badges for Python, Pandas, Matplotlib, and Seaborn to the top of this README and improve its visual formatting."/>
</ElicitationsGroup>
   
