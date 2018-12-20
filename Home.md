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
5. Results are analyzed using confusion matrix. 99.18% accuracy is observed

6. Data is also trained on GBM to compare its performance with random forest. Using GBM, 96.1% accuracy is obtained and it is less than random forest. Hence random forest is the preferred prediction alogorithm for this data.

7. Random forest algorithm was run on the 20 test sets in the file "pml-testing.csv". All 20 predictions were correct and I was awarded 20 points in the quiz

`B A B A A E D B A A B C B A E E A B B B`