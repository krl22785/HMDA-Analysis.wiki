For this first week, I wrote a map-reduce job using Hadoop Streaming to find the average mortgage size per year per census tract.  The data was filtered using the following parameters: 

* loan_purpose == 'Home purchase'
* action_taken == 'Loan originated'
* lien_status == 'Secured by a first lien'
* property_type == 'One-to-four family dwelling (other than manufactured housing)'

We wanted to look at data for mortgage applications for home purchases.  The other major loan purpose category is refinancing which will be explored at a later time.  We also wanted to look at mortgages that were originated; these are mortgages that were approved but no necessarily taken by the applicant.  

In our [mapper](https://github.com/krl22785/HMDA-Analysis/blob/master/AverageMortgage/map.py), we applied the listed filters and created key-value pairs with the following attributes: 

* key: ('state', 'msa', 'county', 'census tract', 'year')
* value: ('loan amount', 1) 

We kept these attributes in the key as it will allow for easy grouping once the processing is complete.  The [reducer](https://github.com/krl22785/HMDA-Analysis/blob/master/AverageMortgage/reduce.py) sums up 'loan amount' and 1 (count) to provide a total mortgage amount and the unique count of originated mortgages for each unique key. 

Here is an example of the output for year 2007: 

![Image1](https://github.com/krl22785/HMDA-Analysis/blob/master/images/chart1.png)  