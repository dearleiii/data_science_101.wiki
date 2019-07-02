### Random Forest 

- Multiclass problems

- Random Forest works well with a mixture of numerical and categorical features. When features are on the various scales, it is also fine. Roughly speaking, with Random Forest you can use data as they are. 

### SVM 

- Intrinsically two-class. For multiclass problem you will need to reduce it into multiple binary classification problems.

- SVM maximizes the "margin" and thus relies on the concept of "distance" between different points. It is up to you to decide if "distance" is meaningful. As a consequence, one-hot encoding for categorical features is a must-do. Further, min-max or other scaling is highly recommended at preprocessing step.



References: 

[When to use DL](https://sebastianraschka.com/faq/docs/deeplearn-vs-svm-randomforest.html)