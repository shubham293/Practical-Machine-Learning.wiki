Here is the step wise description for completing the project:
1. Read data from training file and partition data into test and train datasets. I have used 80-20 partition between training and test datasets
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
 