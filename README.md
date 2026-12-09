# Hollywood-Box-Office-EDA

A three-page Power BI dashboard analysing 1,000 movies (1939 to 2015) to understand what is associated with box office success: genre, release timing, budget, Rotten Tomatoes rating, studios and directors.

## Dashboard preview
**Page 1: Performance Overview**
![Performance Overview](page1_performance_overview.png)
 
**Page 2: Drivers of Success**
![Drivers of Success](page2_drivers_of_success.png)
 
**Page 3: Further Analysis**
![Further Analysis](page3_further_analysis.png)

## What's in this repo
- `Hollywood_Box_Office_Dashboard.pbix`: the Power BI dashboard
- `BEST_MOVIE.xlsx`: the dataset
- `Hollywood_Box_Office_Dashboard Report.pdf`: the full report with findings, insights and recommendations
- dashboard screenshots

## Key findings
- The 1,000 films earned $194.63bn at the box office from $58.37bn of budgets: a profit of $136.26bn, an ROI of 2.33x, and 77.4% of the films earned more than their budget.
- Adventure, Action, Comedy and Drama produce about 83% of the profit, but they also hold 82% of the budgets. Adventure stands out per film ($328M of profit per film, ROI 2.7x).
- Films released in May to July average $305M to $336M at the box office, against about $78M to $93M for August to October and January. Summer films also have much bigger budgets ($85M on average against $40M), and among films with similar budgets the summer advantage falls from about 2.9 times to between 1.4 and 2.0 times.
- Films with budgets over $100M earned more than their budget 90.3% of the time, against 62.0% for films under $10M. The 6.54x ROI of films under $10M is driven by a few exceptional hits: the typical film in that band returned 1.28x and 38% earned less than their budget.
- Films with a Rotten Tomatoes rating above 3.5 earned more than their budget 91.2% of the time (ROI 3.87x), against 67.6% (ROI 1.52x) for ratings of 2.5 or below.
  
## Tools used
Power BI (Power Query, DAX), Excel

## Notes
Currency is assumed to be US dollars. Box office is gross, and 2015 is a partial year (the data ends in August 2015).

Medium Article: [Read the full analysis here](https://medium.com/@udurumerighteous/what-drives-box-office-success-a-power-bi-analysis-of-1-000-movies-c33805398520)
