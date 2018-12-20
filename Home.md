Here is the step wise description for completing the project:
1. Read data from training file and partition data into test and train datasets. I have used 80-20 partition between training and test datasets. The test data set referred to here is the data within the file "pml-training.csv" and not the 20 test sets provided in a separate file
```R
#Get training data
data<-read.csv("C:/Learning/Machine Learning/pml-training.csv")

#Partition the data into testing and training
inTrain<-createDataPartition(y=data$classe,p=0.8,list=FALSE)
testing<-data[-inTrain,]
training<-data[inTrain,]
```
2. Since the variables in datasets have a large range (some variables vary between -180 to +180), it was considered necessary to center scale the variables. This was done on both train and test data sets
```R
#Scaling all the variates on both test and train data
training2<-preProcess(training[,-c(1,3,4,7,160)],method=c("center","scale"))
training3<-predict(training2, training)
testing3<-predict(training2, testing)
```
3. Many variables in the data are non-independent or non-useful for prediction. For example, max yaw column is actually a summarization to give the maximum value of yaw for all yaw values in the particular window (denoted by column num_window). Hence it is not an independent variable.
Similarly, the first 7 columns that include username, timestamps etc. are not variables that will be used in the prediction algorithms. All these variables are removed.
```R
#Remove non independent and other non useful columns
col_index<-!grepl("max|min|kurtosis|amplitude|skewness|avg|stddev|var", colnames(training3))
training3<-training3[col_index]
testing3<-testing3[col_index]
training3<-training3[,-c(1:7)]
testing3<-testing3[,-c(1:7)]
```
4. Now the data is trained on Random forest algorithm using 5-fold cross validation and the algorithm is tested on the test data set
```R
#Training on Random Forest Algo using 5 fold cross validation
trainControl <- trainControl(method="cv", number=5, verboseIter=FALSE)
rf<-train(classe~.,method="rf", data=training3, trainControl=trainControl)
x1<-predict(rf,testing3[,-53])
```
5. Results are analyzed using confusion matrix
```R
Confusion Matrix and Statistics

          Reference
Prediction    A    B    C    D    E
         A 1114    8    0    0    0
         B    2  748    1    0    0
         C    0    3  683   12    0
         D    0    0    0  629    4
         E    0    0    0    2  717

Overall Statistics
                                          
               Accuracy : 0.9918          
                 95% CI : (0.9885, 0.9944)
    No Information Rate : 0.2845          
    P-Value [Acc > NIR] : < 2.2e-16       
                                          
                  Kappa : 0.9897          
 Mcnemar's Test P-Value : NA              

Statistics by Class:

                     Class: A Class: B Class: C Class: D Class: E
Sensitivity            0.9982   0.9855   0.9985   0.9782   0.9945
Specificity            0.9971   0.9991   0.9954   0.9988   0.9994
Pos Pred Value         0.9929   0.9960   0.9785   0.9937   0.9972
Neg Pred Value         0.9993   0.9965   0.9997   0.9957   0.9988
Prevalence             0.2845   0.1935   0.1744   0.1639   0.1838
Detection Rate         0.2840   0.1907   0.1741   0.1603   0.1828
Detection Prevalence   0.2860   0.1914   0.1779   0.1614   0.1833
Balanced Accuracy      0.9977   0.9923   0.9970   0.9885   0.9969
'''
