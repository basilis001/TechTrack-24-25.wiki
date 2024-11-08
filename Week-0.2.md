# What is JavaScript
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

JS reads from top to bottom in order, that means it's an interpreted code 

**Interpreted** code runs from top to bottom and returns results immediately 
It doesn't need to be transformed before the browser can read it

**Compiled code** is binary
it is transformed into another form before they are run by the computer

### Server- vs Client side

**Client side **
- run on the user's computer
- the page's client-side code is downloaded, then run and displayed by the browser.

**Server side**
- runs on the server
- its results are downloaded and displayed in the browser.
- PHP, Python, Ruby, ASP.NET

_JS can be both_

### Dynamic code
ability to update a code with new information and cirmustances 
**server side** --> new content pulled from database
**client side** --> new content inside browser (new html css etc)

## Adding JavaScript
**Internal**
 inside script tag of your HTML inside and at the bottom of the body tag


**External**
create a .js file
Add path/location inside the head tag at the end
<script type="module" src="script.js"></script>


# Thinking like a programmer
To think like a programmer means to know how to apply the syntax to solve problems. This requires a mixture of **hard work**, **experience** with the programming syntax, and **practice** — plus a bit of **_creativity_**. The more you code, the better you'll get at it.

1) looking at descriptions of what your program needs to do 2) what code features are needed to achieve those things 3)how to make them work together.


## Variabele 
naam container voor een waarde
In de taal hebben we het altijd over "de waarde" van een variabele

Containers types
**let**; (container en)waarde is (later) aanpasbaar
**const**; (container)waarde niet aanpasbaar
**var**; oud en error prone

**Initialiseren**
lower camel case, intitutive, case sensitive, no syntax vocab
container aanmaken: let naamVariabele; 

**Declareren**
waarde aangeven: naamVariabele = waarde;

kort: let/const naamVariabele = waarde;

**Constante**
Een constante moet gelijk geïnitialiseerd worden als deze gedeclareerd is
const naamVariabele = waarde;

Binnenkant van de initialisering kan geupdate worden, onttrokken worden en bijgevuld worden.
_**De verwijzing(waarde) blijft altijd hetzelfde**_

Gebruik altijd const tenzij het niet kan. Pak dan let.(waarde moer veranderd worden)


### **Variable (value) types**
Waardes in de containers

Typeof - Operator to get data type
**Numbers **
integer 
decimal
floats

**Booleans**
 test a condition
true/false, operators

**Strings**
 text

**Arrays**
te herkenen aan[ ]
One object with multiple values
acces them by location 
naamVariabele[locatie obv indexwaarde];
indexed: 0

**Objects**
Block code that models a real object. It's information/data is stored inside
Retrieve data: naamVariabele.propertieName

vb:
let dog = { name: "Spot", breed: "Dalmatian" };

**methods**
-functions stored inside objects

**properties**
-basically variables stored inside objects

## Functions
reusable block code
keyword: function
te herkenen aan curly brackets

**Functies maken**
function nameFunction() {
 code function};

**Functies aanroepen**
nameFunction()


### Operators
**Arithmetic**
+ toevoegen
- onttrekken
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





## Errors









