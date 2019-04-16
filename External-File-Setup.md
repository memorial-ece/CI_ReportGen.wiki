The project generates reports automatically from files stored outside of it to avoid potential leaks of confidential data. To see the directory setup, review the [brief overview file setup](https://github.com/memorial-ece/CI_ReportGen/wiki/How-it-Works:-a-Brief-Overview#file-setup). This page will focus more on how to set up each file and where to put them in the Grades directory.



# The Grade Files


## Naming Conventions

The grade files are Excel spreadsheets with specific naming conventions. The program will run a search for a file name containing "{Course #} {Assessment Type}," where the course number and assessment type have to be next to each other and the rest is arbitrary. For example, you can add other things to the file name indicating any quirks about it such as "MATH 1001 Grades - ENCV.xlsx" to indicate that the file contains civil grades. The only file naming requirements are:
- They must start with the course number
- The assessment type must be directly after the course number
- They must be Excel files (have .xlsx file extension)


## Where to Put Them

The files should be saved in their respective program directories to ensure that the program finds them. For example, ENGI 8640 is a course only taken in Process Engineering, therefore any assessments belonging to this course should be stored in the ENPR folder. In cases where that is not possible (i.e. the data is not separated), they can be put in one of these other directories:
- Core: A directory for courses that multiple programs take, such as MATH 1001
- Co-op: A directory specifically for co-op data
- ECE: A directory specifically for non-separated ECE data

In general, the program file search follows this priority:
- Program (i.e. ENCV, ENCM, etc.)
- Core
- Co-op
- ECE


## What to Put in Them

The column names in the files correspond to either **academic year and semester** (i.e. 201701) or **cohort** (i.e. 2022), depending on the data. A "cohort" is another way of saying a "graduating class." For example, when we talk about the 2022 cohort, we are talking about the graduating class of 2022.

In some cases, the [Unique Course Table](#the-unique-course-table) may need to be updated. For more information, follow that link.


### Academic Year and Semester Notation - Review
As a refresher on academic year and semester notation:
- The numbers are 6 digits (examples: 201701, 201602, 201803)
  - The first 4 numbers correspond to the start of the academic year, which is always noted by when the Fall semester started up.
  - The last 2 numbers correspond to the semester:
    - 01 means Fall
    - 02 means Winter
    - 03 means Spring

The notation can get tricky when dealing with the Winter and Spring semesters, and is easiest to explain with examples.
- 201701 is Fall 2017
- 201702 is Winter 2018
  - The year is one more than the academic year, which can be confusing, but that's because the academic year runs from a Fall semester to the next Fall semester
- 201702 is Spring 2018
  - Same reasoning as above
- 201801 is Fall 2018



# The Indicator Lookup Tables



# The Unique Course Table