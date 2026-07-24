Here is a more detailed and precise data engineering plan based on your new layer definitions and the provided research report.

This "Mosaic Strategy" is designed to build a multi-layered dataset from free, publicly-available, and structured files, adhering to the "no manual transcription" constraint.

---

### Layer 1: Global Mental Health Foundation (1990-2021)

**Objective:** To acquire the core longitudinal mental health data that will serve as the primary dependent variable ("Y-axis") for our story, covering our key regions.

**Final Output:** `Layer1_IHME_MH.csv`

**Implementation Plan:**
1.  **Access:** Navigate to the IHME GBD 2021 Results Tool and register for a free account.
2.  **Build Query:** Use the query-building tool to filter the GBD 2021 dataset.
    * **Measure:** `Prevalence` and `DALYs (Disability-Adjusted Life Years)`.
    * **Cause:** `Depressive disorders` and `Anxiety disorders`.
    * **Age:** `15-24` (for the primary youth focus) and `All Ages` (for a baseline comparison).
    * **Location:** `Global`, `United Kingdom`, `Italy`, `United States`.
    * **Year:** `1990` to `2021` (or latest available).
3.  **Download:** Download the resulting query output as a single, comprehensive CSV file.
4.  **Process:** Load the CSV into Python (`pandas`). Clean and pivot the data as needed to create a tidy dataframe with columns: `Country`, `Year`, `Age_Group`, `Measure`, `Disorder`, `Value`.
5.  **Save:** Save the cleaned dataframe as `Layer1_IHME_MH.csv`.

---

### Layer 2: Social Media Penetration (1990-2023)

**Objective:** To build the macro "X-axis" of technology adoption. This will be a composite dataset splicing foundational internet penetration (as a market-ceiling proxy) with more recent, direct data.

**Final Output:** `Layer2_Tech_Penetration_Composite.csv`

**Implementation Plan:**
This layer will be assembled from three distinct, high-quality sources identified in the research report.

1.  **Acquire Global/US Data (2000-2023):**
    * [cite_start]**Source:** Kaggle: "Global Internet Usage by Country 2000-2023"[cite: 4].
    * [cite_start]**Action:** Download the pre-cleaned CSV from the Kaggle link[cite: 4].
    * **Process:** Load into `pandas` and filter for `Country` == "United States" and "World" (as 'Global').

2.  **Acquire UK Data (2000-2020):**
    * [cite_start]**Source:** UK Office for National Statistics (ONS) "Internet users" survey[cite: 14].
    * [cite_start]**Action:** Download the primary XLSX file ("internetusers2020.xlsx")[cite: 15]. [cite_start]Visit the "previous releases" page to find and download any older data files to extend the time-series[cite: 18].
    * **Process:** Write a `pandas` script to load the relevant tabs from the XLSX files, filter for the "all adults" percentage, and standardize it into a dataframe with `Country` (set to "United Kingdom"), `Year`, and `Internet_Penetration_pct`.

3.  **Acquire Italy Data (2000-2023):**
    * [cite_start]**Source:** Istat's I.Stat corporate data warehouse[cite: 19, 22].
    * [cite_start]**Action:** Navigate to the I.Stat portal[cite: 22]. [cite_start]Search for the "Cittadini e ICT" (Citizens and ICT) theme[cite: 19].
    * **Process:** Use the portal's tools to build a query for internet use by individuals over time. Download the resulting CSV. Load this into `pandas` and standardize it to match the other dataframes.

4.  **Synthesize Layer 2:**
    * **Action:** In `pandas`, concatenate the processed dataframes from the US/Global (Kaggle), UK (ONS), and IT (Istat) sources.
    * **Save:** Save the final composite dataset as `Layer2_Tech_Penetration_Composite.csv`.

---

### Layer 3: Platform-Specific Granular Data

**Objective:** To gather granular, platform-level user data for our key regions. This layer relies on "Tier 2" (Regulatory) and "Tier 3/4" (Proxy/Snapshot) data from the research report.

**Final Outputs:** A folder of datasets, e.g., `L3_AGCOM_IT.csv`, `L3_Pew_US.csv`, `L3_Global_Snapshots.csv`, `L3_Twitch_2017.csv`, `L3_OnlyFans_Growth.csv`.

**Implementation Plan:**

1.  **Acquire Italy "Ground Truth" (Highest Priority):**
    * [cite_start]**Source:** AGCOM "Osservatorio sulle comunicazioni"[cite: 28].
    * [cite_start]**Action:** Download the "Open data" XLSX file for the most recent quarter[cite: 31]. [cite_start]Then, navigate the AGCOM publications page to "hunt" for and download the XLSX files from the last 8-12 quarters[cite: 32, 33].
    * [cite_start]**Process:** Write a `pandas` script to iterate through each downloaded XLSX file, extract the relevant tables (e.g., unique users for Facebook, Instagram, TikTok [cite: 30]), and concatenate them into a single time-series.
    * **Save:** `L3_AGCOM_IT.csv`.

2.  **Acquire US "Ground Truth":**
    * [cite_start]**Source:** Pew Research Center "Internet & Technology" survey microdata[cite: 34, 36].
    * [cite_start]**Action:** Register on the Pew Research Datasets portal[cite: 36]. [cite_start]Download the `.sav` (SPSS) files for the "Americans’ Social Media Use" [cite: 34] [cite_start]and "Teens, Social Media and Technology" [cite: 39] surveys for all available years.
    * **Process:** Use the `pyreadstat` library in Python to load the `.sav` files. Write a script to filter for the platform usage variables (e.g., `instag`, `toktok`, `usefb`) and demographic variables (`age`, `gender`). Aggregate this data by age group and year to create a consistent time-series.
    * **Save:** `L3_Pew_US.csv`.

3.  **Acquire UK "Ground Truth":**
    * [cite_start]**Source:** Ofcom "Online Nation" [cite: 26] [cite_start]and "Communications Market Report" [cite: 24] series.
    * **Action:** As with AGCOM, this requires "hunting". Navigate to the Ofcom publications page for each report (e.g., "Online Nation 2024," "Online Nation 2023"). [cite_start]Find and download the associated CSV or XLSX data files for each year[cite: 25].
    * **Process:** Write a `pandas` script to load and harmonize these various files, extracting key metrics like platform reach and time spent, segmented by age.
    * **Save:** `L3_Ofcom_UK.csv`.

4.  **Acquire Global Platform "Snapshots":**
    * **Source:** Curated Kaggle Datasets (Tier 4).
    * **Action:** Download the pre-cleaned CSVs identified in the report:
        * [cite_start]Facebook Users by Country (c. 2021) [cite: 42]
        * [cite_start]YouTube User by Country (c. 2024) [cite: 49]
        * [cite_start]Instagram User Growth (c. 2024) [cite: 43]
    * **Process:** Load these into a single `pandas` dataframe, adding a `Platform` column. Filter for `Country` == "Global", "United States", "United Kingdom", "Italy".
    * **Save:** `L3_Global_Snapshots.csv`.

5.  **Acquire Twitch Data:**
    * [cite_start]**Source:** GitHub "Twitch-Dataset"[cite: 58].
    * [cite_start]**Action:** Download the dataset from the provided Google Drive link[cite: 58].
    * **Process:** Load the relevant CSV. [cite_start]Note this is a static snapshot from **October 2017**[cite: 58]. This will be reported as a key data limitation.
    * **Save:** `L3_Twitch_2017.csv`.

6.  **Acquire OnlyFans "Black Box" Data:**
    * [cite_start]**Source:** Fenix International Ltd. 2024 financial filing[cite: 13].
    * [cite_start]**Action:** Download the PDF from the provided link[cite: 13].
    * **Process:** Use a Python library (like `pdfplumber`) to open the PDF and programmatically extract the text. [cite_start]Use a regular expression to find and parse the Year-over-Year (YoY) growth rates for creators and fans (e.g., "29.42%" and "27.73%" [cite: 13]).
    * **Save:** `L3_OnlyFans_Growth.csv`.

---

### Layer 4: Mental Illness Risk Indicators (US & UK)

**Objective:** To acquire the cohort-specific "smoking gun" data that directly links social media use to mental health outcomes, as previously planned.

**Final Outputs:** `Layer4_YRBS_Trend.csv`, `Layer4_YRBS_Crosstab.csv`, and a folder `Layer4_NHS_Reports/`.

**Implementation Plan:**

1.  **Acquire US Data (YRBS):**
    * **Source:** CDC Youth Risk Behavior Surveillance System (YRBS) Data Explorer.
    * **Action (Trend):** Go to the YRBS Explorer.
        * **Query:** Select `Measure="Persistent feelings of sadness or hopelessness"`. Select `Years="2013-2023"`.
        * **Download:** Click the **"Data" tab** at the top of the chart and then click **"Download (CSV)"**. This action fully respects the "no transcription" rule.
    * **Save:** `Layer4_YRBS_Trend.csv`.
    * **Action (Crosstab):**
        * **Query:** Select `Year="2023"`. Select `Measure="Persistent feelings of sadness or hopelessness"`. Select `Group="Used social media at least several times a day"`.
        * **Download:** Click the **"Data" tab** and **"Download (CSV)"**.
    * **Save:** `Layer4_YRBS_Crosstab.csv`.

2.  **Acquire UK Data (NHS MHCYP):**
    * **Source:** NHS Digital: MHCYP Survey Series Homepage.
    * **Action:** Navigate to the survey homepage. Download the public-facing **PDF reports** and any accompanying **XLSX summary tables** for 2022 and 2023.
    * **Process:** This step is about acquisition, not microdata processing (which is restricted). We will load the XLSX summary tables into `pandas` to extract any high-level data. The PDF findings (e.g., the Cambridge study citation) will be used directly in our report's text.
    * **Save:** Store all downloaded files in a folder named `Layer4_NHS_Reports/`.