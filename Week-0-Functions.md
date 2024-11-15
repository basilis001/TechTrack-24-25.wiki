# Functions
- te herkennen aan ()

##Built-in
- We don't have to build and write them ourselves
- most of them are actually written in low-level C++
- some are part of browser's API
- methods and functions

## Functions vs Methods
- functions that are part of objects are methods

## Custom
- functions defined in your code
- coded/build inside code
- nesten; functies binnen functies

**Definieren**
function naamFunctie {    
code wat functie moet doen;   
}  

**Aanroepen**
naamFunctie()  

## Parameters
Sommigen functies hebben parameters nodig wanneer je ze aanroept      
Voeg je binnen (haakjes) gescheiden door ,komma's

_**(parameters) ==**_
- arguments
- properties
- attributten 

### Optionele parameters
Soms zijn de parameters voor een functie optioneel
- voor ingebouwde functies
- zonder parameter; basis gedrag al aangewezen in de browser 
- ander gedrag bij het wel toevoegen van parameter

join() - de optionele parameter is een separerend karakter anders gebruikt deze een komma

### Standaard parameters
Als je een functie schrijft kun je deze een standaard parameter toewijzen binnen de haakjes met een =

function nameFunctie(parameter=standaardParameter) {     
code functie;    
}      
    
naamFunctie(gegevenParameter);
naamFunctie();

## Anonieme Functies of Function Expressions
functies zonder naam          
Je ziet dit vaak als de parameter van een functie een andere functies nodig heeft     
Not Hoisted       

(function () {        
  functie(); 
    //of een andere code         
});        

### Voorbeeld
Je wilt code aanroepen als je gebruiker wat invult
- Je gebruikt addEventListener()
- deze verwacht tenminste (twee, parameters);
- ("event", aanTeRoepenFunctie)
          
> function logKey(event) {                        
>   console.log(`You pressed "${event.key}".`);               
> }     
>            
> textBox.addEventListener("keydown", logKey);            
          
         
_**Je kan logKey() ook definieren in een anonieme functie binnen addEventListener() **_    
> textBox.addEventListener("keydown", function (event) {            
>   console.log(`You pressed "${event.key}".`);            
> });             
     
## Arrow Functions
Wanneer je op deze manier een anonieme functie doorgeeft is er een betere en alternatievere vorm     
Maken je code korter en leesbaar
normaal - function(event) {
beter alternatief - (event) => {
        
_**Dat wordt**_     
> textBox.addEventListener("keydown", (event) => {         
>   console.log(`You pressed "${event.key}".`);         
> });          
         
_**Als je functie maar één parameter heeft zijn de (parameterevent) haakjes niet nodig**_      
> textBox.addEventListener("keydown", event => {           
>   console.log(`You pressed "${event.key}".`);            
> });              
     
     
_**Wanneer je functie maar een regel heeft welke een return statement is mag je ook het keyword **return** en {de krulhaakjes} achterwege laten en implicitly return the expression. **_ 
            
> const originals = [1, 2, 3];        
>          
> //normie       
> function doubleItem(item) {       
>   return item * 2;      
> }    
>       
> //arrow            
> const doubled = originals.map(item => item * 2);            
>             
> console.log(doubled); // [2, 4, 6]        
>  
                
### Rewrite        
> textBox.addEventListener("keydown", (event) =>        
>   console.log(`You pressed "${event.key}".`),       
> );       
In this case, the value of console.log(), which is undefined, is implicitly returned from the callback function.    
              
         









## map() method
* often used with function expressions
* runs a function on items in a collection and returns a new collection with new values. 
* Leaves original collection as is    
const arr = [1, 2, 3];    
const doubled = arr.map(num => num * 2);      
console.log(doubled); // Prints: [2, 4, 6]
