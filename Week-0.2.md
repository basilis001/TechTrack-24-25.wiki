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

**Client side**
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


## Thinking like a programmer
To think like a programmer means to know how to apply the syntax to solve problems. This requires a mixture of **hard work**, **experience** with the programming syntax, and **practice** — plus a bit of **_creativity_**. The more you code, the better you'll get at it.

1) looking at descriptions of what your program needs to do 2) what code features are needed to achieve those things 3)how to make them work together.


# Variabele 
Naam van container voor een waarde    
In de taal hebben we het altijd over "de waarde" van een variabele    

**Containers types**    
**let**; (container en)waarde is (later) aanpasbaar    
**const**; (container)waarde niet aanpasbaar    
**var**; oud en error prone    
    
**Initialiseren**    
lower camel case, intitutive, case sensitive, no syntax vocab    
container aanmaken: let naamVariabele;     
    
**Declareren**    
waarde aangeven: naamVariabele = waarde;    

kort: let/const naamVariabele = waarde;    

## **Constante**
Een constante moet gelijk geïnitialiseerd worden als deze gedeclareerd is    
const naamVariabele = waarde;    

Binnenkant van de initialisering kan geupdate worden, onttrokken worden en bijgevuld worden.    
_**De verwijzing(waarde) blijft altijd hetzelfde**_    

Gebruik altijd const tenzij het niet kan. Pak dan let.(waarde moer veranderd worden)    


## **Variable (value) types**    
Waardes in de containers    
Typeof - Operator to get data type    

* **Numbers **    
> * integer 
> * decimal
> * floats

* **Booleans**
> * test a condition
> * true/false, operators

* **Strings**
> * text
> * inside ""/''/

* **Arrays**
> One object with [multiple values]    
> Acces them: naamVariabele[locatie obv indexwaarde];
> indexed: 0

* **Objects**
> Block code that models a real object. It's information/data is stored inside    
> Retrieve data: naamVariabele.propertieName    

vb:
let dog = { name: "Spot", breed: "Dalmatian" };    

### **methods**
-functions stored inside objects

### **properties**
-basically variables stored inside objects

# Functions
* reusable block code
* keyword: function
* te herkenen aan curly brackets

### **Functies maken**
function nameFunction() {    
 code function};    

### **Functies aanroepen**
nameFunction()


# Operators
* **Arithmetic**
> + toevoegen    
> - onttrekken
> * vermenigvuldig 
> / verdelen
>  
* **Compound assignment lalala**
> =

* **Comparison**
> === helemaal gelijk
> !== niet gelijk
> < kleiner dan
> > groter dan


# Strings
represent text    
inside ' ' / " "     
line break code: /n        

**join strings together** 
with +
les readable option

### **template literals**
respects line breaks in source code    

**embed var or expression in them**    
inside ${ }    
const name = "Chris";    
const greeting = `Hello, ${name}`;    
console.log(greeting); // "Hello, Chris"    

**join strings together**     
inside ` `     
const one = "Hello, ";    
const two = "how are you?";    
const joined = `${one}${two}`;    
console.log(joined); // "Hello, how are you?"    
readable    

### Conditionals
runs code selectively depending on it's condition    
true/ false    


## String Methods
**length property**
naamVariabele.length;  - find the length of a string 

**Get specific string character**
naamVariabele[indexlocatie]

**Get end of string**
length-1 methode
naamVariabele[indexlocatie-1]

**Does string contain substring**
includes() - one parameter use with conditional if statement; 
returns true/false statement

**does string start or begin with substring**
use with conditional statement methods
startsWith() 
endsWith()


**Find position**
indexOf() method - uses two parameter; substring and startindex(optional)
returns; index of first (from startingpoint if put in) occurrence or -1 if not found
object.indexOf(position+startpoint);

**Extract substring from string**
slice() methode - pass with startpoint and after endpoint(optional)
object.slice(startindex, endindex));

**Change Case**
toLowerCase()
toUpperCase()

**Update parts of string**
replace method 
returns a new string
initialise the string again (let) or update in new string (const)

### Convert
Number() - converts to a number is possible
String() - converts to a string
split() method - separate big raw data string into useful form string to array

# Arrays
* Like a list
* One object with [multiple values]
* You can acces and use values within to change the list or get other output
* w/o we'd have to store each value in a different variable

**Stored **
in between brackets and seperated by comma's [, , ,]
different values types
mix and match
multidimensional array - array inside an array

**Acces**
naamVariabele[indexlocatie]
naamVariabele[indexlocatiehoofd][indexlocatiesub]

**Modify**
naamVariabele[indexlocatie]=value

## **Array Methods**
onwhat.method(what)

Find index - indexOf() method

### Adding items
push() method - pushes them at the end --> returns: new length
unshift() method - adds them at start

### Remove items
pop() methode - removes last item; returns last item (want to store it in a new var?)
shift() methode - removes first item
splice() methode - removes with index, tell it where to remove and how many


### Loops
Allows you to keep running a block of code over and over until x condition is met

**for..of statement** - acces each item in an array to run script on --> returns values and modifies array

**map() method** - run a function on items in an array and return new array. Leaves original array as is
const arr = [1, 2, 3];
const doubled = arr.map(num => num * 2);
console.log(doubled); // Prints: [2, 4, 6]

**filter() methode** - run a function and create new array after conditional is met
function isLong(city) {
  return city.length > 8;
}
const cities = ["London", "Liverpool", "Totnes", "Edinburgh"];
const longer = cities.filter(isLong);
console.log(longer); // [ "Liverpool", "Edinburgh" ]
**join() method** - array to string, specify separators
**toString() method **array to string simpler but more limits than join, separated by comma





## Events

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

**for..of statement** - acces each item in an array to run script on --> returns values

map() method - run a function on items in an array and return new array 





# Maths
Js has a full set of math functions

Types of number
integer - volledig
floating point numbers - met decimalen

### Numbers 
value typed without qoutes
object

**useful methods**
toFixed() - round to a fixed number of decimal places; place amount inside haakjes
Number() - constructor to convert string type to number type (sometimes a number is stored in a string and you can't do maths with it). Place the variabel/objects that needs converting inside haakjes

### Operators

**Arithmetic**
+ toevoegen
- onttrekken
* vermenigvuldig 
/ verdelen
% modulo - geeft het overgebleven aantal van het integere aantal dat het in de ander past 
** exponent - vermenigvuldigt zich met zichzelf keer het exponente nummer

_Wiskundige regels moeten worden toegepast bij gebruik_

### Increment and decrement operators
Can only be put on a variable(the container) not a number
++ increase by 1
-- decrease by 1
if in front of variable it gives the increase immediately
if after it wil first give original value then value with increase

### Assignment Operators
assign value to a variable 
+= variabel plus waarde (x=x+nieuwewaarde; x=2, x+=6: x=2+6)
-= variabel min waarde
*= variabel vermenigvuldigt met waarde
/= variabel verdeeld over waarde

ARRAYS
acces them by location 
naamVariabele[locatie obv indexwaarde];
indexed: 0











