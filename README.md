# CIS-2300-Group-Project
# Purpose
The purpose of this group project is to utilize various analytics libraries in Python to collect, clean, and examine open data sets. Specifically, Dog Licensing Data is being analyzed through 12 different sample questions which find the connections between dog breeds, zip codes, ages…  
## Repository Guide 

| File |  Description                |
| :--------  | :------------------------- |
| Notebooks/Cleaning_and_Processing.ipynb| Removing any duplicate rows and missing data, converting dates, and overall making the data easier to read and analyze.  | 
| Notebooks/EDA.ipynb |Analyzing the data and using 12 different sample questions to analyze the data set even deeper. This does include some further cleaning of the data.
|Summary of findings|An understanding of our findings and a reflection upon city policies and our own methods of retrieving and analyzing the dataset.|Presentation|


## The Dataset
NYC Dog Licensing, which was exported through **NYC Open Data**, contains the animal name, gender, birth year, breed name, zip code, license issue date, license expired date, and the extract year (when the data was extracted). 

There are 819,323 rows, with each row being a unique dog license that is active during the year. This data was exported through the CSV format.
## Project Structure  
In order to analyze a dataset, you’ll need a Python environment with pandas, NumPy,Jupyter Notebook, Seaborn, and Matplotlib. You can run the commands from the repositories’ main folder.
In order to have access to the dataset, you must have the following file:
``` text
cis-2300-project/
|—-data/
│   └── ../data/raw/NYC_Dog_Licensing_Dataset_20261204.csv
|—-notebooks/
│   └── Notebooks/EDA.ipynb
│   
|—-README.md
└──requirements.txt
```
## Installation 

## How to Run
## Key Findings  
- Dog Licensing peaks during the spring and summer months
- Most dogs are young when they’re licensed
- High Volume zip codes have more dogs but there’s no strong correlation with ages of the dogs (there’s a lack of connection between whether or not the dogs are younger or older based off of population density)
