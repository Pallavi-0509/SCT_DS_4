Description:  
This project analyzes the US Accidents dataset (2016–2023) to explore accident patterns based on location, time, weather, and severity.  
It uses Python libraries such as pandas, matplotlib, seaborn, and scikit-learn for data visualization and pattern detection.

Dataset:  
The dataset used in this project is not uploaded to this repository due to its large size.  
You can download it from Kaggle using the following link:  
https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents  
After downloading, place the CSV file in your working directory and update the file path in the notebook if needed.

Steps Included:  
1. Importing and exploring the dataset using pandas  
2. Sampling 10,000 accident records for visualization  
3. Converting Start_Time to datetime and extracting hour and weekday  
4. Plotting accident hotspots using scatter plots  
5. Applying K-Means clustering to identify accident-prone regions  
6. Visualizing clusters on a map  
7. Analyzing hourly and weekday trends in accidents  
8. Finding top 10 accident-prone cities  
9. Exploring accidents under different weather conditions  
10. Examining accident severity distribution  

Libraries Used:  
pandas  
numpy  
matplotlib  
seaborn  
scikit-learn  

How to Run:  
1. Install the required libraries using  
   pip install pandas numpy matplotlib seaborn scikit-learn  
2. Open the notebook (task 4.ipynb) in Jupyter Notebook or Google Colab  
3. Run all cells in order  

Output:  
The notebook generates several visualizations showing  
- Accident hotspots and severity  
- Clusters of accident locations  
- Hourly and weekday patterns  
- City-wise accident frequency  
- Weather and severity distributions  
