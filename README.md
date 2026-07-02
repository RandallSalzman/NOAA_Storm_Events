# NOAA_Storm_Events
 
Exploratory analysis of NOAA’s Storm Events Database, examining severe weather patterns and impacts across the contiguous United States using Python and pandas/geopandas, NumPy, matplotlib, etc.

Overview: 
This project analyzes historical storm event data to identify trends in frequency, severity, and geographic distribution of severe weather. It combines atmospheric science domain knowledge with data analysis techniques to surface patterns relevant to climate risk assessment and emergency planning.

Motivation:
As someone with a background in atmospheric science, I am building this project to apply data analysis skills to a domain I understand — severe weather and its impacts. The goal was to demonstrate the ability to work with real-world, messy government datasets and extract meaningful insights as well as use real world applicable projects in an effort to increase my knowledge, proficiency and understanding of python and it's libraries/packages. 

Data Source:
	•	Dataset: NOAA Storm Events Database
	•	Coverage: 2015 - 2024
	•	Format: CSV files downloaded directly from NOAA’s National Centers for Environmental Information (NCEI)

Tools & Technologies:
	•	Python
	•	geopandas, pandas
	•	Jupyter Notebook
	•	Matplotlib
	•	NumPy
  
Key Steps:
	1.	Data ingestion — loaded raw NOAA CSV exports
	2.	Cleaning — standardized column names and state values (handling inconsistent casing), removed   
	    duplicates, handled missing values, assigned projections to geographic data (lat/lon)
	3.	Analysis —  filtered by event type, aggregated by state/year
	4.	Visualization —  charted event counts over time, mapped geographic distribution
Findings:
This project is the first of several personal projects and a work in progress. It is a bit too early to report on findings/conclusions. Future goals of the project are to allow user to turn on and off the different event types on the map, see total fatalities per state per event type, mouse over event track to display event data, etc. 

About Me:
I’m transitioning from a data control role into climate data science / GIS analysis, drawing on a B.S. in Atmospheric Science and hands-on experience with meteorological forecasting. This project is part of a broader portfolio focused on climate and catastrophe risk analysis. Stay Tuned to check out my future projects on GitHub.
  
*README written in colaboration with Claude AI.
