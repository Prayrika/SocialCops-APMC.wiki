Welcome to the SocialCops-APMC wiki!
# Methodology and Analysis:
  - Our raw dataset looks like:
    ?????????????
  - The dataset consists of arrival(in quintal), date, minimum, maximum and modal prices, etc. for various commodities in various APMCs of Maharashtra. The seasonality detection is done on modal prices of commodity in a particular APMC. 
## Need for Scaling the Data : 
Since the dataset has large fluctuations of values for prices(on an annual basis) ranging from as low as 10 to as high as 10165 for modal prices in 2016, the data needs to be normalised between 0 and 1 before being passed on for filtering the outliers. 
- A glimpse of the scaled prices:
  ??????
## Filtering Outliers:
   - On obtaining the scatter matrix of the prices,we notice that outliers are located far from the normal datapoints in regions of low density, as a separate 'outlier cluster'. Therefore, we apply OneClassSVM foroutlier detection with degree one owing to the linear correlation among variables.

