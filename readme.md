# ✈️ Global Aviation Safety Analysis (1908–2024)

## 📋 Project Overview
This project involves a comprehensive analysis of global air crash incidents spanning over a century (from 1908 to 2024). Developed as a capstone requirement for certification at HIIT, the primary objective is to transform a large-scale historical dataset into actionable safety insights using Excel and data analysis techniques.

## 🗂️ Data Sourcing & Transformation
**Dataset Source:** Air Crashes Full Dataset from Kaggle by Jonathan Ogwumike[cite: 4].

To ensure accurate geographical and temporal analysis, the raw data underwent rigorous cleaning and transformation:
* **Geocoding Standardization:** Standardized country names and replaced ambiguous/unknown values in the `Country` column using relative data from the `Crash Location` column.
* **String Manipulation:** Standardized the `Aircraft Manufacturer` column by extracting the first words from the `Aircraft` column, trimmed unwanted artifacts from the `Aircraft Model` column, and reversed words in the `Operator` column to properly represent operator names.
* **Data Type Conversion & Unification:** Unified fragmented Year, Quarter, and Month columns into a single functional `Date` column.
* **Calculated Columns:** * `Continent`: Classified based on values in the Country column.
  * `Domain`: Classified flights into Civilian or Military.
  * `Total Fatalities`: Calculated by summing Air Fatalities and Ground Casualties.
  * `Survival Rate`: Calculated via the ratio of Souls Aboard to Air Fatalities, represented as a percentage.

## 📊 The Dashboard
The project culminates in a fully interactive, dark-theme Excel dashboard designed with high-contrast red accents for optimal readability and modern UI/UX principles.

![Overview Dashboard](Images/Overview%20Dashboard.PNG)
*The Overview Dashboard featuring dynamic Year-over-Year (YoY) KPIs, monthly/quarterly crash trends, and flight domain breakdowns.*

![Location Dashboard](Images/Location%20Dashboard.PNG)
*The Location Dashboard featuring an interactive Filled Map and custom scrollable bar charts to cleanly display high-volume geographic data.*

**Key Technical Features Built in Excel:**
* **Dynamic YoY KPIs:** Custom DAX measures and linked pictures were used to create dynamic KPI cards showing Year-over-Year percentage changes with conditional trend arrows (▲/▼) for Crash Rates, Total Fatalities, and Average Survival Rates.
* **Interactive Filled Map:** A shadow-table-driven geographic map that updates dynamically based on timeline slicers to show crash density by region.
* **Moving-Window Bar Charts:** Custom-engineered scrollable bar charts built to cleanly display dozens of countries and operators without overcrowding the visual space.
* **Custom Timeline Slicers:** Styled timeline and category slicers enabling users to seamlessly filter the entire report by specific eras, regions, or countries.  

## 💡 Key Insights & Findings

### Temporal Trends
* **The Rise and Fall:** Air crashes saw steady growth from zero to nearly 90 per year in the 1940s (during the height of WWII). Crashes have been on a steady decline ever since, dropping to under 50 per year since the 2010s. 
* **Fatality Spikes:** Total fatalities follow a similar curve, dropping below the thousands in 2015. A major exception is the massive spike in 2001, representing the highest fatality event in aviation history with almost 4,000 recorded fatalities due to the September 11 attacks.
* **Seasonality:** Historically, Q4 records the highest number of crashes (1,363), closely followed by Q3 (1,327), suggesting most crashes happen during the second half of the year.

### Geographic & Operator Hotspots
* **Regional Risk:** North America, Europe, and Asia account for nearly 50% of all crashes, which aligns perfectly with the world percentage of air travel traffic in those regions. 
* **Top Nations:** The United States records the most crashes in aviation history (1,350 incidents, roughly 27% of all crashes), significantly more than Russia (288) or Brazil (164).
* **Operators & Manufacturers:** Aeroflot records the most crashes (188), while Boeing aircraft are associated with the highest number of total fatalities (over 24,000 souls). However, these operators and manufacturers are the earliest and biggest players in the industry; their crash records are only a tiny fraction of their millions of successful flight operations.

### The Survival Rate Nuance
* **Civilian vs. Military:** Military flights actually have a significantly higher survival rate (93%) compared to Civilian flights (79%). This is likely due to specialized safety features like ejection seats and a reduced number of souls aboard a typical military flight.
* **The Passenger Density Effect:** Overall survival rates have seen a shallow decline from over 80% to a little under 80%. While fewer crashes happen today, modern planes are much larger. Therefore, when a rare crash does happen, the higher passenger density slightly skews the overall survival percentage downward.

## 🚀 Future Recommendations
While air travel is historically incredibly safe, increased investment in emerging technologies is highly recommended to further improve survival rates during extreme circumstances:
1. **Fuselage Cocoon Airbags (Project REBIRTH):** AI-deployed external airbags designed to "cocoon" the fuselage and absorb massive impact energy.
2. **Morphing Wing Technology:** Wings that can seamlessly change their physical shape (camber and twist) in real-time for better aerodynamic recovery.
3. **Autonomous Emergency Landing Systems:** Systems that allow passengers or crew to activate an AI that communicates with ATC and lands the plane autonomously if pilots become incapacitated.
4. **EASA Part-AI Certification Standards:** Establishing global trustworthiness standards required to let AI take control during flight emergencies.
5. **Space Traffic Management (STM) Integration:** Integrating commercial space launches into standard Air Traffic Control to prevent high-altitude collisions with airliners.

## 👨‍💻 Author
**Moses Noah**
* Data Analyst & Computer Science Graduate
* [Portfolio Website](https://moses-noah.github.io/)
* [LinkedIn](https://www.linkedin.com/in/moses-noah)