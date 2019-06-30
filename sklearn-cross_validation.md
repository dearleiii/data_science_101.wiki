[SKlearn cross_validation ](https://scikit-learn.org/stable/modules/cross_validation.html)

![Work flow image](https://scikit-learn.org/stable/_images/grid_search_workflow.png)


However, by partitioning the available data into three sets, we drastically reduce the number of samples which can be used for learning the model, and the results can depend on a particular random choice for the pair of (train, validation) sets.


A solution to this problem is a procedure called cross-validation (CV for short). A test set should still be held out for final evaluation, but the validation set is no longer needed when doing CV. In the basic approach, called k-fold CV, the training set is split into k smaller sets (other approaches are described below, but generally follow the same principles). The following procedure is followed for each of the k “folds”:


### Cross validation score 
`>>> scores = cross_val_score(ml_model, data_set, target_set, cv=5)`

scores : in the form of array. i.e. ([0.96..., 1.  ..., 0.96..., 0.96..., 1.        ])

`>>> print("Accuracy: %0.2f (+/- %0.2f)" % (scores.mean(), scores.std() * 2))`

`Accuracy: 0.98 (+/- 0.03)`