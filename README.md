# CIS-2300-Group-Project
# Purpose
The purpose of this group project is to utilize various analytics libraries in Python to collect, clean, and examine open data sets. Specifically, the NYC Dog Licensing Dataset will be analyze through 12 different sample question to find the correlation between different variables (zip codes, animal gender, breed, etc.)
## Repository Guide 

| File |  Description                |
| :--------  | :------------------------- |
| [‘Notebooks/Cleaning_and_Processing.ipynb‘](Notebooks/Cleaning_and_Processing.ipynb)| Removing any duplicate rows and missing data, converting dates, and overall making the data easier to read and analyze.  | 
| [‘Notebooks/EDA.ipynb’](Notebooks/EDA.ipynb) |Analyzing the data and using 12 different sample questions to analyze the data set even deeper. This does include some further cleaning of the data.
|[‘Summary of findings’](Notebooks/Eda.ipynb)|An understanding of our findings and a reflection upon city policies and our own methods of retrieving and analyzing the dataset.|data.
|[‘Presentation’](cuny907-mysharepoint.com)|Project Presentation|


## The Dataset
NYC Dog Licensing, which was exported through **NYC Open Data**, contains the animal name, gender, birth year, breed name, zip code, license issue date, license expired date, and the extract year (when the data was extracted). 

There are 819,323 rows, with each row being a unique dog license that is active during the year. This data was exported through the CSV format.
## Project Structure  
In order to analyze a dataset, you’ll need a Python environment with pandas, NumPy,Jupyter Notebook, Seaborn, and Matplotlib. You can run the commands from the repositories’ main folder.
In order to access the dataset, you must have the following file:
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

## How to Run
You must import the necessary libraries (Pandas,Numpy,Seaborn, and Matplotlib) in order to load the clean data and start your analysis.
```
import pandas as pd
import matplotpyplot as plt
import numpy as np
import seaborn as sns
sns.set_style(’whitegrid’)
plt.rcParams[’figure.figsize’]= (10,5)
df=pd.read_csv(‘ ../data/raw/NYC_Dog_Licensing_Dataset_20261204.csv’
```

## Key Findings  
- Dog Licensing peaks during the spring and summer months
- Most dogs are young when they’re licensed
- High Volume zip codes have more dogs but there’s no strong correlation with ages of the dogs (there’s a lack of connection between whether or not the dogs are younger or older based off of population density)
## Authors 
- Elliot B.
- Isabella A.
- Sean H.
- Noah K.
- Jazmin M.
