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
   - We filter outliers on an annual basis so that annual trends won't lead to the loss of useful data.On obtaining the scatter matrix of the prices, we notice that (i)outliers are located far from the normal data points in regions of low density, as a separate 'outlier cluster' and (ii) the prices are linearly correlated. Therefore, we apply OneClassSVM for outlier detection with degree one owing to the linear correlation among variables. For instance, the scatter_matrix for 2014 data looks like: ???????
   - And,hence, the outliers detected for 2014 are: ???
   - The percentage of outliers detected for 2014, 2015 and 2016 are 4.986%, 4.981% and 5.001 % respectively.

## Detecting Seasonality:
   - We can detect the seasonality type of each cluster of APMC and Commodity by first inspecting its raw data and then, obtaining its seasonal decomposition plots to derive insights about the trends in price over time. We will proceed our further analysis with example of the (Ahmednagar, Bajri) cluster and notice the seasonality in the modal price of Bajri crop in the Ahmednagar APMC. 
  - On plotting the data of modal prices, we obtain the following graph: ????????
   This graph reveals a periodic pattern of rise and fall with a rising trend along the time axis indicating a multiplicative seasonality. To derive more insight we obtain an autocorrelation plot of modal price of Bajri and notice a peak approximately after every 4 months. ???????
 - Once the seasonality type is deduced, we can obtain the seasonal decomposition plot as shown to better visualise the trends and seasonal pattern followed by the crop in that particular region.
?????????
- A comparison of the deseasonalised prices (i.e., prices accounting only for the trend) and the modal prices provided in the datasets reveals the following graph:
???????????
 
 

