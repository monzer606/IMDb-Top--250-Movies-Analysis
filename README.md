\# 🎬 IMDb Top 250 Movies — Power BI Dashboard

<img width="596" height="338" alt="1" src="https://github.com/user-attachments/assets/ee1b4a44-f7eb-4043-a52d-967a6d4bf248" />


!\[Company Logo](https://github.com/monzer606/IMDb-Top--250-Movies-Analysis/blob/main/1.png)



An interactive Power BI data visualization project exploring the \*\*IMDb Top 250 Movies\*\* dataset. Built with a dark-mode cinema aesthetic, this report uncovers trends across release decades, genres, directors, runtimes, and audience ratings.



\---



\## 📸 Dashboard Preview



!\[Dashboard Preview](./assets/dashboard-preview.png)

> \\\*Tip: Export a screenshot of your report pages from Power BI Desktop (`File > Export > PDF` or take a screenshot) and save it in an `assets/` folder in your repository.\\\*



\---



\## 📊 Report Structure \& Visuals



Based on the report layout (`Movies\\\_cx2LWd.pbix`), this dashboard is organized into \*\*2 report pages\*\* featuring \*\*8 interactive visuals\*\*:



\### Page 1: Executive Overview (`\\\[Insert Page 1 Name, e.g., Overview]`)

\* \*\*KPI Cards:\*\* Highlights core summary metrics (e.g., Total Movies, Average IMDb Rating, Total Audience Votes, Average Runtime).

\* \*\*Rating \& Release Trends:\*\* Tracks how movie ratings and Top 250 entries are distributed across decades and release years.

\* \*\*Genre \& Certificate Breakdown:\*\* Compares top-performing genres and MPAA/content ratings.

\* \*\*Top Movies \& Directors Leaderboard:\*\* Ranks highest-rated titles and directors with the most appearances on the list.

\* \*\*Interactive Slicers:\*\* Filter dynamically by `\\\[Decade / Genre / Certificate / Director]`.



\### Page 2: Deep Dive / Details (`\\\[Insert Page 2 Name, e.g., Movie Explorer]`)

\* \*\*Detailed Drill-Down View:\*\* A focused breakdown allowing users to inspect individual movie attributes, runtime vs. rating correlations, or full sortable title tables.



\---



\## 🛠️ Tech Stack \& Design



\* \*\*BI Tool:\*\* Microsoft Power BI Desktop (`.pbix`)

\* \*\*Theme \& Styling:\*\* Custom dark-mode theme (`Frontier` / `Fluent2` base theme) with a registered cinema background image (`images8229357126575169.jpg`) and IMDb-inspired gold (`#F5C518`) accents.

\* \*\*Data Preparation:\*\* Power Query (M) for data cleaning, type formatting, and splitting multi-value fields (such as genres/directors).

\* \*\*Calculations:\*\* DAX measures for dynamic KPIs, rankings, and conditional formatting.



\---



\## 🚀 How to Use This File



1\. \*\*Prerequisites:\*\* Install \[Microsoft Power BI Desktop](https://microsoft.com) (free on Windows).

2\. \*\*Download:\*\* Clone this repository or download `Movies\\\_cx2LWd.pbix` directly.

&#x20;  ```bash

&#x20;  git clone https://github.com<your-username>/<your-repo-name>.git

&#x20;  ```

3\. \*\*Open:\*\* Double-click `Movies\\\_cx2LWd.pbix` to launch the report in Power BI Desktop.

4\. \*\*Interact:\*\* Click any bar, slice, or slicer card to cross-filter visuals across the canvas. Hold `Ctrl` to select multiple filters at once.



\---



\## 📂 Repository Structure



```text

├── Movies\\\_cx2LWd.pbix          # Main Power BI report \\\& data model

├── assets/

│   └── dashboard-preview.png   # Screenshot(s) of the report pages

└── README.md                   # Project documentation

```



\---



\## 📌 Key Insights (Customize With Your Findings)



\* \*\*Golden Era of Cinema:\*\* `\\\[e.g., The 1990s and 2000s account for the largest share of Top 250 entries.]`

\* \*\*Dominant Genres:\*\* `\\\[e.g., Drama appears in over 70% of Top 250 titles, often paired with Crime or Biography.]`

\* \*\*Top Directors:\*\* `\\\[e.g., Christopher Nolan, Martin Scorsese, and Stanley Kubrick lead in total film appearances.]`



\---



\## 📄 Data Source \& License



\* \*\*Dataset:\*\* IMDb Top 250 Movies (`\\\[Add link to Kaggle dataset or IMDb source if applicable]`).

\* \*\*License:\*\* This project is open-source and available under the \[MIT License](LICENSE).

