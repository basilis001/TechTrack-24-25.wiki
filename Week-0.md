# JavaScript
JS - scripting of progammeertaal voor complexe dynamische features on web pages


**Functional JS:**
Application Programming Interfaces (APIs) - Ready made sets of code building block that allow you to implent programms. het voorwerk is al gedaan

**Browser APIs**
built in to web browsers and can expose data
DOM API applying styles and manipulate html and css
Geolocation API retrieves geo info
Canvas +WebGL creat animated graphics

**third party API **
not default get code and info somewhere on the web
Twitter API display tweets real time etc
Google Maps API customs maps etc




## Interpreted vs Compiled code

JS reads from top to bottom in order
that means it's an interpreted code 

Interpreted code runs from top to bottom and returns results immediately 
Doesn't need to be transformed before the browser can read it

Compiled code is binary
it is transformed into another form before they are run by the computer

Server- vs Client side
client side 
- run on the user's computer
- the page's client-side code is downloaded, then run and displayed by the browser.

server side
- runs on the server
- its results are downloaded and displayed in the browser.
- PHP, Python, Ruby, ASP.NET

JS can be both

Dynamic code
ability to update a code with new information and cirmustances 
server side --> new content pulled from database
client side --> new content inside browser (new html css etc)

## Adding JavaScript
Internal
 inside script tag at the bottom of your HTML inside the body tag

External
create .js file
Add path/loaction Inside the head tag at the end
<script type="module" src="script.js"></script>


## Thinking like a programmer

## variabele 
let; later aanpasbaar
const; niet aanpasbaar de referentie naar is niet aanpasbaar
variable (value) types
numbers
booleans
strings
arrays - object with multi values

### Functions
function name function() {
 code fucntion};
reusable block code
keyword function
curly brackets

### Operators
**Arithmetic**
+ toevoegen
- ontrekken
* vermenigvuldig 
/ verdelen
 
**Compound assignment lalala**
=

**Comparison**
=== helemaal gelijk
!== niet gelijk
< kleiner dan
> groter dan


### Strings
represent text
' ' / " " 


**template literals**
join strings together 
embed var or expression in them
` ` 

### Conditionals
runs code selectively depending on it's condition
true/ false

### Events

Things that happen in the browser
catalyst for performing in reponse to
**event handlers (performers)**
blocks of code that run in response

**Event listeners (catalysts)**
observes events

addEventlistener(arguments: "event", block code:function)
guessSubmit.addEventListener("click", checkGuess);

### Loops
Allows you to keep running a block of code over and over until x condition is met

**for..of**
get each item in an array to run script on

### Objects
te herkenen aan .
 a collection of related functionality stored in a single grouping.

**methods**
-functions stored inside objects

**properties**
-basically variables stored inside objects

## Errors









