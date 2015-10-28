## Intro  
The workshop follows best practices for developing a client based app with angular ~1.4.7 (latest) - that includes:  
* following angular mvvm architecture & best practices
* creating and attaching components (directives)
* understanding angular services 
* using 3rd party libs with angular
* using ui-router for navigation
* unit testing with karma, jasmine & angular mocks
(* optional) understanding gulp build system

## Environment Setup  
These should be installed:  
* Install NodeJS - http://nodejs.org/  
* make sure npm exists ```npm -v```  
* Gulpjs, Bower & Karma Runner: ```npm install -g gulp bower karma```
* Phantomjs (client testing): ```npm install phantomjs``` 

### Instructions for Windows if karma doesn't work
Install karma-cli globally: ```npm install -g karma-cli```  
Run karma from the root of the project with: ```karma start karma.conf.js```  

## Outline For The Workshop  
These are the steps:  
* step 1: Overview of Project Structure
* step 2: Overview of Angular Architecture - $apply $digest $watch cycle
* step 3: Overview of The final project + unit tests (branch **step-final**)
* step 4: Explain workflow: work with terminal, install dependencies
* step 5: 


### Bonus Sessions
These are extra bonus session when time permits:  
* step 1: walkthrough gulp.js eco-system
* step 2: walkthrough karma, karma plugins and karma workflow, angular-mocks
* step 3: end to end with protractor (short introduction TODO)