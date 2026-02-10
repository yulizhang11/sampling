# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey

2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.

3.	Write a 5-10 question survey to address your chosen scenario below.


##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type

2. Sample size

3. Target population

4. Sampling frame

5. Survey mode(s) 

6. Timeline

7. Response rate

8. Weights

9. Data processing

10. Cleaning, imputation, etc

11. Sources of error

12. Limitations, known biases, etc

13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `#2`

Describe the purpose of your survey:
```
The purpose of our survey is to understand voter sentiment about our party and our party leader. We would like to understand the demands of voters will help us refine our party platform and win the next election. 
```

Describe your target population, sampling frame, sampling units, and observational units:
```
target population: all eligible electors living in Canada 
sampling frame: list of electors from Elections Canada which provides us with name and address of the elector
sampling units: electors 
overall sampling strategy: 
multistage sampling 
The first stage of our sampling will to stratify our electors based on provinces. The number of electors chosen from each provinces will depend on the proportion of electors in that province hence more electors will be contacted from provinces with larger number of electors. 
The second stage will be a random selection of 2000 electors total from all provinces. We will mail and text message them a link to complete our survey online. We understand that not everyone will response and the responses will not be truly random (example, older people are more likely to repond than younger people). We would like to reach 1000 electors so this is a quota sampling. We will also adjust the weight of our survey responses to percentage of voting population from previous elections to more accurately reflect true election outcome. 
```

Your 5-10 question survey:
```
1. What is your gender?
Male 
Female 
Please specify: _____
Prefer not to say 

2. What is your age?
18 to 34
35 to 54 
55 plus 
Prefer not to say 

3. Will you vote in the next federal election one month away?
Yes
No 

4. Which election issue are you most concern about?
Cost of living
Climate Change  
Health care 
Housing 
Immigration 
Other: _____

5. Do you agree/disagree with our party's approach to this issue (Q4)?
Agree
Disagree
Other: ______

6. Would you vote for our party leader to be the next Prime Minister?
Yes 
No 
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type

- stratified design employing probability sampling
- The stratification is done at the province/census metropolitan area (CMA) level.
- multistage because after the stratified sampling there is a rejective sampling
rejective sampling: All respondents who are volunteers do a long interview. Those who are NOT volunteers are randomly divided into two groups. One group does a long interview, while the other group does a short interview.

2. Sample size
A field sample is The specific subset of individuals or households drawn from a sampling frame to be contacted during the "field period"

A field sample of approximatively 50,000 units was used. Among them, about 40,000 invitation letters to the electronic questionnaire were sent to selected households across Canada. A completion of 24,000 questionnaires was expected.

3. Target population

is all persons 15 years of age and older living in the ten provinces of Canada. It excludes full-time (residing for more than six months) residents of institutions.

4. Sampling frame

combines landline and cellular telephone numbers from the Census and various administrative sources with Statistics Canada's dwelling frame.
5. Survey mode(s) 

landline and cellular telephone numbers
electronic questionnaire

6. Timeline

2018-09-04 to 2018-12-28

7. Response rate

The overall response rate is 41.9%.

8. Weights

Furthermore, in order to adjust for the 'rejecting' of a proportion of respondents that are not volunteers, the person weight for respondents that are not 'rejected' and are not volunteers is multiplied by a factor. Finally, the weights were adjusted so that the weighted income distribution of GVP matched the 2017 CIS distribution by province
Estimates based on the survey data are also adjusted (by weighting) so that they are representative of the target population with regard to certain characteristics

9. Data processing

Processing used the Social Survey Processing Environment (SSPE) set of generalized processing steps and utilities. The survey also used the CATI data capture program which was used to edit the low of the questionnaire and identified out of range values.

10. Cleaning, imputation, etc

Edits were performed automatically and manually at various stages of processing at macro and micro levels.
Except in a few cases, all imputations were made using donor records selected through a score function. 

11. Sources of error
The results of the survey remain subject to both sampling and non-sampling error.
Sampling error: 
- estimates based on a sample will vary from sample to sample

Non-sampling error:
- incomplete coverage
- non-response 
- response errors
- processing errors 


12. Limitations, known biases, etc
Limitations introduced by coverage include : households without telephones, as well as households with telephone services not covered by the current frame, represent a part of the target population that was excluded from the surveyed population. Nonresponse also leads to bias 

Link to documentation and any additional sources used: 
- https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234 
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
