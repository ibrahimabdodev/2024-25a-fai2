---
title: "Codebook Describing Variables"
author: "Ibrahim Abdo (231018), Maria Salop (230574), Radna Puriel (234908), Jason van Hamond (232567)"
date: "26/9/2024"
---

## Project Description
In this research project, we will search how chatbots effect the customer's attitudes and how it can benefit a company. This research will be performed through surveys for customers and multiple interviews with both customers and companies. 

## Study design and data processing
### 1. Study design
#### 1.1 Objectives
- Primary Objective: to examine what the relationship is between customer satisfaction and chatbot interaction and what specific benefits do they offer
to companies in terms of customer experience?
- Secondary Objectives:
1. How does a chatbot’s empathy and tone influence customer trust in handling sensitive inquiries?
2. How do customers’ experiences with chatbot effectiveness influence their overall satisfaction or dissatisfaction with
chatbot interactions?
3. Is there a relationship between the company expectations regarding the benefits of customer service chatbots and
the customer perceptions of their experiences?
4. What is the impact of perceived reliability of chatbot provided information on customer satisfaction?
#### 1.2 Hypotheses:
- Null Hypothesis: The implementation of chatbots has no impact on the overall customer satisfaction and benefits
on customer experience.
- Alternative Hypothesis: The right implementation of chatbots can improve the overall customer satisfaction and
benefits on customer experience.
### 2. Data Collection
- Survey Questionnaire: A structured questionnaire to measure customer trust, satisfaction, and chatbot quality.
- Interviews: Semi-structured interviews with customers and companies to gather more in-depth information about the research.
#### 2.2 Data Collection Procedure
Distribution: The survey will be distributed electronically, ensuring it is easily accessible on various devices, and a face to face interviews to collect the data easier and make the participant have the consent form signed by hand.
### 3. Data Processing
- Data Format: Ensuring that responses are collected in a digital format (e.g., CSV, PDF).
#### 3.2 Data Cleaning
- Handling Missing Data: Analyze patterns of missingness and decide on appropriate methods for imputation or removal of incomplete responses.
- Removing Duplicates: Ensure that each participant’s response is unique by checking for duplicate entries based on the Customer ID.
- Encoding: Ensure that any string variables will be encoded into usable values for Data Analysis.
- Standardization: Standardize variable names and ensure consistent formats across all data entries (e.g., date formats, numerical scales).
- Creating Derived Variables: If applicable, create new variables that capture interactions between original variables (e.g., overall customer experience score combining trust and satisfaction).
- Software Tool: Utilize software like Python 
## Data Collection and Cleaning
### Collection of the raw data
Description of how the data was collected; written out or a reference to other docs.
Data is collected through both quantitative and qualitative methods, depending on the sub-research questions. The quantitative methods contain online survey questions for customers to answer. The received answers from these research questions will be cleaned and analysed appropriately. The qualitative methods which will be used are two interviews. One interview will be done with people who have had a customer service interaction with a chatbot before. The other interview will be done with companies to find out their opinions on customer service chatbots. 

### Notes on the original (raw) data 
Not applicable.

### Creating the tidy datafile
At first the data is avaliable for download at the university GitHub pages which would require a permission to access, and then by searching for the repository(2024-25a-fai2-adsai-group-chatbot-2) and there the data folder that contains all the data will be avaliable for download by just hitting download the data will be saved as CSV type.
And you need to make sure that the data is not corrupted and ensure its complete for data integrity, the data will easily be discovered by using the programming language Python.

### Cleaning of the data
We will be handling the missing values by removing rows, filling in vlaues, and eliminating any duplicate rows to ensure data integrity, ensuring the consistency in data types(date formats, categorical values)and once the data is tidy it will be saved in CSV format for further analysis.
Short, high-level description of what the cleaning script does. [link to the readme document that describes the code in greater detail](https://github.com/BredaUniversityADSAI/2024-25a-fai2-adsai-group-chatbot-2/blob/main/DMP/README.TXT)

## Variables
the data is still not collected yet but here an estimated description of the data number of rows likely to be around (150) and the columns (6) the dataset comprises a total of 150 entries, which encompassa variety of variables relevent to our research (customer ID, data type, customer trust, customer satisfaction, chatbot quality).

## Description of the variables in the tiny_data.txt file
General description of the file including:
 - Dimensions of the dataset
 - Summary of the data
 - Variables present in the dataset


### Variables
#### Customer ID
- Name of the Variable: Customer ID
- What the Variable Represents: A unique identifier assigned to each customer for tracking purposes.
- How the Variable was Measured: Nominal (categorical identifier)
- Class of the Variable: String or Numeric (depending on the format)
- Unique Values/Levels of the Variable:
- Character Width: Typically 5 to 10 characters (can vary)
- Decimal Places: N/A
- Unit of Measurement: None (it is a nominal identifier)
- For Categorical Variables: N/A
- Schema Description: The IDs may follow a sequential format (e.g., CUST001, CUST002) or may include a prefix/suffix indicating customer type.

#### Customer Trust
- Name of the Variable: Customer Trust
- What the Variable Represents: A measure of the customer’s trust in the chatbot’s reliability and effectiveness.
- How the Variable was Measured: Ordinal scale (typically rated on a scale of 1 to 5 or 1 to 10)
- Class of the Variable: Numeric
- Unique Values/Levels of the Variable:
- Character Width: N/A
- Decimal Places: Typically 0 (whole numbers)
- Unit of Measurement: Ordinal (trust level)
- Schema Description: N/A

#### Customer Satisfaction
- Name of the Variable: Customer Satisfaction
- What the Variable Represents: A measure of the customer's overall satisfaction with their experience interacting with the chatbot.
- How the Variable was Measured: Ordinal scale (commonly rated on a scale of 1 to 5 or 1 to 10)
- Class of the Variable: Numeric
- Unique Values/Levels of the Variable:
- Character Width: N/A
- Decimal Places: Typically 0 (whole numbers)
- Unit of Measurement: Ordinal (satisfaction level)
- Schema Description: N/A

#### Chatbot Quality
- Name of the Variable: Chatbot Quality
- What the Variable Represents: An assessment of the quality of interactions with the chatbot, which may include responsiveness, accuracy, and overall performance.
- How the Variable was Measured: Ordinal scale (often rated on a scale of 1 to 5 or 1 to 10)
- Class of the Variable: Numeric
- Unique Values/Levels of the Variable:
- Character Width: N/A
- Decimal Places: Typically 0 (whole numbers)
- Unit of Measurement: Ordinal (quality level)
- Schema Description: N/A

#### Business ID
- Name of the Variable: BusinessID
- What the Variable Represents: A unique identifier assigned to each interviewed company.
- How the Variable was Measured: Nominal (categorical identifier)
- Class of the Variable: Numeric
- Unique Values/Levels of the Variable:
- Character Width: Typically 5 to 10 characters (can vary)
- Decimal Places: N/A
- Unit of Measurement: None (it is a nominal identifier)
- For Categorical Variables: N/A
- Schema Description: N/A

#### Expected Benefit
- Name of the variable: Expected Benefits
- What the variable represents: the specific benefits a business perceives from chatbot use.
- How the variable was measured: nominal
- Class of the variable: String
- Unique values/levels of the variable: Examples are shown next: "Cost Reduction", "Improved Efficiency", "Customer Satisfaction", etc.
- Unit of measurement: None
- Schema for entries: N/A