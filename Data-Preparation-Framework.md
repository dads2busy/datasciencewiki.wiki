![](images/screen_shot_2015-09-08_at_10.43.29_am.png?600|)

#Data Profiling – Quality
=== Does the data correctly represent the real-world construct to which it refers? ===

###Completeness – percentage of elements properly populated
e.g. testing for NULLs and empty strings where not appropriate
###Value Validity – percentage of elements whose attributes possess meaningful values
e.g. a comparison constraint like {male; female}
or an interval constraint like age = [0,110]
###Consistency – a measure of the degree to which two or more data attributes satisfy a well-defined dependency constraint – relationship validation
e.g. zip-code – state consistency
gender – pregnancy consistency
###Uniqueness – the number of unique values taken by an attribute, or a combination of attributes in a dataset
e.g. frequency distribution of an element
note. The more homogeneous the data values of an element, the less useful the element is for analysis purposes.
###Duplication – a measure of the degree of replication of distinct observations per observation unit type
e.g. greater than 1 registration per student per official reporting period
note. Duplication can occur as a result of choice of level of aggregation; for example, aggregating to a single student registration per academic year when registration information is actually collected multiple times per academic year.

####Data Quality Example - Consistency
#####The Degree to Which Two or More Attributes Satisfy a Dependency Constraint

* Simple example

  * Unordered List ItemLocation disagreements like zip and state

* More complex example
  * Consistency with locally derived “truth”
  * VDOE Student Record, no definitive list of student demographics (actually very common)
  * Truth must be derived from multiple observations
    * Student Record has multiple observations per school year
    * Query here shows disagreement on gender for some of the observations when Student Record is matched to itself 


    select count(distinct a.internal_id)
    from vdoe.student_record a
    join vdoe.student_record b
    on a.internal_id = b.internal_id
    and a.gender <> b.gender


* 16,310 / 2,346,058 individuals have more than one value for gender
* Truth becomes probabilistic and/or time-based

# Data Profiling – Structure
=== Is the data appropriately structured for purposes of analysis? ===
###Missing Variables – values in column headers instead of variable names
e.g. value-ranges being used as column headers (0-9|10-19|20-29|…)
###Combined Variables – more than one variable represented in a attribute (column) value
e.g. an attribute combining gender and age (m25, f32,...)
###Multiple Observation Directions – variables in both columns and rows
e.g. a dataset with an element(column) for each day of the month (horizontal) and an element(column) for 'month' (vertical)
note. the messiest and can be dealt with multiple ways according to the needs of the specific analysis
###Combined Observation Unit Types – more than one observation unit type per table
e.g. a table containing both individual demographic data and a periodic measurement like weekly attendance where demographic data and weekly attendance are separate observational units and need to be in separate datasets.
###Divided Observation Unit Type – an observation unit type is split among multiple tables
e.g. individual demographic information split among several datasets; for example, separate tables for gender, ethnicity, and surname.

#Structure Example – Divided Type
####An observation unit type is split among multiple tables

###NC Student Data – Demographics Recorded in Multiple Tables
{{:sys:screen_shot_2015-09-08_at_11.16.12_am.png?nolink&100 |}}
  * Actual 2011 data from different tables linked via unique ID
  * Many more tables with apparently separately collected demographics
  * Derivation of Demographic Truth is now Probabilistic



# Data Profiling – Metadata
#### Are datasets, observation units, and their attributes consistently named,
sufficiently described, and appropriately formatted for combination with other datasets?

###Observation Unit Definition – Datasets (tables) without definition and/or non-meaningful/confusing naming
note. Many times it is necessary to first generate a dataset that represents only a single observational unit type before creating a definition
###Observation Unit Attributes Definition - Attributes (columns) without definition and/or non-meaningful/confusing naming
note. It is sometimes necessary to separate multiple variables represented in a single attribute (column) before creating definitions
###Semantic Confusion - Attributes with the same name but different definitions
e.g. an attribute named “Grade” can refer to both a 'score' for a test/class or the 'level/year' of schooling
###Multiple Attribute Names - Attributes with different names but the same definition
e.g. attributes name “Grade” and “Year” both referring to 'level/year' of schooling
###Inconsistent Attribute Formats – Attributes of the same type that are formatted differently
e.g. most commonly an issue when dealing with dates and times

#Data Preparation
####The Data Preparation Phase includes the activities necessary to “fix” the issues of Quality, Structure, and Metadata discovered during Data Profiling – activities can include:

###Cleansing
####Missing Values
####Date Formats
####Nominal => numeric
####Outliers
####Inconsistent Data
####De-duplication
###Transformation
####Aggregation
####Normalization
####Smoothing
####Feature Construction
###Restructuring

# Data Linkage
![](images/screen_shot_2015-09-08_at_11.26.24_am.png?nolink&100 |)
## Ontology Selection & Alignment
####Dealing with Semantic Heterogeneity - differences in meaning, interpretation, or intended use of data
![](images/screen_shot_2015-09-08_at_11.26.33_am.png?nolink&100 |)
## Entity Resolution
####Ensuring linkage between differently sourced data is accurate (enough)
####Dealing with Regulatory Heterogeneity impediments to linkage ( e.g. FERPA, HIPAA, State Laws, Local Interpretations)

# Data Exploration
![](images/:screen_shot_2015-09-08_at_11.30.44_am.png?nolink&300 |)
  * Descriptive summaries of the data
  * Visualizations of the data
  * Searching for patterns and/or inconsistencies in the data
  * Used to indicate need for additional data preparation activities

# Fitness for Use
  * Fitness of the data to the model (not model to the problem)
  * Modeling is a function of the research question (use)
  * Fitness is a function of the model, data quality needs of the model, and data coverage (representativeness) needs of the model
  * Descriptive models versus process models
  * Using multiple data sources, fitness will need to assess Linking – across data sources 
  * Assess information quality in the results
  * Accuracy and precision