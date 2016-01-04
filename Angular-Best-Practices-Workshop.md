## Intro  
The workshop follows best practices for developing a client based app with angular ~1.4.7 (latest) - that includes:  
* following angular mvvm architecture & best practices
* creating and attaching components (directives)
* understanding angular services 
* using 3rd party libs with angular
* using ui-router for navigation  
* using ES5 standards 
* unit testing with karma, jasmine & angular mocks
(* optional) understanding gulp build system 
 
The best practices are based on [john papa's angular style guide](https://github.com/johnpapa/angular-styleguide)  

## Table Of Contents  
[Environment Setup](#environment-Setup)  
[Instructions for Windows if karma doesn't work](#instructions-for-Windows-if-karma-doesn't-work)  
[Outline For The Workshop](#outline-for-the-workshop)  
[step 1: Youtube Videos Controller](#step-1-youtube-videos-controller)  
[step 2: Youtube Media Directive](#step-2-youtube-media-directive)  
[step 3: Media Search Component](#step-3-media-search-component)  
[step 4: Services](#step-4-services)  
[step 5: Routing](#step-5-routing)  
[step 6: Routing with UI-Router](#step-6-routing-with-ui-router)  
[step 7: Advanced Directives With External Api](#step-7-advanced-stuff)  
[Bonus Sessions](#bonus-sessions)  

**Each challenge stepX branch, includes a README.md with the challenge's description to achieve.**

## Guide Helpers  
code may include helper comments in this format:  
```// ? => context might change due to js behavior"```  

## Environment Setup  
These should be installed:  
* Install NodeJS - http://nodejs.org/  
* make sure npm exists ```npm -v```  
* Gulpjs, Bower & Karma Runner: ```npm install -g gulp bower karma```
* Phantomjs (client testing): ```npm install phantomjs``` 

### Instructions for Windows if karma doesn't work
Install karma-cli globally: ```npm install -g karma-cli```  
Run karma from the root of the project with: ```karma start karma.conf.js```  or ```gulp test```
2 operations need to be changed at gulp/test.js:  
* update the "/karma.conf.js" to - "\\karma.conf.js"  
* update: __dirname.replace('\\gulp', '');  

## Outline For The Workshop  

These area the intro steps:  
* intro 1: Overview of Project Structure
* intro 2: Overview of The final project + unit tests (branch **step-final**)
* intro 3: Explain workflow: work with terminal, install dependencies
* intro 4: Explain file naming convention: .mdl/.module, .ctrl, .drv, .tpl, .x.spec  
* intro 5: Overview of Angular Architecture - $apply $digest $watch cycle  

### step 1: Youtube Videos Controller  
creating Youtube Videos Controller (controller as html syntax)  
Intro - best practice for controller (John papa)
define controller in html  
use data binding for displaying videos  
use ng-repeat (or displaying videos)  
use ng-class (for videos) 
use ng-src (for thumbs)  
use ng-click (add, queue buttons)  
use ng-module to create a component (youtube-videos)  
use of pipe filter in data binding {{}}  
practice one-time binding
(optional) - ng-hide  

COMMENTS:  
reduce bindings - and show examples  
**challenge**: branch step-1  
**solution**: branch step-1-solution

### step 2: Youtube Media Directive  
creating directive for a single youtube media  
Intro - best practice for directive (John papa)
using controllerAs  
using template in a directive  
using various scope properties (=, &)
creating directive for a media-list (group of youtube media)  
practice one-time binding

**challenge**: branch step-2  
**solution**: branch step-2-solution


### step 3: Media Search Component  
introducing ng-model
using ng-model-options - debounce
using ng-change  
using ng-submit  
using 3rd party - infinite scroll  
add loadMore function to Youtube Videos


**challenge**: branch step-3  
**solution**: branch step-3-solution


### step 4: Services
explain promise and relation to $http  
creating the youtube search service  
creating the YoutubeVideoInfo service  
using angular.extend  
adding constant as a developer key
adding 3rd local storage to search service  
Overview **google.api.loader** for an example of a "provider"  
explain "config" phase  


**challenge**: branch step-4  
**solution**: branch step-4-solution   

### step 5: Routing
adding drawer module (experiment with $watch)  
adding ngRoute
Introduce resolve (but don't use it for solution - will be used in ui-router)
adding youtube video - as a new route (TODO)

**challenge**: branch step-5  
**solution**: branch step-5-solution  


### step 6: Routing with UI-Router  
converting ng-route to **ui-router**  
Adding YoutubeVideo (module) for displaying an info page for a media
introduce resolve and use before displaying youtube.video  
adding ngSanitize service for binding html  
updating href to using sref  

**challenge**: branch step-6  
**solution**: branch step-6-solution  

### step 7: Advanced Stuff    
creating the youtube-player directive   
Making the youtube player work  
Create the YoutubePlayer module:  

* understand $q in **youtube.player.api.srv.js**  
* overview the youtube-player directive  
* understand scope.$apply in youtube-player directive  
* understand and write $watch in **player.resizer.directive.js**  
* practice bindToController in youtube.media.drv.js (if not done already)  
~~creating the youtube-player settings service~~  

(!) experiment with jasmine testing for youtube-player settings service  
(!) creating the player resizer


### Bonus Sessions
These are extra bonus session when time permits:  
* step 1: walkthrough gulp.js eco-system
* step 2: walkthrough karma, karma plugins and karma workflow, angular-mocks
* step 3: end to end with protractor (short introduction TODO)  
* step 4: debugging tests 