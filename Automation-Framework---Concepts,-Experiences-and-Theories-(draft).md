# Automation Framework
Concept, Experiences and Theory
## Abstract

## Background
### Basic Assumption
A basic assumption of automation test is: our scripts are the "correct business process" of the AUT. 
Usually, automation QA just kick off the scripts, any issues happen during the running will be analyzed, to find out whether there are bugs in them. 
From this process, we can see that automation test is finding differences between "correct business process" and the real AUT behaviors.
### Realities
Changes is absolute
Changes means DEV are trying to improve the software. If a software stop changing, it will be dead soon or is dead already.
Change can happen anywhere, all levels: UI, business logic, configuration data, environments. It happen quickly and most of time, nobody can assure which parts of software are affected. A small change may affect quick a lot places.
AUT will finally change to something else, sooner or later.
###  Adapt the changes quickly
Managers always want the automation scripts adapt the changes quickly, to give them confidence to release the new version; if automation can only do regression test, then it is low value.
## Existed Automation Framework
### Record & Playback
### Modularity
### Data driven
### Keyword Driven
### Model Based Testing
We cannot define what "Model Based Testing" right now. Different companies, organizations have different ideas and implementations on it.

## Behind the Trend
## Basic Components
### Action & Verification
Verification is a kind of Action
2 parts in every action: find object, act on it.

### Test Case
### Strategies of writing Test Cases
Go to a page, action on page, verify a page result (also action on page)
Then, what is “Go to a page”? They are series “action on page”
## Continuous Integration (CI)
Automation test always be regards as part of CI. But as we have known, a failed result does not always mean bug, it just means something changed. So it should not block the CI progress.
### Best Practice
Test Cases are divided according their stability: 
	The most stable test cases can be used in CI, they can be regards as kinds of unit test; 
	The not so stable or can detect some known issues test cases should run in separated environment(s),  the test results should be analyzed. 
	The developing or just finished developed test cases should run in another separated environment(s). The owner of these test cases should make them stable enough to test the system, rather than trouble the QA and DEV.
