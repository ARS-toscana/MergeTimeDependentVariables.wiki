# MergeTimeDependentVariables


## Context
...

## Purpose

...

## Structure of input data

Input is a set of data tables that contain time-dependent variables. 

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

