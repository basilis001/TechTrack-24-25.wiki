# Conditional Statements
choices, results and outcomes

## if...else
most common conditional statement
We start with a choice, the result of that choice is the condition and the outcome is the code it runs.
We start with a choice, the result of said choice made is the code it runs the return it the outcome    
Condition uses comparison operators > returns true/false    
> if (condition) {    
>   /* code to run if condition is true */    
> } else {    
>   /* run some other code instead */    
> }    
Because the second block has no condition **_it wil always run_**     


### else..if
else if (condition)    
More outcome options on your if...else?   
Each extra choice requires an additional block
If you want an exhaust option end with else statement that will always run    
    
Any value that is not false, undefined, null, 0, NaN, or an empty string ('') actually returns true when tested as a conditional statement. Therefore the condition can also be for the value to just to exist.     Alles waar geen false + uitkomt is automatisch true wanneer deze getest wordt, met deze reden kan je de conditie meegeven dat een waarde alleen hoeft te bestaan. Een variabel hoeft dus alleen een waarde te hebben. Zolang een variabel een waarde heeft komt er true uit

> let shoppingDone = false;    
> let childsAllowance;    
> // We don't need to explicitly specify 'shoppingDone === true'    
> if (shoppingDone) {    
>   childsAllowance = 10;    
> } else {    
>   childsAllowance = 5;    
> }    
Notabene; het variabel heeft geen value van false(boolean) the hebben. Elke andere value voldoet.
    
### Nesten
if...else statement mag je ook in if...else statements(' block codes) gebruiken.    
Zo werkt elke statement onafhankelijk van elkaar (dit is goede herbruikbare code??)

## Operators
Testwaarde    
Alle operators kunnen gecombineerd worden 

### **Comparison**
=== and !== — test if one value is identical to, or not identical to, another.    
< and > — test if one value is less than or greater than another.    
<= and >= — test if one value is less than or equal to, or greater than or equal to, another. 

### **Logical**   
* && — AND; zorgt ervoor dat je meerdere condities aan een statement kan meegeven die allemaal hetzelfde resultaat moeten geven(true/false) wil de statement een true teruggeven
* || — OR; zorgt ervoor dat je meerdere condities aan een statement kan meegeven waarvan minstens een waar moet zijn zodat de conditie behaalt word (true)
* ! - NOT; tegenwerken van een expression    
    
> if (!(iceCreamVanOutside || houseStatus === "on fire")) {    
>   console.log("Probably should just stay in then.");    
> } else {    
>   console.log("You should leave the house quickly.");    
> }    
> In this snippet, if the OR statement returns true, the NOT operator will negate it so that the  overall expression returns false.

### Ternary
* ? - test and returns different values if it's true or false        
condition ? run this code : run this code instead;    
const greeting = isBirthday //condition   
  ? "Happy birthday Mrs. Smith — we hope you have a great day!" //value true run this   
  : "Good morning Mrs. Smith.";  //value false run this

**Example**       
const select = document.querySelector("select");    
const html = document.querySelector("html");    
document.body.style.padding = "10px";    
    
function update(bgColor, textColor) {    
  html.style.backgroundColor = bgColor;     
  html.style.color = textColor;     
}     
    
select.addEventListener("change", () =>      
  select.value === "black"  //conditie        
    ? update("black", "white")    //true doe dit   
    : update("white", "black"),  // false doe dit   
);     

### Combi voorbeelden
> if ((x === 5 || y > 3 || z <= 10) && (loggedIn || userName === "Steve")) {    
>   // run the code    
> }    
> Executes the code inside only if both OR statements return true

## Switch Statements
- Sets a variable to a certain choice of value or print out a particular statement depending on a condition.    
- Looks through several choices until they find a match then execute the block scope    
    
Keywords; switch, case, default

> switch (expression or value) {    
>   case choice1:    
>     // run this code if true    
>     break; als boven waar is stopt methode en gaat door naar code buiten block scope hier anders gaat ie door   
    
>   case choice2:    
>     // run this code instead    
>     break;    
    
>   // include as many cases as you like    
    
>   default: (optional)   
>     // actually, just run this code if no matches above were made     
>     break; (not necessary/mute because there is no code after default)   
> }    

**Example**    
> const select = document.querySelector("select");    
> const para = document.querySelector("p");    
>     

> select.addEventListener("change", setWeather);    


> function setWeather() {    
>   const choice = select.value;    

>   switch (choice) {    
>     case "sunny":    
>       para.textContent =    
>         "It is nice and sunny outside today. Wear shorts! Go to the beach, or the park, and get an ice cream.";    
>       break;    
>     case "rainy":    
>       para.textContent =
>         "Rain is falling outside; take a rain coat and an umbrella, and don't stay out for too long.";    
>       break;    
>     case "snowing":    
>       para.textContent =
>         "The snow is coming down — it is freezing! Best to stay in with a cup of hot chocolate, or go build a snowman.";    
>       break;    
>     case "overcast":    
>       para.textContent =
>         "It isn't raining, but the sky is grey and gloomy; it could turn any minute, so take a rain coat just in case.";    
>       break;    
>     default:    
>       para.textContent = "";    
>   }    
> }    

#Looping code
Used mostly on collection of items
* Array
* Set
* Map
       
* An initialiser — een start variabel met een waarde (die zal oplopen). Houdt bij hoe vaak de loop is geweest
* A condition — Geeft aan wanneer de loop moet stoppen. Deze test steeds momentwaarde tegen zijn aantal(stopwaarde)
* A final-expression — zorgt dat de startwaarde steeds dichterbij de stopwaarde komt (bv loopt af of op) na  elke loop iteratie totdat ie de conditie voorbij is en stopt.     
    
as with all loops — you must make sure that the initializer is incremented or, depending on the case, decremented, so the condition eventually becomes false. If not, the loop will go on forever,       
           
## for 
* standard loop
* doesn't need a collection    
for (initialiser; condition; final-expression) {    
  // code to run    
}     
     
**mijn woorden**
for (let i = 1; i < 10; i++) 


**mdn**
* An initializer — this is usually a variable set to a number, which is incremented to count the number of times the loop has run. It is also sometimes referred to as a counter variable.
* A condition — this defines when the loop should stop looping. This is generally an expression featuring a comparison operator, a test to see if the exit condition has been met.
* A final-expression — this is always evaluated (or run) each time the loop has gone through a full iteration. It usually serves to increment (or in some cases decrement) the counter variable, to bring it closer to the point where the condition is no longer true.
* Some curly braces that contain a block of code — this code will be run each time the loop iterates.

   
##for...of    
(const assignedVariabel of collectionVariabel ) {    
run this code;    
}    
  
Pak het eerste item in collectionVariabel. Stop deze in assignedVariable and then run the code between the curly braces {} on it doe hetzelfde met het volgende item in collectionVariabel tot je het einde van de collectie behaalt.  
Loop doet 
for (let i = 0; i < collectionVariabele.length; i++) {        
  console.log(cats[i]);    
}     
     
 

## filter() methode 
* often used with function expressions
* test if a conditional is met (and create new array with only the items that match)    
- run a function on items with a condition and create new array with items that met the conditional    

> function lCat(cat) {    
>   return cat.startsWith("L");     
> }    
>     
> const cats = ["Leopard", "Serval", "Jaguar", "Tiger", "Caracal", "Lion"];    
>     
> const filtered = cats.filter(lCat);    
>      
> console.log(filtered);     
> // [ "Leopard", "Lion" ]    

### function expression**
> const cats = ["Leopard", "Serval", "Jaguar", "Tiger", "Caracal", "Lion"];    
>      
> const filtered = cats.filter((cat) => cat.startsWith("L"));     
> console.log(filtered);      
> // [ "Leopard", "Lion" ]    
    
## map() method
* often used with function expressions
* runs a function on items in a collection and returns a new collection with new values. 
* Leaves original collection as is    
const arr = [1, 2, 3];    
const doubled = arr.map(num => num * 2);      
console.log(doubled); // Prints: [2, 4, 6]

***
    
     
_**Dit voorbeeld laat zien hoe je voor een goede textformat (lees:zin) zorgt als je door een collectie heen loopt **_

const cats = ["Pete", "Biggles", "Jasmine"];

let myFavoriteCats = "My cats are called ";

for (let i = 0; i < cats.length; i++) {
  if (i === cats.length - 1) {
    // We are at the end of the array
    myFavoriteCats += `and ${cats[i]}.`;
  } else {
    myFavoriteCats += `${cats[i]}, `;
  }
}

console.log(myFavoriteCats); // "My cats are called Pete, Biggles, and Jasmine."


### Exit loop with **_break_**
Gebruik break statement om een loop uit te komen
Als de conditie gevonden is in de collectie stopt de block scope

### Skipping with **_continue_**
- skips to the next iteration of the loop

## While
> initializer    
> while (condition) {     
>   // code to run    
      
>   final-expression     
> }     

- Initializer set before the loop otherwise you can't test it's condition 
- final expression is inside the loop after code 
- conditie binnen de haakjes
         
> const cats = ["Pete", "Biggles", "Jasmine"];         
           
> let myFavoriteCats = "My cats are called ";          
         
> let i = 0;         
          
> while (i < cats.length) {            
>   if (i === cats.length - 1) {         
>     myFavoriteCats += `and ${cats[i]}.`;          
>   } else {          
>     myFavoriteCats += `${cats[i]}, `;            
>   }          
           
>   i++;          
> }           
             
> console.log(myFavoriteCats); // "My cats are called Pete, Biggles, and Jasmine."           
        

##Do..while
initializer        
do {         
  // code to run           
        
  final-expression            
} while (condition)      
                  
1. - loop is always executed at least once.
2. - condition comes after the code
3. - while is outside loop
4. - do we need to run it again













