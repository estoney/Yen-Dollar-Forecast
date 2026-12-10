Forecasting the Yen–Dollar Exchange Rate
================
Ethan Stonecipher
2026-05-12

``` r
dex = read.csv('DEXJPUS.csv')
```

# Understand the problem & data

Monthly Japanese yen per U.S. dollar, 2021–2025 (FRED series DEXJPUS).

``` r
plot.ts(dex$DEXJPUS, main = 'Japanese Yen to U.S Dollar Exchange Rate', ylab = 'Japanese Yen to One U.S Dollar')
```

![](yen_dollar_forecast_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->

The mean is not constant over time, so the original series is not
stationary.

# Differenced data

The mean changes but the variance looks roughly constant, so we
difference the series once.

``` r
differenced_data2 = diff(dex$DEXJPUS)
plot.ts(differenced_data2, ylab = 'Differences', main = 'Differences of Japanese Yen to U.S. Dollar Exchange Rate')
```

![](yen_dollar_forecast_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

The differenced series has a constant mean and variance, so it is
stationary.

# Model Specification

``` r
acf(differenced_data2, main = 'Autocorrelation Function of Differenced DEXJPUS')
```

![](yen_dollar_forecast_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

``` r
pacf(differenced_data2, main = 'Partial Autocorrelation Function of Differenced DEXJPUS')
```

![](yen_dollar_forecast_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

Only the first lag is significant in both the ACF and PACF, so we
consider AR(1), MA(1), and ARMA(1,1) on the differenced data.

arima(time_series, order = c(p, d, q)): p is the AR order, d is the
degree of differencing, and q is the moving average order.

# Model Estimation

## AR(1)

``` r
modelAR=arima(dex$DEXJPUS,order =c(1,1,0))
modelAR
```

    ## 
    ## Call:
    ## arima(x = dex$DEXJPUS, order = c(1, 1, 0))
    ## 
    ## Coefficients:
    ##          ar1
    ##       0.3209
    ## s.e.  0.1220
    ## 
    ## sigma^2 estimated as 11.4:  log likelihood = -155.57,  aic = 315.14

95% confidence interval for the AR(1) coefficient:

``` r
z = qnorm(0.975, mean = 0, sd = 1)
0.3209 - z*0.1220
```

    ## [1] 0.08178439

``` r
0.3209 + z*0.1220
```

    ## [1] 0.5600156

## MA(1)

``` r
modelMA=arima(dex$DEXJPUS,order =c(0,1,1))
modelMA
```

    ## 
    ## Call:
    ## arima(x = dex$DEXJPUS, order = c(0, 1, 1))
    ## 
    ## Coefficients:
    ##          ma1
    ##       0.4532
    ## s.e.  0.1289
    ## 
    ## sigma^2 estimated as 10.86:  log likelihood = -154.18,  aic = 312.36

95% confidence interval for the MA(1) coefficient:

``` r
0.4532 - z*0.1289
```

    ## [1] 0.2005606

``` r
0.4532 + z*0.1289
```

    ## [1] 0.7058394

## ARMA(1,1)

``` r
modelARMA=arima(dex$DEXJPUS,order =c(1,1,1))
modelARMA
```

    ## 
    ## Call:
    ## arima(x = dex$DEXJPUS, order = c(1, 1, 1))
    ## 
    ## Coefficients:
    ##           ar1     ma1
    ##       -0.1722  0.5877
    ## s.e.   0.2441  0.1941
    ## 
    ## sigma^2 estimated as 10.77:  log likelihood = -153.96,  aic = 313.91

95% confidence intervals for the AR(1) and MA(1) coefficients:

``` r
-.1722 - z*0.2441
```

    ## [1] -0.6506272

``` r
-.1722 + z*0.2441
```

    ## [1] 0.3062272

``` r
.5877 - z*0.1941
```

    ## [1] 0.207271

``` r
.5877 + z*0.1941
```

    ## [1] 0.968129

If 0 is not in the interval, we reject the null hypothesis that the
coefficient equals 0. The AR(1) coefficient’s interval contains 0, so it
is not significant and ARMA(1,1) is not used.

# Diagnostic Checking

## AR(1)

``` r
plot.ts(modelAR$residuals, ylab = 'Residuals', main = 'Time Series of Residuals')
```

![](yen_dollar_forecast_files/figure-gfm/unnamed-chunk-13-1.png)<!-- -->

``` r
acf(modelAR$residuals, main = 'Autocorrelation Function of Residuals')
```

![](yen_dollar_forecast_files/figure-gfm/unnamed-chunk-14-1.png)<!-- -->

``` r
Box.test(modelAR$residuals, lag = 10, type = 'Ljung-Box', fitdf = 1)
```

    ## 
    ##  Box-Ljung test
    ## 
    ## data:  modelAR$residuals
    ## X-squared = 11.724, df = 9, p-value = 0.2293

``` r
hist(modelAR$residuals, main = 'Histogram of Residuals', xlab = 'Residuals')
```

![](yen_dollar_forecast_files/figure-gfm/unnamed-chunk-16-1.png)<!-- -->

``` r
qqnorm(modelAR$residuals)
```

![](yen_dollar_forecast_files/figure-gfm/unnamed-chunk-17-1.png)<!-- -->

``` r
shapiro.test(modelAR$residuals)
```

    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  modelAR$residuals
    ## W = 0.93666, p-value = 0.00385

## MA(1)

``` r
plot.ts(modelMA$residuals, ylab = 'Residuals', main = 'Time Series of Residuals')
```

![](yen_dollar_forecast_files/figure-gfm/unnamed-chunk-19-1.png)<!-- -->

``` r
acf(modelMA$residuals, main = 'Autocorrelation Function of Residuals')
```

![](yen_dollar_forecast_files/figure-gfm/unnamed-chunk-20-1.png)<!-- -->

``` r
Box.test(modelMA$residuals, lag = 10, type = 'Ljung-Box', fitdf = 1)
```

    ## 
    ##  Box-Ljung test
    ## 
    ## data:  modelMA$residuals
    ## X-squared = 9.7338, df = 9, p-value = 0.3725

``` r
hist(modelMA$residuals, main = 'Histogram of Residuals', xlab = 'Residuals')
```

![](yen_dollar_forecast_files/figure-gfm/unnamed-chunk-22-1.png)<!-- -->

``` r
qqnorm(modelMA$residuals)
```

![](yen_dollar_forecast_files/figure-gfm/unnamed-chunk-23-1.png)<!-- -->

``` r
shapiro.test(modelMA$residuals)
```

    ## 
    ##  Shapiro-Wilk normality test
    ## 
    ## data:  modelMA$residuals
    ## W = 0.948, p-value = 0.01255

Both models’ residuals are uncorrelated and centered on zero, but
neither fully satisfies normality at α = 0.05. MA(1) passes at α = 0.01;
AR(1) does not.

# Model Assessment

MA(1) is the final model: its coefficient is significant and every
assumption holds except normality at α = 0.05.

``` r
modelMA
```

    ## 
    ## Call:
    ## arima(x = dex$DEXJPUS, order = c(0, 1, 1))
    ## 
    ## Coefficients:
    ##          ma1
    ##       0.4532
    ## s.e.  0.1289
    ## 
    ## sigma^2 estimated as 10.86:  log likelihood = -154.18,  aic = 312.36

# Model Deployment

One-month-ahead forecast with a 95% prediction interval:

``` r
forecast = predict(modelMA, n.ahead=1)
forecast$pred
```

    ## Time Series:
    ## Start = 61 
    ## End = 61 
    ## Frequency = 1 
    ## [1] 155.7787

``` r
forecast$se
```

    ## Time Series:
    ## Start = 61 
    ## End = 61 
    ## Frequency = 1 
    ## [1] 3.294788

``` r
forecast$pred - z*forecast$se
```

    ## Time Series:
    ## Start = 61 
    ## End = 61 
    ## Frequency = 1 
    ## forecast$pred 
    ##       149.321

``` r
forecast$pred + z*forecast$se
```

    ## Time Series:
    ## Start = 61 
    ## End = 61 
    ## Frequency = 1 
    ## forecast$pred 
    ##      162.2364

The actual exchange rate was 154.34, inside the 95% prediction interval.
