[Intro to correlation](https://www.datascience.com/blog/introduction-to-correlation-learn-data-science-tutorials)

The term "correlation" refers to a mutual relationship or association between quantities. More formally, correlation is a statistical measure that describes the association between random variables. 
* Correlation can help in predicting one quantity from another
* Correlation can (but often does not, as we will see in some examples below) indicate the presence of a causal relationship
* Correlation is used as a basic quantity and foundation for many other modeling techniques

The population correlation coefficient ρX,Y between two random variables 
X and Y with expected values 
μ
X
and 
μ
Y
and standard deviations 
σ
X
 and 
σ
Y
is defined as

![](https://github.com/dearleiii/data_science_101/blob/master/predict_house_value/figures/corr_eq2.png)

![](https://github.com/dearleiii/data_science_101/blob/master/predict_house_value/figures/corr_eq1.png)


`df.corr(method ='pearson') `

The output dataframe can be interpreted as for any cell, row variable correlation with the column variable is the value of the cell. As mentioned earlier, that the correlation of a variable with itself is 1. For that reason all the diagonal values are 1.00

