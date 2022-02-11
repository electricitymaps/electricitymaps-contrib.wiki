## Model overview

The Time Slicer Average (TSA) is an estimation model that does not require a training phase as it uses the dataset directly to compute estimates for missing data points. It does this by using neighbouring observations taken from “slices” of time to compute an average which is used to fill in the missing data. 

### Detailed description

The easiest way to illustrate how the model works is with a simple base case. Let’s consider an arbitrary hourly gap in a dataset:

<img width="470" alt="1" src="https://user-images.githubusercontent.com/3296643/153609012-0c1e18cd-c719-42f6-a398-62298cc31588.png">

What the TSA model will do is look for nearby data points observed at the same hour in the day as the missing data point but from different days in the same month.

<img width="500" alt="2" src="https://user-images.githubusercontent.com/3296643/153609026-aaadf228-f9d7-490f-ace0-ee283459d4d9.png">

Using the selected points from the same hour but on different days in the same month, it will compute an average of the selected points and fill in the gap with this average.


<img width="518" alt="3" src="https://user-images.githubusercontent.com/3296643/153609034-0fa90c20-fa00-4e06-8c21-1abf30984960.png">

The model uses this process for all missing data. In the case where there aren’t enough points in selected “slices'' of time (due to other gaps in the selected “slices”), the model will progressively iterate over wider windows of time until at least 3 observations exist in the selected time “slices” for a window of time. It will then use the average of those selected observations in the chosen window to fill in the missing data.
