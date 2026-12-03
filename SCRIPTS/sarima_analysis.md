SARIMA Analysis
================
Caroline Clippinger
2026-12-02

# General Information

This data cleaning script is purposed with completing the SARIMA
analysis for the 2000-2015 Philadelphia 19147 property sales. Includes
assumptions checks, data transformation, a train/test split, STL
decomposition, ACF and PACF plots, and comparisons in model performance
across the selected manual model and automatic model. The necessary data
file can be found at `DATA/rtt_19147_monthly.csv` in the GitHub It also
requires the following packages: `dplyr`, `forecast`, `ggplot2`,
`tseries`, `here`, `scales`, and `zoo`. To install these packages use
the `install.packages(c("package_name1", "package_name2", ...))` syntax.

# Loading Packages and Data

``` r
# Installing and loading necessary packages
# Uncomment the following if you do not already have these packages downloaded
#install.packages("dplyr")
#install.packages("forecast")
#install.packages("ggplot2")
#install.packages("tseries")
#install.packages("here")
#install.packages("scales")
#install.packages("zoo")

# Loading the libraries
library(dplyr) # data manipulation
library(forecast) # helps build SARIMA models
library(ggplot2) # for plotting
library(tseries) # for stationarity tests
```

    ## Warning: package 'tseries' was built under R version 4.6.2

``` r
library(here) # for loading data
library(scales) # for plots
library(zoo) # for plots

# Loading the data
data <- read.csv(here("DATA/", "rtt_19147_monthly.csv"))
# Change this depending on where you save the data from the data cleaning script
# navigate to top of RStudio and select Session > Set Working Directory > 
# Choose Directory... in the pop-up window navigate and select whatever folder
# the file is saved in.

set.seed(2026) # For result reproducibility
```

# Session Information

``` r
message("Current R Version: ", R.Version()$version.string)
```

    ## Current R Version: R version 4.6.1 (2026-06-24 ucrt)

``` r
# Documenting package versions
message("\nLoaded package versions:\ndplyr = ", packageVersion("dplyr"), "\nforecasts = ", packageVersion("forecast"), "\nggplot2 = ", packageVersion("ggplot2"), "\ntseries = ", packageVersion("tseries"), "\nhere = ", packageVersion("here"), "\nscales = ", packageVersion("scales"), "\nzoo = ", packageVersion("patchwork"))
```

    ## 
    ## Loaded package versions:
    ## dplyr = 1.2.1
    ## forecasts = 9.0.2
    ## ggplot2 = 4.0.3
    ## tseries = 0.10.63
    ## here = 1.0.2
    ## scales = 1.4.0
    ## zoo = 1.3.2

# Data Preparation

First the data needs to be converted into a time series object for
analysis, the `ts` function assumes that the data is already in
chronological order, which is why we sorted the data during data
cleaning.

``` r
# Creating time-series object
ts_data <- ts(data$median_price, start = c(2000, 1), frequency = 12) 

# Notes:
# start defines when the first observation was in year, month number format
# frequency - defines the seasonal frequency which is the number of observations per unit of time (AKA year), since we used month-year this would be 12
```

# Stationarity Assumption

Before doing anything else we want to visualize our time-series data to
determine whether we need to transform anything. SARIMA assumes
stationarity (a constant mean, variance, and autocorrelation over time),
this should look like constant peaks and valleys over time. However, if
this is not the case a data transformation like Log of Box-Cox can help
make the variance constant, while differencing (orindary or seasonal)
can stabilize a shifting a mean. A Seasonal and Trend decomposition
using LOESS (STL Decomposition) can help determine what forms of data
manipulation are necessary by splitting the time-series data into its
three components: trend, seasonal, and remainder (residual/noise).

## STL Decomposition (Raw Time-Series)

To determine if any transformation is needed (Log or Box-Cox) you would
look at the seasonal panel. If the height of seasonal waves grow when
the trend rises or shrink when the trend falls, this indicates a change
in variance over time. To handle this you would run a Box-Cox test to
determine the best lambda for a transformation.

To determine if any ordinary differencing is needed you would look at
the trend panel. If the trend line slopes steadily upward or downward
(instead of being flat/hovering around 0), that suggests you likely need
ordinary differencing. The `forecast` package’s `ndiffs` function can be
used to determine how many ordinary differences are needed to achieve
stationarity.

To determine if any seasonal differencing is needed you would look at
the seasonal panel. If there is a strong repeating pattern you usually
need seasonal differencing, with the exception being if the observed
pattern is completely constant in which case usually none is needed. The
`forecast` package’s `nsdiffs` function can be used to determine how
many seasonal differences are needed to achieve stationarity.

``` r
# STL Decomposition (Seasonal, Trend, Residual components)
decomposition <- stl(ts_data, s.window = 13)

autoplot(decomposition) +
  labs(title = "STL Decomposition of Time-Series (2000-2015)") +
  theme_minimal() +
  theme(plot.caption = element_text(hjust=0, vjust=1))
```

![](sarima_analysis_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

``` r
# Interpretation Notes for panels from top to bottom:
# Data = unadjusted time series data (overall sense of data)
# Trend = long-term upward or downward direction of data (visual indication of d parameter in SARIMA)
# Seasonal = repeating patterns that occur within a fixed, known period (visual indication of D parameter in SARIMA)
# Remainder = leftover noise/variation after removing trend and seasonal effects, when you achieve stationarity this should look like random white noise
```

It appears that the data requires both a transformation and
differencing. Since the waves are not a constant height in the seasonal
panel a Box-Cox transformation should be applied. This also suggests a
need for seasonal differencing, but we can confirm this with `nsdiffs`
as previous mentioned. The trend panel suggests a need for ordinary
differencing, but we can confirm this with `ndiffs` as previously
mentioned.

## Transforming Data

When transforming data to achieve stationarity you should check it after
each change to prevent over-transforming unnecessarily.

### Box-Cox

After a Box-Cox transformation the re-check can be done using the STL
decomposition to see if the seasonal panel now indicates constant
variance. Also check the remainder panel to see if any previous spikes
are not roughly equal across the low/high periods.

``` r
# Box-Cox test
BoxCox.lambda(ts_data)
```

    ## [1] 0.3999853

``` r
# Interpretation notes: 
# The lambda should be rounded based on its absolute value either to nearest half number (if < 1) or whole number (if > 1). If it equals 1 not transformation is necessary. The rounded lambda indicates what you should raise your data to. Common lambdas are 0.5 (square-root transformation) or 0 (log transformation)

# Applying transformation (lambda = 0.05, square-root)
ts_sqrt <- sqrt(ts_data)

# Rechecking STL Decomposition
decomposition <- stl(ts_sqrt, s.window = 13)

autoplot(decomposition) +
  labs(title = "STL Decomposition of Square-root Time-Series (2000-2015)") +
  theme_minimal() +
  theme(plot.caption = element_text(hjust=0, vjust=1))
```

![](sarima_analysis_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

### Differencing

After differencing the re-check can be done using the STL decomposition
to see if the trend panel now indicates constant mean (horizontal line).
You can also use the Augmented Dickey-Fuller (ADF) test where a
significant value (p \<.05) indicates a sucessful rejection of the null
hypothesis, which is that there is not stationarity.

``` r
# You apply differencing by first applying ordinary differencing and checking if it fixes stationarity. If it does not, then you apply seasonal differencing as well and re-check. To apply differencing use diff(data, lag = d/D).


# Checking number of ordinary differences needed
d <- ndiffs(ts_sqrt)
cat("\nSuggested number of ordinary differences (d) =", d)
```

    ## 
    ## Suggested number of ordinary differences (d) = 1

``` r
# Applying single (d=1) ordinary differencing
o_diff_data <- diff(ts_sqrt, lag = d)

# Checking stationarity with ADF test
adf.test(o_diff_data)
```

    ## Warning in adf.test(o_diff_data): p-value smaller than printed p-value

    ## 
    ##  Augmented Dickey-Fuller Test
    ## 
    ## data:  o_diff_data
    ## Dickey-Fuller = -8.0771, Lag order = 5, p-value = 0.01
    ## alternative hypothesis: stationary

``` r
# Rechecking STL Decomposition
decomposition <- stl(o_diff_data, s.window = 13)

autoplot(decomposition) +
  labs(title = "STL Decomposition of Square-root (d=1) Time-Series (2000-2015)") +
  theme_minimal() +
  theme(plot.caption = element_text(hjust=0, vjust=1))
```

![](sarima_analysis_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

``` r
# The ADF test was significant and the trend panel now hovers around 0 this means we can be confident our data is now stationary and ready for determing the other SARIMA parameters.
```

# Determining Other Model Parameters

SARIMA has a total of seven parameters, but we already know three of
them at this point. When turning our data into a time-series we had to
define the seasonal frequency which we set to 12 since we have monthly
data with a yearly seasonality. This equates to the S parameter.
Additionally, when checking stationarity and adjusting our data to meet
that assumption we determined that only a single ordinary differencing
was necessary, this means the d parameter is 1. Since we did not need to
complete any seasonal differencing, the D parameter is 0.

The other four parameters are as follows:

- p: number of lag observations included in the model

- P: number of seasonal lag observations included in the model

- q: the size of the moving average window

- Q: the size of the seasonal moving average window

## ACF and PACF Plots

To determine the remaining parameters we can use AutoCorrelation
Function (ACF) and Partial AutoCorrelation Function (PACF) plots. The
ACF plot helps determine the value of q/Q by showing the correlation
between the time-series and its lagged versions. The PACF plots helps
identify p/P by showing the correlation between the time-series and its
lagged versions after removing the contributions of earlier lags.

These plots show the total correlation at each lag. When looking at the
ordinary parameters (lowercase ones) you would look at earlier lags like
1, 2, or 3. When looking at the seasonal parameters (uppercase ones) you
would look at lags around the seasonal intervals, in our case every 12
lags since we have monthly data. Lags at those early and seasonal points
should be weighted more heavily in parameter decisions and
interpretation. There are also two dotted lines above and below zero,
this is the significance band, so any lag that exceeds the band is
indicating a statistically significant correlation.

``` r
# Dispalying the time-series and its ACF and PACF plots
ggtsdisplay(o_diff_data)
```

![](sarima_analysis_files/figure-gfm/unnamed-chunk-6-1.png)<!-- -->

``` r
# Top is time plot of data
# Interpretation notes:
# ACF (q and Q)
# - q: typically equals the last early lag where the correlation is significant (outside the significance band), but if it shows a gradual decay back into the significance band while PACF showed an abrupt drop this can indicate q = 0
# - Q: typically equals the number of lags on seasonal intervals that are significant (follows the decay logic of q to indicate potential Q=0)

# PACF (p and P) 
# - p: typically equals the last early lag where the correlation is significant (outside the significant band), but if it shows a gradual decay back into the significance band while ACF showed an abrupt drop this can indicate p = 0
# - P: typically equals the number of lags on seasonal intervals that are significant (follows the decay logic of p to indicate potential P=0)


# Suggested parameters for SARIMA(p,d,q,P,D,Q)[S]
# p = 0 (but significant lags at 1 and 2 suggest those should be tested as alternatives but that is beyond the scope of this case study)
# d = 1
# q = 1 (lag 1 is last significant one before abrupt drop)
# P = 0 (all lags at seasonal interval not significant)
# D = 0
# Q = 1 (only 1 lag at seasonal interval is significant)
# S = 12
```

# Building SARIMA Models

Beyond the manual selection, the `forecast` package includes a function
(`auto.arima`) that uses the data to determine the best parameters and
fit the data to a SARIMA model. It can be helpful to use this as an
alternative model compared to the one manually selected using ACF and
PACF plots.

With the potential model parameters manually decided we can finally fit
our SARIMA models and compare them. It is important that you give the
original raw time-series data and the indicate using the `lambda`
argument what transformation had been applied when determining
subsequent model parameters. You do not want to feed data that was
already differenced because it will impact how the model integrates
forecasts and make outputs more difficult to interpret since they will
not reflect actual property prices.

``` r
# Auto-suggested model from earlier: SARIMA(0,1,1)(0,0,2)[12]
fit_auto <- auto.arima(ts_data, seasonal = TRUE, lambda = .5) 
# Set seasonal as true since frequency (S) was set to 12 when creating the time-series
# Set lambda as .5 since that was the decided lambda for the Box-Cox transformation

# Manually-decided model from earlier: SARIMA(0,1,1)(0,0,1)[12]
fit_manual <- forecast::Arima(ts_data,
                      order = c(0,1,1),
                      seasonal = list(order = c(0,0,1), period = 12),
                      lambda = .5
                      )

# Evaluating fit
summary(fit_auto)
```

    ## Series: ts_data 
    ## ARIMA(0,1,1)(0,0,2)[12] with drift 
    ## Box Cox transformation: lambda= 0.5 
    ## 
    ## Coefficients:
    ##           ma1    sma1    sma2   drift
    ##       -0.7779  0.1649  0.2050  3.2415
    ## s.e.   0.0466  0.0780  0.0917  1.1959
    ## 
    ## sigma^2 = 3062:  log likelihood = -1036.64
    ## AIC=2083.28   AICc=2083.61   BIC=2099.54
    ## 
    ## Training set error measures:
    ##                    ME     RMSE      MAE        MPE     MAPE      MASE
    ## Training set 13.68817 27436.47 21401.74 -0.8379688 9.402478 0.6471727
    ##                    ACF1
    ## Training set 0.01562825

``` r
summary(fit_manual)
```

    ## Series: ts_data 
    ## ARIMA(0,1,1)(0,0,1)[12] 
    ## Box Cox transformation: lambda= 0.5 
    ## 
    ## Coefficients:
    ##           ma1    sma1
    ##       -0.6968  0.1221
    ## s.e.   0.0549  0.0685
    ## 
    ## sigma^2 = 3241:  log likelihood = -1042.42
    ## AIC=2090.83   AICc=2090.96   BIC=2100.59
    ## 
    ## Training set error measures:
    ##                   ME     RMSE      MAE      MPE     MAPE      MASE       ACF1
    ## Training set 4606.08 28343.83 22104.24 1.068429 9.598031 0.6684158 -0.0174957

In the SARIMA summary a lot of information is given that can best be
split into model parameters, model fit, and training accuracy.

The model estimates four parameters on the differenced, Box-Cox
transformed (lambda = 0.5) scale. The non-seasonal moving average
(`ma1`) measures how much of last month’s unexpected forecast error
(shock) carries into the current month’s change. The seasonal moving
average terms (`sma1` and `sma2`) measure how much of the unexpected
forecast errors from 12 months ago and 24 months ago, respectively,
still affect the current month. Essentially, these values represent the
proportion of a prior period’s shock that carries forward. A positive
coefficient means a shock (an unexpectedly high or low value) carries
momentum in the same direction into the current period, whereas a
negative coefficient means a shock in either direction tends to reverse
(bounce back) in the current period. Drift represents the average
month-to-month change on the differenced, transformed scale.

The model also returns goodness-of-fit metrics, specifically the Akaike
Information Criterion (AIC) and Bayesian Information Criterion (BIC).
Lower values on both metrics indicate a better balance between model fit
and complexity when comparing candidate models on the same transformed
data.

Finally, the training set metrics evaluate in-sample prediction error.
For this case study, we focus on RMSE and MAPE. Importantly, because
lambda was specified inside the model function, R automatically
back-transforms the predictions so these error metrics are on the
original data scale (dollars). RMSE measures the typical magnitude of
prediction misses while penalizing larger errors more heavily, and MAPE
expresses the average forecast error as a percentage of the actual
values.

## Manual model diagnostics

This process can be streamlined using the `checkresiduals` function from
the `forecast` package. This produces three diagnostic plots and
completes an Ljung-Box test. This is done to assess whether the model
adequately fits the data and if its assumptions are reasonably met. This
is done by looking at the model’s residuals which is essentially how far
off the model’s predictions are from the observed values. You want a
constant mean centered around zero, constant variance over time
(homoscedasticity), normality, and no significant autocorrelation.

The top panel of plots is the residuals over time and can help identify
anything the model failed to capture. It should show points randomly
scattered around zero without a discernible structure.

The bottom left panel of plots is the autocorrelation in residuals (ACF
Plot). Ideally there should be no significant autocorrelation if the
model successfully captured the non-seasonal and seasonal dependencies.
However, mainly focus on spikes at the key low lags (i.e., 1, 2, 3) and
at the key seasonal interval lags (i.e., 12, 24, 36).

The bottom right panel is the histogram of residuals and demonstrate if
the residuals meet the assumption of normality, in which case should see
a general bell shape centered around zero.

Finally, the Ljung-Box Test is a statistical test to check
autocorrelation in the residuals. The null hypothesis is that there is
no autocorrelation (residuals are independently distributed), meaning
you want a non-significant p-value (greater than 0.05) so that you fail
to reject the null. It is best to interpret this alongside your ACF plot
though since you can obtain significant results from random noise.

``` r
checkresiduals(fit_manual)
```

![](sarima_analysis_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

    ## 
    ##  Ljung-Box test
    ## 
    ## data:  Residuals from ARIMA(0,1,1)(0,0,1)[12]
    ## Q* = 42.635, df = 22, p-value = 0.005231
    ## 
    ## Model df: 2.   Total lags used: 24

``` r
checkresiduals(fit_auto)
```

![](sarima_analysis_files/figure-gfm/unnamed-chunk-8-2.png)<!-- -->

    ## 
    ##  Ljung-Box test
    ## 
    ## data:  Residuals from ARIMA(0,1,1)(0,0,2)[12] with drift
    ## Q* = 33.102, df = 21, p-value = 0.0451
    ## 
    ## Model df: 3.   Total lags used: 24

# Forecasting

## Prediction with Automatic SARIMA model

``` r
# Auto SARIMA prediction with 36-month forecast
forecast_values_auto <- forecast(fit_auto, h = 36) 


# Plotting
autoplot(ts_data) +
  autolayer(forecast_values_auto, series = "SARIMA Auto Forecast", PI = FALSE) +
  autolayer(forecast_values_auto, series = "SARIMA Auto Forecast", alpha = .2) +
  autolayer(ts_data, series = "Observed (Actual)") +
  labs(
    title = "Property Values: Historical Data and SARIMA Forecast",
    x = "Time (2000-2018)",
    y = "Median Sale Price ($)" 
  ) +
  scale_x_continuous(
    breaks = seq(2000, 2019, by = 2)
  )+ scale_color_manual(
    name = "Model",
    values = c(
    "SARIMA Auto Forecast" = "green",
    "Observed (Actual)" = "black"
  )) +
  scale_y_continuous(labels = label_dollar()) +
  theme_minimal() +
  theme(
    legend.position = "right",
    axis.text.x = element_text(angle = 45, hjust = 1),
    plot.title = element_text(face = "bold")
  )
```

    ## Scale for x is already present.
    ## Adding another scale for x, which will replace the existing scale.

![](sarima_analysis_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

## Manual SARIMA and Seasonal Naive Forecast Model Fitting

A Seasonal Naive Model is a useful comparison for SARIMA because it is a
dummy model. It makes its forecast predictions by forecasting each
period will be equal to its last observed period, thus it will forecast
the median value of December 2016, 2017, and 2018 will be equal to the
observed median value of December 2015.

``` r
# Manual SARIMA prediction
forecast_values_manual <- forecast(fit_manual, h = 36) # forecasting next 36 periods (horizon) - in this case months, also un-transforms data if you did transform earlier so it will be interpretable

# sets each forecast to be equal to the actual observed value from the last corresponding season (i.e., will forecast median value for December 2016 to be that of December 2015)

fit_snaive <- snaive(ts_data, h = 36) # forecasting 36 months
```

### Comparison Visualization

``` r
autoplot(ts_data) +
  autolayer(fit_snaive, series = "Seasonal Naive Forecast", PI = FALSE) +
  autolayer(forecast_values_manual, series = "SARIMA Manual Forecast", PI = FALSE) +
  autolayer(forecast_values_auto, series = "SARIMA Auto Forecast", PI = FALSE) +
  autolayer(ts_data, series = "Observed (Actual)") +
  labs(
    title = "Seasonal Naive vs. SARIMA Forecasts",
    x = "Time (2000-2019)",
    y = "Median Sale Price ($)" 
  ) +
  scale_x_continuous(
    breaks = seq(2000, 2018, by = 2)
  ) + 
  scale_color_manual(
    name = "Model",
    values = c(
    "Seasonal Naive Forecast" = "grey",
    "SARIMA Manual Forecast" = "red",
    "SARIMA Auto Forecast" = "green",
    "Observed (Actual)" = "black"
  )) +
  scale_y_continuous(labels = label_dollar()) +
  theme_minimal() +
  theme(
    legend.position = "right",
    axis.text.x = element_text(angle = 45, hjust = 1),
    plot.title = element_text(face = "bold")
  )
```

    ## Scale for x is already present.
    ## Adding another scale for x, which will replace the existing scale.

![](sarima_analysis_files/figure-gfm/unnamed-chunk-11-1.png)<!-- -->

``` r
# Notes: 
# PI = FALSE - this turns of prediction intervals (PI; confidence bands) to prevent it from being messy
```
