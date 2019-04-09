What can we do?
Change no. of outputs from 3 to 10
Reduce the features
Feature reduction
balancing out the dataset

Problems:
Less no. of samples
No real correlation between output and data
skewed dataset
### Regression on predicting the confidence

![](https://i.ibb.co/xJG0bYr/regression-summary.png)
### Inference
* Multiple R suggests there is a good correlation in this regression of features predicting the confidence
* 37% of the points fall on the regressions predicted hyper plane, suggesting that regression might not be good for the prediction
* Mean squares of Residuals is 8% of the Total Ss. 


### Important features contributing to the Regression
![Features regression coeff](https://i.ibb.co/4S2pXh5/features-regression-coefficient.png)
### Inference
* We see the the features, mean_pitch, iDifference, intensityQuant, intensity_max, pitch_absolute follow lesser error and p value to predict the output. 
## Individual feature v/s Output

![power vs Confidence ](https://docs.google.com/spreadsheets/d/e/2PACX-1vT61N_7BgXm2GP1ndJu5TcDakP2bwu4lCNohDG_eVAzJT9hIbVOyfLnGtoPr1XTmB6V5cIH-IpySWSS/pubchart?oid=753754581&format=image)
### Inference
* The graph doesn't follow a diagonal path, its horizontal, which signifies that for a value of power there would be multiple values of output (Confidence)
* Meaning, there isn't a good direct correlation between power and confidence
 
![Intensity quant vs Confidence](https://docs.google.com/spreadsheets/d/e/2PACX-1vT61N_7BgXm2GP1ndJu5TcDakP2bwu4lCNohDG_eVAzJT9hIbVOyfLnGtoPr1XTmB6V5cIH-IpySWSS/pubchart?oid=1226445640&format=image)
### Inference
* The graph doesn't follow a diagonal path, its horizontal, which signifies that for a value of intensity quantile there would be multiple values of output (Confidence)
* Meaning, there isn't a good direct correlation between intensity quantile and confidence

## Correlation analysis amongst outputs and features
![correlations](https://i.ibb.co/GM72Vdj/correlation-of-features.png)

> ### Note
> Yellow signifies positive correlation
> Blue signifies negative correlation
> Stronger the correlation, brighter the hue.

### Inference
Strongest features contributing:
* Intensity Quant
* Intensity mean
* Difference of Mean pitch and min Pitch
* meanPeriod
* Mean of formant 3
* Standard deviation difference of Formant 2 and Formant 3
* Jitter
* Jitter Rap


