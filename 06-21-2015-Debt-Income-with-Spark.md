###Apache Spark 

This week we rewrote the Average Mortgage and Debt Income ratio scripts using Apache Spark on our local machine.  We took a subset of 100k observations as we were testing our script locally.  Apache Spark was only added to the CUSP Hadoop Cluster late last week.  These scripts will be re-run against the production dataset this week.  

Loading the data required creating our own method that reads each line in the CSV as its own individual csv file.  We used both the 'csv' and 'StringIO' packages to read avoid splitting attributes that contain commas.  

For the AverageMortgage.py script, one of the encountered challenges was dealing with non-ASCII characters.  Each time we ran our mapper through the data, it will break when it arrived to [ñ]. The n-tilda is common for counties in Puerto Rico, which is included in the mortgage dataset.  As a result, we had to preprocess the data and remove all non-ASCII characters before running it through our Spark mapper and reducer.  

The DebtIncome.py script had minimal issues.  The only tweak required was handling observations with 0 income.  We encountered errors when output the debt to income ratio. 

###Debt/Income Slopes

Our analysis of the debt-income ratios can be found [here](https://github.com/krl22785/HMDA-Analysis/blob/master/DebtIncome/debtincome.ipynb).  

The first step in our analysis was to find the slope of the debt-to-income ratio over the six year time period for each MSA.  After find the slope for all 400+ MSAs, we explored the relationship to Median Household Income: 

![Median Household Income](https://github.com/krl22785/HMDA-Analysis/blob/master/images/image1.png)

and Median Household Value.  

![image2](https://github.com/krl22785/HMDA-Analysis/blob/master/images/image2.png)

