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
> In this snippet, if the OR statement returns true, the NOT operator will negate it so that the overall expression returns false.

### Combi voorbeelden
> if ((x === 5 || y > 3 || z <= 10) && (loggedIn || userName === "Steve")) {
>   // run the code
> }
> Executes the code inside only if both OR statements return true

## Switch Statements
Sets a variable to a certain choice of value or print out a particular statement depending on a condition.    
Looks through several choices until they find a match then execute the block scope

> switch (expression) {
>   case choice1:
>     // run this code
>     break;

>   case choice2:
>     // run this code instead
>     break;

>   // include as many cases as you like

>   default:
>     // actually, just run this code
>     break;
> }






