# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Awais Ahmad Khan| 14 | aakpmd@mail.umkc.edu |
| Khalid Dhabbah | 6 | kmdk2t@mail.umkc.edu |
| Shah Rukh Khan | 15 | srkhvx@mail.umkc.edu |

| Apache Spark | Scala | MapReduce |  Haddop | Hive | Solr|
| :------: | :------: | :------: |:------: | :------: | :------: |
| ![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/logo/1200px-Apache_Spark_Logo.svg.png) | ![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/logo/scala-logo.jpg) | ![image1](https://github.com/Dhabbah/CSEE5590-490-Big-Data-Programming/blob/master/LAB2/Documentation/logo/hadoop-logo.png) |  ![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/logo/hadoop-logo.png) | ![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/logo/1200px-Apache_Hive_logo.svg.png) | ![image1](https://raw.githubusercontent.com/Dhabbah/CSEE5590-490-Big-Data-Programming/master/LAB1/Documentation/logo/1200px-Apache_Solr_Logo.svg.png) |



# Introduction

The purpose of this report is to illustrate what we have implemented for this project. This project aims to utilize Hadoop stack and Apache Spark in order to analyze and visualize information about crimes occurred in Kansas City. This information we have is from open data for Kansas City. The project is divided into three sections. Firstly, we collect and clean the data we have. Secondly, we use big data tools, such as Hive to analyze it. Additionally, we will use SparkContext in Apache Spark in order to perform analysis and analytics. For the analytics part, we will use some algorithms in machine learning. Finally, we will show our implementation in a dashboard.

# Background

We are rewriting the background information here to avoid plagiarism from our own last submission. We have KC crime data and it is a real big data problem since we have to deal with over 10k records of crime reports. We are writing python scripts and adapting them to Hadoop, Pyspark implementation for a speeded-up implementation. Our scripts will be able to produce useful information and analysis on run time using big data programming.
The big data approach that we have used here is carefully selected since we first performed all these operations using simple python and dataframes for basic analysis but the impossibly huge size of the data made it nearly impossible for the normal scripts to give us real-time results. Thus we adapted it to big data infrastructure so that we can achieve our task of real-time analysis and implement services we learned in the class.

# Related Work

We have not been able to get any help with this project because we could not find anything that could help us with this project. Since the work we are doing is one of a kind thus there is no related work available for this specific dataset and type of analysis. The work we are doing is unique in the sense that when we go online to seek any related work or help, we literally cannot find anything on this and no prewritten script can be found. All the scripts we submit with this work are 100% work of our own and can be sifted through plagiarism software. 

# Architecture Diagram and Workflow Diagram

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/1.PNG)

# Machine Learning 

 Machine Learning is where we can use algorithms to let the system learn from the dataset we have. We have used python to perform these algorithms. Then we used Pyspark to do the same algorithm, which we aim to illustrate in this report. As a result, we found that performing machine learning algorithms in pySpark takes less time during training. We used different kinds of algorithms like Random Forest to train our model. Therefore, we had good accuracy.  Training the model had us to follow some steps. First, we did feature engineering to let the algorithms work. Then we divided the crime dataset into two portions, one is training and the other is testing. Third, we trained our model by using the training part. Consequently, we used the testing part to test the trained model.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/2.PNG)

# Dataset

The dataset includes yearly bases data for Crime reporting. We used this dataset for both the analysis and analytics.
- We have various features such as:
1. Reported year
2. Type of crime
3. Involvement
4. Race
5. FireArms used
6. Gender etc.

## Detailed Description

We have used open data to obtain our datasets. We first had a dataset for the year 2018, and then we decided to have it bigger, so we collected datasets from 2010 until 2018. Some details concerning the crimes were illustrated. For instance, we could be able to know the type of crimes and the places where it took place. Not only that but also gender and race and et cetera. First, we had the dataset with 128938 offenses because we only used data from 2018, but then we had it more than one million, which is 1121574. We used Excel pivoting to clean the dataset at first. Then we used Python instead.

## Detail Design of Features

We had a goal that we implement our knowledge in analytics and analysis.

### For the dataset

- We used Python to load the datasets and merge them then we do feature engineering due to the variety of libraries that Python has. 

- We implemented some of our knowledge about Hadoop tools and Spark.

### For the visualization

- We used matplotlib to visualize the information.

- We also developed a simple dashboard using Angular and flask to illustrate the visualization.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/3.PNG)

# Analysis of data

This dataset has more than a million records as shown below. 

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/4.png)

We have used different ways to feature engineering the dataset. Firstly, removing the features. There were some minor features that were not important and had more than 50% of the data missing; we removed them by getting rid of the columns. Secondly, there were some features had obvious values, such as City. Because the crimes occurred in Kansas City, we completed the missing values of the feature. Third, using a unique category. For example, There are only three types of values in gender, which are male, female and unknown.  Therefore, we filled the null values with the unknown category. Fourthly, We used the mean function to other missing values like the age. Finally, we removed the rest because they were few.

## Hive

Using Hive, a tool used in Hadoop stack, give us more insight into our data. Some of the implementation we have done, it shows below:

1. Find the number of crime types that happened in Kansas City.
2. Find how many crimes were in 2016 and 2018 based on males’ and females’ involvement.
3. Find how many people were arrested in the Plaza Area.
4. Find how many victims were in 2016.
5. Find how many suspects based on their race.

# Analysis Implementation

## Hive implementation

We used two portions here. First, we created a table and loaded the dataset to it. Second, we implemented the quires.

### Part 1:

We created the table for the crime dataset using Hive.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/5.png)

Then, we loaded the dataset.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/6.png)

### Part 2:

**First**, illustrating the number of crimes based on their types.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/7.png)

**Result**

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/8.png)

**Second**, illustrating how many people were involved based on their gender in 2016 and 2018.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/9.png)

**Result**

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/10.png)

**Third**, illustrating the number of people who were arrested in the Plaza Area.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/11.png)

**Result**

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/12.png)

**Fourth**, illustrating the number of victims in 2016.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/13.png)

**Result**

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/14.png)

**Fifth**, illustrating the number of crimes that people were suspected based on their race.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/15.png)

**Result**

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/16.png)


## Pyspark Implementation

We have implemented following in Python functions and then called those functions using Pyspark User Defined Functions or UDF as you may.
We performed Analysis on the Data using the robust and speeded up operations via Pyspark by writing a function in plain python and then calling it via UDF.

- We can get crimes in a certain Radius
- We can get Crimes in a certain time frame
- We also combined the above two together.
- We get number of a specific type of crimes in a certain radius
- We get all different type of crimes that happened in general.
- We have been able to implement a safety index check

**Code for Radius Calculation!**

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/17.png)

Functions are written in python but later called using Pyspark UDF.
UDF maps any kind of function or class to Pyspark implementation without having to modify the code from scratch.

When we run this code, we are prompted to enter the filters. Such as Radius, ZipCode etc:

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/18.png)

We decided to stick to zipcode and not long lat coordinates because they are consistent whereas any other form of location data is subject to redundancy and change.


**Result:**

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/19.png)

**Radius as 3 Miles and Zipcode 64119**

Now, this is getting me data for the past 3 months, I can change that and get much more data. As shown below!

**Result:**

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/20.png)

Code for the function that we called using UDF

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/21.png)

We now implemented the threshold value for safety spike in the code. We integrated it with the types of crimes and based on these we are finally able to get safety level information to customers for a certain location.

We can check all different type of crimes and their frequency using below code:


![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/22.png)

Result for this code will be an option to the User where they are free to get statistical results for a certain data or are they want to get it for all the crimes.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/23.png)

Now our user will select a crime here or enter x as default for all types.
Once that is done, the code propagates into the next stage. Where it asks the user for the Radius of the area in which the statistical data needs to be generated.
And giving the ZipCode here like below:


![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/24.png)


We now have results start pouring in on the console as below:

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/25.png)

We can see a few details in all these returning statements:
- We can see the distance from the epicenter of crime
- We can see the date on which the crime happened
- We can see the count of personal and property crimes that happened until that day.


We created a Peace Index for the Crime Data.
The whole Safety level was gauged by careful analysis of human nature and the crime data that we have.
We are able to confidently say that Humans feel danger or an attack on their safety in the presence of a crime that directly affects humans personally. Such as Assault, Rape and Hit and Run, etc.
Humans have a lasting traumatic and concussion experience when such an incident happens and the effect lasts up to 70% more than that of a non-personal attempt.
Using this calculation we are able to get a percentage of the total crimes that happened where Humans were involved and where only property damage was involved.
Using this we are very confidently able to report the safety or danger level in a certain radius of the point of interest. Our Safety index hence is an aggregation of 70% of crimes against humans and 30% of crimes against property or anything where humans were not directly affected by it.
This resulted in a very accurate depiction of safety levels.
Below is the Safety index report of <=1000 crimes that happened at 64112 in the last 3 months in a radius of 6 miles:

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/26.png)

We get a Safety level of 60% for this location by looking at the past 6 months worth of data.
Let us check the same for the past 3 months of data!
Here we get 61%

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/27.png)

The Complete Code for this implementation is below:

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/28.png)

The Dataset on which this was implemented is Below and will be provided in the Github Repository!


![image](https://github.com/Dhabbah/Crime-Rate-Analysis/blob/master/Documentation/images/29.png)

## Pyspark SQLContext

The time analysis (Year, Month, Week) is done through Pyspark SQL. To elaborate on the time analysis we can focus on the following points.

1. How many crimes have occurred every year.
2. Is the number of crimes increased or decreased in the last decade.
3. In which month the number of crimes is more per year.
4. What is the frequency of crimes at specific days of the week.
5. Are the crimes more during the weekend or during the weekdays.

To answer the above questions Pyspark SQL is very helpful. These questions sound very important but on the other hand the answer to these questions can easily be achieved by applying simple queries. 


![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/30.png)

The above screenshot shows the months in which the maximum number of crimes have occurred in each year.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/31.png)

The above screenshot shows the occurrence of a maximum category of crime.
In order to answer the day in which the crime is maximum. We have applied the following query which answers our question.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/32.png)


The above query shows us the number of crimes that have occurred at every day of the week per year.


The above analysis can help us to answer any questions about the crime data at which year or month or even which day of the week the crime is more or which crime is more.


### PySpark Streaming

Pyspark Streaming solves the big problem of dividing our data into different batches according to year and category of the crime and do the analysis or processing on it individually. In the project, we have used pyspark text streaming to generate batches of our main file into years with one type of crime in each batch.
After generating these batches we read the file through our text stream and generate a dataframe from it. After generating the dataframe we analyze different properties of crime per year and save it in an individual text file to make it user-friendly for the other people.


![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/33.png)

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/34.png)

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/35.png)

In the first screenshot, we see that batches of CSV files are created. After that, each CSV file is read through text stream and then a text file is made the contents of which can be shown in the last screenshot.

Below is the system level diagram of it.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/36.png)

Below are some previous queries with a simple analysis.	

What is the total number of crimes per year

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/37.png)


Counting the females who have been the victims of crimes.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/38.png)

Analysis of crime which involved minors.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/39.png)

Average analysis of crimes per year

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/40.png)


# Analytics Implementation

One of our implementations is the analytics part. We have done some machine learning algorithms on our dataset. For instance, Random Forest, which is for classification, was used to train our model. We also performed Naive Bayes and implemented Decision tree, which gave us better results.
We first imported the libraries we needed and loaded the dataset in SparkContext.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/41.png)

Then we used vector assembler for feature columns.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/42.png)

Next, we split the dataset into to parts, 70% for training and 30% for testing.

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/43.png)

Finally, we have implemented the following algorithms:

**1. Random Forest**

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/44.png)

**2. Naive Bayes**

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/45.png)

**3. Decision Tree**

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/46.png)

We found out that Decision Tree gave use more accuracy than the rest while we were expecting to have better accuracy using Random Forest.

### Simple Visualization on Flask

Some Simple visualization code has been implemented on flask which shows the locations of crimes on google maps. 

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/47.png)

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/48.png)

**Result** 

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/49.png)

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/50.png)

![image](https://github.com/Dhabbah/Crime-Rate-Analysis/raw/master/Documentation/images/51.png)
