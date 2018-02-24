## Sprint goals:
 - [Complete]      Decide on development stack
 - [Not Finished]  Start on front-end interface of web-page
 - [Not Finished]  Add ability to import csv and xlsx documents
 - [Not Finished]  Add ability to convert document to an XML document
 - [Not Finished]  Add ability to tag given data
 - [Not Finished]  Add ability to import multiple questions


### [Story 1](https://github.com/SIU-CS/blue_dawn-production/issues/13):
 - As a user, I want a functional UI that is both easy to use and is familiar, so I can easily access the functionality of the program
 - Difficulty: Medium
 - Hours Required: 20
 - Acceptance Criteria
   - Must be able to host the site on an Apache web server
   - Must be compatible with Google Chrome, Mozilla Firefox, and IE-11+
   - Must give feedback for invalid actions on the site

### [Story 2](https://github.com/SIU-CS/blue_dawn-production/issues/3):
 -  As a researcher, I want to be able to import excel sheets and csv's. From these I want to be able to get multiple questions into the web application.
 - Difficulty: Medium-Large
 - Hours required: 24
 - Acceptance Criteria
   - Must be able to import ".csv"
   - Must be able to import ".xlxs"
   - Must be able to handle arbitrary number of questions
   - Must throw error on incorrect file formats

### [Story 3](https://github.com/SIU-CS/blue_dawn-production/issues/5):
 - Must finish Story 1, 2 first
 - As a researcher I want to be able to make custom tags for my data, so that I can classify my data-set.
 - Difficulty: Small
 - Hours required: 12
 - Acceptance Criteria
   - Throw error on creation of tags with the same name (case-sensitive)
   - Must be able to create an arbitrary number of tags
   - Must be able to remove created tags

### [Story 4](https://github.com/SIU-CS/blue_dawn-production/issues/6) ([also](https://github.com/SIU-CS/blue_dawn-production/issues/7)):
 - Must finish Story's 1, 2, and 3 first
 - As an analyst I want to be able to assign custom tags to my data-sets.
 - Difficulty: Medium
 - Hours required: 24
 - Acceptance Criteria
   - Must be able to put assigned tags into Association matrix
   - Must be able to add tags to a given piece of data
   - Must be able to remove tags from a given piece of data
   - Must be able to retrieve association matrix associated with the given data-set