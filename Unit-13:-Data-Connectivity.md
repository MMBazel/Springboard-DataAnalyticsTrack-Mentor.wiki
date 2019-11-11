![](https://github.com/MMBazel/springboard-program/blob/master/0.jpg)

## Overview

Data Connectivity
Learning Objectives

In this unit, you’ll:

Develop the ability to explain the nuances of a database and how it relates to set theory
Write best practice queries in SQL 
Practice using SQL with real data to extract insights to be presented to an audience
Work to Be Submitted

In this unit, you’ll:

Work on an American Energy Market Regulator (AEMR) case study where you’ll develop an understanding of outage logs by querying a database 

Welcome to the data connectivity unit! While working through this section of the course, you’ll learn how to leverage Structured Query Language (SQL) to query relational database management systems. In other words, you use queries to understand the data contained in databases. Here’s one example. Let’s say you’re a data analyst assessing underperforming malls. You’d write a query to analyze daily foot traffic data stored in the malls’ databases. 

Please note that you’ll need to sign up for two new platforms while working on this unit — DataCamp and Next.Tech. You’ll use DataCamp to practice SQL syntax, while Next.Tech is the interactive platform you will use to complete this unit's case study. 
***

## Unit Plan : 


## Outcomes:



## Goal:



***

## Deliverables:






***


## Additional Resources Used:

### Tutorials:
> 1. [DataCamp: Customer Analytics & A/B Testing in Python](https://www.datacamp.com/courses/customer-analytics-ab-testing-in-python) - DONE


### Classes:
> 1. [Coursera: Understanding and Visualizing Data with Python]()


### Texts
> 1. [Statistics for Dummies]()

### Web Classes:
> 1. [Intro to Political Science Research Methods](https://www.mattblackwell.org/teaching/gov50/)


### Interesting Reads:
* Statistical Writing, Presentation & Communication
> * [STATISTICAL WRITING](https://stats.idre.ucla.edu/other/mult-pkg/seminars/statistical-writing/)



***


## 13.1 - Databases & Set Theory
Chances are that you’ve interacted with databases without even knowing it. Whenever you decide to rewatch the Office for the seventh time, you’re interacting with the Netflix database. Same goes for when you access your bank records. 

Relational Database Management Systems (RDBMS) are databases that capture relational data. As a data analyst, you’ll likely be expected to connect to RDBMS’ using SQL and Object Based Data Connectors (OBDCs), rather than working with a database administrator to extract the data. This subunit explores the different kinds of databases that exist and the basics of set theory, the latter of which is imperative to learn about to understand SQL.  

 

1Video: Data Connectivity
Watch video  
 Students typically spend 2 - 4 Minutes 




In this video, Chris introduces databases and Structured Query Language, or SQL, both of which you'll be learning a whole lot more about while working through the rest of this unit. 


2Video: What Is a Database?
 Students typically spend 5 - 15 Minutes 




Databases have been around for forever, right? Actually — databases started gaining traction in the 1970s while SQL didn’t appear on the scene until the 1980s. This resource takes a look at the history of databases and the creation of SQL. 

 


3Video: Databases (& Why We Don't Store Data in Lists)
 Students typically spend 30 Minutes - 1 Hour 

[https://www.youtube.com/playlist?list=PL1LIXLIF50uXWJ9alDSXClzNCMynac38g](https://www.youtube.com/playlist?list=PL1LIXLIF50uXWJ9alDSXClzNCMynac38g)


Please note that you only need to watch the first 23 minutes of this video. 

This resource examines the reasons why you’d choose to store data in a database rather than a list. Along the way, you’ll also be introduced to the basics of SQL. The video is broken up into the following sections: 

00:30 — Video Objectives
01:40 — The Purpose of Databases
04:30 — Problems with Storing Data in Lists
08:00 — Modification Issues and Lists
12:00 — Relational Databases
14:50 — Informational Themes and Tables 
17:56 — Intro to SQL
20:25 — Using the SELECT Statement to Combine Tables

4Article: Set Theory: the Method To Database Madness
Read article  
 Students typically spend 15 - 30 Minutes 
[https://medium.com/basecs/set-theory-the-method-to-database-madness-5ec4b4f05d79](https://medium.com/basecs/set-theory-the-method-to-database-madness-5ec4b4f05d79)



Curious to learn how set-based operations and relational databases relate to one another? Check out this resource! 

 


5Article: From Mathematics to SQL Server, a Fast Introduction to Set Theory
Read article  
 Students typically spend 15 - 30 Minutes 
[https://www.sqlshack.com/mathematics-sql-server-fast-introduction-set-theory/](https://www.sqlshack.com/mathematics-sql-server-fast-introduction-set-theory/)



This resource explores databases, set theory, and SQL and illustrates how all of these items connect and work together. 

***


## 13.2 - Foundational SQL
You’ve learned about databases and you’ve learned about set theory — but how do you connect the two? The answer: with a little help from a language called Structured Query Language (SQL). SQL is a language that uses operations like unions, intersects, and joins to communicate with a database so that you can analyze and interrogate large data reserves that you wouldn’t otherwise be able to access easily. This subunit explores key SQL commands like select statements, grouping statements, and more. 

 

1Video: What Is SQL?
 Students typically spend 5 - 10 Minutes 
[https://www.youtube.com/watch?v=27axs9dO7AE](https://www.youtube.com/watch?v=27axs9dO7AE)



Ready to take a closer look at Structured Query Language (SQL)? This resource explores the intricacies of SQL and how you’ll use it throughout your career as a data analyst. 

 


2Link: Sign Up for DataCamp
Open link  
 Students typically spend 5 - 10 Minutes 




Part of this unit includes resources from DataCamp. To get access to these resources please fill out this form. You'll receive access to DataCamp within 1 business day of filling out the form.


3Interactive Exercises: Introduction to SQL for Data Science
Open exercises  
 Students typically spend 4 - 8 Hours 
[https://www.datacamp.com/courses/intro-to-sql-for-data-science](https://www.datacamp.com/courses/intro-to-sql-for-data-science)



This resource will teach you introductory SQL; you’ll learn how to query tables, filter data, sort, group, and more. 


4Interactive Exercises: What is in the Database?
Open exercises  
 Students typically spend 1 - 2 Hours 
[https://www.datacamp.com/courses/sql-for-exploratory-data-analysis](https://www.datacamp.com/courses/sql-for-exploratory-data-analysis)



Please only complete Section 1 of this resource. 

The first section of this resource covers foundational SQL concepts like table sizes, count, foreign keys, and more. 


5Interactive Exercises: SQL Joins
Open exercises  
 Students typically spend 5 - 8 Hours 

[https://www.datacamp.com/courses/joining-data-in-postgresql](https://www.datacamp.com/courses/joining-data-in-postgresql)


Ready to learn how to join data using SQL? This resource will teach you how to combine two or three tables, combine tables using set theory, and how to create subqueries.
 ***


## 13.3 - Intermediate SQL
You now know how to retrieve data from a SQL database, but what if you need to filter data or do roll-up calculations? You use the commands laid out in this subunit, including SUM, AVERAGE, and MEDIAN. 

 

1Interactive Exercises: Intermediate SQL
Open exercises  
 Students typically spend 4 - 8 Hours 
[https://www.datacamp.com/courses/intermediate-sql](https://www.datacamp.com/courses/intermediate-sql)



Sections 1 and 2 of this resource include work relating to CASE and subqueries; while these topics were covered previously, we encourage you to work through these sections to get more practice with these fairly complex topics. After this refresher, you’ll move on to mastering complex SQL queries that you’ll use to answer a wide variety of data science questions. 

 


2Interactive Exercises: SQL for Exploratory Data Analysis
Open exercises  
 Students typically spend 3 - 6 Hours 
[https://www.datacamp.com/courses/sql-for-exploratory-data-analysis](https://www.datacamp.com/courses/sql-for-exploratory-data-analysis)



Please only complete Sections 2, 3, and 4 of this resource. 

In this intermediate SQL resource, you’ll explore numeric data types, learn how to use summary functions, find the mean and median, concatenate, aggregate, and so much more!

 


3Video: STDEV
 Students typically spend 10 - 30 Minutes 




Please note that this is a code-along video, which means you can watch the video and get hands-on practice at the same time! Get the dataset for this code-along video here. 

You can also use SQL to perform standard deviation, just like you can use it to find the sum, average, and median of a dataset. This tutorial will teach you all about SQL and standard deviation. 

 


4Link: SQL Performance Tuning  OPTIONAL 
Open link  
 Students typically spend 20 - 40 Minutes 

[https://mode.com/sql-tutorial/sql-performance-tuning](https://mode.com/sql-tutorial/sql-performance-tuning)


While this resource is optional, the information it contains can be useful to some real-world situations you might find yourself in during your career. In particular, this resource focuses on tips running the most optimized queries to avoid receiving messages about access based on query optimization. 

  ***


## 13.4 - SQL Case Studies
Ready to try your hand at using SQL to solve business problems? In this subunit, you'll find a case study that asks you to use everything you've learned about SQL to do just that!

1Interactive Exercises: Analyzing Business Data in SQL
Open exercises  
 Students typically spend 4 - 8 Hours 
[https://www.datacamp.com/courses/analyzing-business-data-in-sql](https://www.datacamp.com/courses/analyzing-business-data-in-sql)



2Video: Getting Started with Next.Tech
 Students typically spend 3 - 5 Minutes 




Ready to get started using Next.Tech? 

We’ve put together this video to demonstrate the steps you should follow in order to sign up and register for our Next.Tech content. You'll be prompted to sign up for Next.Tech in the resource immediately below; no stress though, it shouldn't take you more than a few minutes to get set up. 

Please note: When you register for Next.Tech, you'll be given life-time access to all of the Springboard exercises and content for this course. If you further choose to enable the Next.Tech 7-day trial, you will also have the opportunity to explore all of Next.Tech's other course offerings. After those 7 days are up, you might receive an email saying your free trial is expiring; however, remember that regardless of trial or no trial you'll still have unlimited access to all of the Springboard courses. Wanted to be clear about that! Cool? Cool. 


3Link: Sign Up for Next.Tech
Open link  
 Students typically spend 5 - 10 Minutes 




Now that you've watched the video about how to sign up for Next.Tech, it's time to do it for yourself. By clicking on this link, you'll be directed to the Springboard-Next.Tech sign-up page. Once you've signed up, you won't need to visit Next.Tech directly again — we'll provide the links to each exercise as you work through our curriculum.  


4Link: Introduction to the Next.Tech Platform
Open link  
 Students typically spend 5 - 10 Minutes 




Curious about the different areas of the Next.Tech platform? This slide deck will walk you through the various aspects of the platform, including where to find tasks and where to enter your code.


5PDF: AEMR Case Study Scenario (2 pages)
View PDF ( 1 MB )  
 Open in new tab
 Students typically spend 15 - 30 Minutes 




For this case study, you’ll be using your new SQL skills to analyze American Energy Market Regulator (AEMR) data. You’ll find the overview of this case study linked here. Good luck! 

 


6Link: AEMR Case Study: SQL Exercises
Open link  
 Students typically spend 2 - 4 Hours 




In this document, you'll find the steps you'll complete as you work through this case study. While this document does contain instructions, you'll also find specific instructions for each exercise within the SQL exercises themselves, which are housed on Next.Tech. 


7Project: AEMR Case Study: Create a Presentation
 Students typically spend 3 - 6 Hours

As we may have mentioned one or twice (understatement of the year) being able to present insights in a compelling way that inspires action is an essential part of being a successful data analyst. With that said, the next step in the AEMR case study is to create a slide deck that highlights the findings you identified while working on the SQL case study exercises. 

Please read through these instructions and check out this rubric before you begin. 

SUBMIT YOUR PROJECT
Paste URL(s) to your document(s):


https://drive.google.com/doc-id
 
 

Submit
You can submit multiple times.

8AEMR Case Study: Present Your Findings
After you create your slide deck, get ready to present your work to your mentor. To help you prepare, please read through these instructions. You should plan to spend the first half of your call with your mentor presenting your work, while the second half will be reserved for feedback. 

If you'd like to know how your mentor will be assessing your presentation, check out this rubric.  