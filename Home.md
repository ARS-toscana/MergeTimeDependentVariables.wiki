# MergeTimeDependentVariables


## Context

When conducting a study, variables are collected on a set of units of observation. Among such variables, <b>time-dependent variables</b>, or <b>TD variables</b>, are variables storing a state of the unit of observation whose value may change across time.  

A TD-variable dataset is a <b>TD-single-variable dataset</b> if it bears the values of a single variable, as follows

|person_id|start_date|end_date|value_of_address|
|----------|----------|----------|----------|
|P01|1|27|Berlin |
|P01|28|760|Rome|
|P02|1|356|Rome|
|P02|357|562|Paris|

and is a <b>TD-multi-variable dataset</b> if it bears the values of multiple variables, as follows

|person_id|start_date|end_date|value_of_address|value_of_date_last_vaccination|value_of_number_of_medicines|
|----------|----------|----------|----------|----------|----------|
|P01|1|15|Berlin|15Jan2012|4|
|P01|16|27|Berlin|23Oct2022|4|
|P01|28|720|Rome|23Oct2022|4|
|P01|721|760|Rome|23Oct2022|5|


More details on those concepts are available at [this link](https://github.com/ARS-toscana/GenerateMatchedDataset/wiki/Datasets-of-TD-variables). 

## Purpose

MergeTimeDependentVariables takes as input a set of TD-variable datasets, observed on overlapping sets of units of observations,and generates a new TD variable dataset that bears all the TD variables. Take an example. The first input is a TD-variable dataset of 3 variables: address (type categorical), date of last vaccination (type date), number of medicines taken (type integer); the variables are observed on one single unit of observation, P01, between day 1 and day 760, and are as follows

|person_id|start_date|end_date|value_of_address|value_of_date_last_vaccination|value_of_number_of_medicines|
|----------|----------|----------|----------|----------|----------|
|P01|1|15|Berlin|15Jan2012|4|
|P01|16|27|Berlin|23Oct2022|4|
|P01|28|720|Rome|23Oct2022|4|
|P01|721|760|Rome|23Oct2022|5|

The second is a TD-single-variable dataset where salary is observed (type float), on the same unit of observation and time span, and is as follows

|person_id|start_date|end_date|value_of_salary|
|----------|----------|----------|----------
|P01|1|370|2.5|                          
|P01|371|760|3.1| 


The merged dataset is then as follows

|person_id|start_date|end_date|value_of_address|value_of_date_last_vaccination|value_of_number_of_medicines|value_of_salary|
|----------|----------|----------|----------|----------|----------|----------|
|P01|1|15|Berlin|15Jan2012|4|2.5        |
|P01|16|27|Berlin|23Oct2022|4|2.5       |
|P01|28|370|Rome|23Oct2022|4|2.5        |
|P01|371|720|Rome|23Oct2022|4|3.1       |
|P01|721|760|Rome|23Oct2022|5|3.1       |

Note that the third record of the first dataset, that spanned between day 371 and day 760, resulted further split in two on day 720, when the value of the salary changed.

## Structure of input data

Input is a list of TD-variable datasets

... 

## Call to the function

```
output dataset <- MergeTimeDependentVariables(input_datasets = ...,
					      unit_of_observation = ...,
					      start_record_date = ...,
					      end_record_date = ...,
					      variables = ...,
                                              variables_missing = ...,
                                              name_start_output = ...,
                                              name_end_output = ...
					      )

```

## Arguments of the function

- **parameters c**

   - **dataset** 

##	Structure of output

...

##      Example 1

...
datasetA
```
person_id,startA,endA,var1,var2
P0001,1,223,1.1,X
P0001,224,421,1.3,X
```
datasetB
```
person_id,startB,endB,var3
P0001,1,12,14
P0001,13,250,15
```
```
output dataset <- MergeTimeDependentVariables(input_datasets = list(datasetA,datasetB),
					      unit_of_observation = c('person_id','person_id'),
					      start_record_date = c('startA','startB'),
					      end_record_date = c('endA','endB'),
					      variables = list(
                                                               list('var1','var2'),
                                                               list('var3')
                                                               ),
                                              variables_missing = c('var3' = 0),
                                              name_start_output = 'start_date',
                                              name_end_output = 'end_date'
					      )
```

```
person_id,start_date,end_date,var1,var2,var3 
P0001,1,12,1.1,X,14
P0001,13,223,1.1,X,15
P0001,224,250,1.3,X,15
P0001,250,421,1.3,X,0
```
...
##      Example 2

