Following is the list of all the reports provided - 

[1. List of lactating mothers with knowledge about breastfeeding practices](https://github.com/OpenCHS/CHETNA-SNEHA/wiki/Metabase-Report#list-of-lactating-mothers-with-knowledge-about-breastfeeding-practices)

[2. Child Immunisation Completed List](https://github.com/OpenCHS/CHETNA-SNEHA/wiki/Metabase-Report#child-immunisation-completed-list)

[3. Child Immunisation Due List](https://github.com/OpenCHS/CHETNA-SNEHA/wiki/Metabase-Report#child-immunisation-due-list)

[4. Line list of children with nutritional status](https://github.com/OpenCHS/CHETNA-SNEHA/wiki/Metabase-Report#line-list-of-children-with-nutritional-status)

[5. List of children and Immunisation Status](https://github.com/OpenCHS/CHETNA-SNEHA/wiki/Metabase-Report#list-of-children-and-immunisation-status)

[6. List of Pregnant Woman](https://github.com/OpenCHS/CHETNA-SNEHA/wiki/Metabase-Report#list-of-pregnant-woman)

[7. Table for Mamta Card available area wise](https://github.com/OpenCHS/CHETNA-SNEHA/wiki/Metabase-Report#table-for-mamta-card-available-area-wise)

## List of lactating mothers with knowledge about breastfeeding practices

**Purpose of the report:** 

The report is for looking at the trend of breastfeeding practices followed by mothers in the program.

**Title of Report in Metabase**: 

[List of lactating mothers with knowledge about breastfeeding practices](https://reporting.openchs.org/question/503)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Area|Name of the Area of the woman|
|Name of Lactating Mother|Name of Mother of the child (That will show only if the name of the mother is filled in the enrolment form)|
|Age of Mother|Age of Mother (That will show only if the name of the mother is filled in the enrolment form)|
|Name of Child|Name of child|
|Age of Child|Age of child (in Months)|
|Gender of Child|Male/Female Child|
|Place of delivery|Place of delivery from Enrolment/Baseline form|
|Birth Weight|Birth weight of the child (from Enrolment/Baseline form)|
|What should be given to the child soon after birth|Answer of this question from Enrolment/Baseline form|
|What did you give to the child at birth|Answer of this question from Enrolment/Baseline form|
|For how long child should be breastfed exclusively|Answer of this question from Enrolment/Baseline form|
|Till what age child has breastfed exclusively|Answer of this question from Enrolment/Baseline form or Monthly Monitoring whatever is latest|
|At what age child should be given complementary food|Answer of this question from Enrolment/Baseline form|
|When did you start giving complimentary food to the child|Answer of this question from Enrolment/Baseline form or Monthly Monitoring whatever is latest|

**Filters:** 

No filters.

**Logic for data:** 

List of all the lactating mothers with the child/children that are there in the program. The list does not have the information of lactating mothers that are exited or voided from the program. If the information of the mother is not filled in the enrolment form then the column of the mother's name will be empty.

## Child Immunisation Completed List

**Purpose of the report:** 

This report is to keep track of what all vaccinations children are getting in the program.

**Title of Report in Metabase**: 

[Child Immunisation Completed List](https://reporting.openchs.org/question/507)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Name of child| Name of all the children currently in the program|
|Birth Date| Date of birth of that child|
|Age|Age of child|
|Gender|Gender of child|
|Mother's Name|Name of the mother of that child|
|Area|Area of Intervention from where the child belongs to|
|Vaccinations|Name of Vaccines that are given to the children|
|Completion Date|Date on which the vaccine is given to the child|

**Filters:** 

No filter.

**Logic for data:** 

In this, we will have the list of all the vaccinations given to all the children in the program. 

## Child Immunisation Due List

**Purpose of the report:** 

This report will be used to get all the children due to the vaccination with the name of vaccination and status of vaccination i.e. Due or Overdue.

**Title of Report in Metabase**:

[Child Immunisation Due List](https://reporting.openchs.org/question/508) 

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Name of Child|Child's Name|
|Date of Birth|Date of Birth of the child|
|Age|Age of child in Years and Months|
|Area|Intervention Area from where the child belongs to|
|Mother's Name|Name of the mother of child|
|Gender|Gender of Child|
|Vaccinations|Name of vaccinations Due|
|Status|Due/Overdue|

**Filters:** 

No Filter

**Logic for data:** 

This list is all the due vaccinations will be shown as per the current date (currently in the program) and the status of the vaccine whether it is due/Overdue/Critical.

## Line list of children with nutritional status.

**Purpose of the report:** 

This report is to keep track of the status of all the children till the age of 2 years in the program 

**Title of Report in Metabase**: 

[Line List of Children with Nutritional Status](https://reporting.openchs.org/question/504)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|S. No|Running Number|
|Date of Visit|Date of visit for child|
|Name of Visit|Baseline/Monthly Monitoring|
|Name of Child|Name of the child|
|Birth Date|Date of birth of child|
|Age|Age of child|
|Gender|Gender of Chilf|
|Mother/Caretaker Name|Name of Mother or Caretaker of child|
|Village/Area|Intervention from where the child belongs to|
|Birth Weight|Birth weight of child|
|Weight|Current weight of the child at the time of visit|
|WAZ|Weight for Age score of the child|
|Nutritional Status|Underweight/ Moderately Underweight/Normal|
|Morbidity|Any Morbidity recoded in Monthly Monitoring visit|
|Did child attend any SNEHA activities?|Answer to this question from Monthly Monitoring form|
|If Yes, Which Activity?|Answer to this question from Monthly Monitoring form|

**Filters:** 

Start Date and End Date: The visits will filter between the start and end date.
Status: Nutritional status of the child
Area: Intervention Areas

**Logic for data:** 

Fetch all the visits between the start and end date for all the children in the program. Exited and voided children will not be there in the list.

## List of children and Immunisation Status

**Purpose of the report:** 

The purpose of this report is to make sure that every child in the program is getting the proper and timely immunisation.

**Title of Report in Metabase**: 

[List of children and immunization Status](https://reporting.openchs.org/question/506)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|S. No.|Serial number|
|Area|Name of Intervention Area|
|Name of Child|Child's Name|
|Sex|Gender of Child|
|Date of Birth|Date of Birth of Child|
|Getting Immunization|YES/NO whether the child is getting immunized from latest Monthly monitoring Visit|

**Filters:** 

No Filters

**Logic for data:** 

The list of all the children in the program and their immunisation status based on the question "Is child getting immunisation?" from Monthly monitoring visit.

## List of Pregnant Woman

**Purpose of the report:** 

This list has all the pregnant women currently enrolled in the pregnancy program and their weight trends during the pregnancy.

**Title of Report in Metabase**: 

[List of pregnant woman](https://reporting.openchs.org/question/502)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Age|Age of pregnant woman|
|Name of Woman|Name of pregnant woman|
|Area|Intervention Area of pregnant woman|
|Last Menstrual Period|LMP of PW|
|Estimated Date of Delivery|EDD of PW|
|Number of times got pregnant|Gravida of PW from Baseline form|
|Month in which pregnancy was registered|Answer of this question From Baseline form|
|Number of ANC|How many ANC checkups she received from latest Monthly monitoring|
|Number of IFA tablets|From latest Monthly monitoring visit|
|Entitlement of Government Services|Answer of this question "YES/NO" from baseline or Monthly monitoring (whichever is latest)|
|Weight 1st|Weight of Woman in 1st month|
|Weight 2nd|Weight of Woman in 2nd month|
|Weight 3rd|Weight of Woman in 3rd month|
|Weight 4th|Weight of Woman in 4th month|
|Weight 5th|Weight of Woman in 5th month|
|Weight 6th|Weight of Woman in 6th month|
|Weight 7th|Weight of Woman in 7th month|
|Weight 8th|Weight of Woman in 8th month|
|Weight 9th|Weight of Woman in 9th month|

**Filters:** 

No Filters.

**Logic for data:** 

The list shows all the pregnant women currently enrolled in the pregnancy program. 

## Table for Mamta Card available area wise

**Purpose of the report:** 

The purpose is to check how many women have Mamta card in the Area for pregnant women.

**Title of Report in Metabase**: 

 [ Table for Mamta card available area wise](https://reporting.openchs.org/question/505)

**Columns (along with logic for columns except for the basic ones)**: 

|Column|Description|
|:--------|-----|
|Name of Area|Intervention Areas|
|Number of Available Mamta Cards|Count how many pregnancies have Mamta cards|
|Number of Missing Mamta Cards|Count how many pregnancies do not have Mamta cards|

**Filters:** 

No filters.

**Logic for data:** 

From pregnancy, program count how many women have Mamta card with them.