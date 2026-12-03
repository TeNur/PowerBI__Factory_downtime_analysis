# PowerBI__Factory_downtime_analysis
Analysis of an operational data of a fictional drink's manufacturer using PowerBI

# Business case:

Analysis of operational data with these key questions in mind: 

  Efficiency: how efficiently does the factory operate?
 
  Products: what actually is being produced? How much production capacity do drinks take?
 
  Downtime: what causes downtime and how much downtime there is? What could be done to reduce downtime?

# Findings:

Number of batches produced fluctuates per day. As the dataset covers only 5 days, it is difficult to say if this is normal performance or not. Mac produced fewer batches on lower-volume days, suggesting an opportunity to investigate whether operator performance, product mix or scheduling is contributing to lower throughput.

Cola (in 600ml and 2L capacities) is the most produced beverage. Line downtime events seem to happen in correlation with amount of batches brewed, as such indicating that there is no one single beverage that would have downtime events more than others.

Machine Failure and Inventory Shortage are not subject to staff errors. As suggested in the sheet, it is recommended to review machine logs and inventory data to understand why downtime has happened. With regards to staff errors, it is recommended to review processes to reduce staff errors.

# Technical implementation:

The data that I worked with 4 datasets: fact tables Downtime Factors and Products, and dimension tables Line downtime and Line productivity. Prior to analysis, I extracted the data and in Power Query transformed it, checking that values and their value types are correct, added more columns to improve analysis and finally loaded the data. I then created table relationships between the tables available. I also hid the secondary key fields in each table, as such ensuring that when I filter the data, I do filtering from the fact table.

# DAX measures:

I started my analysis by creating a separate Measures table for measures calculated using DAX. I find this is an easier method to keep track of measures and to use them efficiently. Measures included can be seen in a photo uploaded to this project and include calculations for line performance, downtime calculations as well as product calculations.

# Visualisation:

KPI cards on top of the page give a quick glance of performance. Callout values have been coded so that their colour changes depending on their value - limiting colour palette to black and red helps to reader to concentrate on the most important information. In dashboard design, I wanted to concentrate on three things: efficiency, what has been produced and downtime. In downtime visualisation, I have coloured with lighter red those downtime factors that do not depend on staff behavior as this helps to differentiate which downtime factors are subject to staff errors.
