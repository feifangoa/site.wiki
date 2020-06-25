# Day 9 Summary
- second last day :(

**1.** **quiz** time :( and **review**
**Wrong** question:
- Q: Objects are a data type enclosed in the following characters:
- A: **`{ }`** **!!!!!!!!!!**
- ex. 
```
data = [{pokemon: "bulbasur", type: "grass"}, {pokemon: "pikachu", type: "electric"}, 
                  {pokemon: "charmander", type: "fire"}];
```
- the entirety in the { } is an **object**!

**Review:**
- Names in the array are called an **element**.
- multiplication= asterix/ star (*)
- in a loop, the counter starts at 0
- computers only sees 0s and 1s - binary 
- data[0]['type'] name/ index/ property of the object 


***

**2.** **Linear search**
* **Linear search** - the most common algorism：
- scans one item at a time, without jumping to any item. (if the first element is what you're looking for (the target), stop. Otherwise, move to the next element.)
- the idea of the algorithm is to iterate across the array from left to right, searching for a specified element.
- **worst-case** scenario: we have to look through the entire array of `n` elements, either because the target element is the last element of the array or doesn't exist in the array at all.
- **best-case** scenario: the target element is the first element of the array, and so we can stop looking immediately after we start.
* **binary search** - a search algorithm that finds the position of a target value within a sorted array.

**3.** **Big data**
- **link**: [https://github.com/fanzeyi/pokemon.json/blob/master/pokedex.json](https://github.com/fanzeyi/pokemon.json/blob/master/pokedex.json)
* 1). select all and **copy and paste the raw data**;
* 2). add in **`data=`** at the very first beginning and save the file as `pokedex.json`
* 3). put it in the **`<head>`** `<script src="pokedex.json"></script>`
* 4). change the functionalities in the `<script> function myfunction() {`
```
 for (i=0; i<data.length; i++){
              if (data[i]['name'] ['english'].toLowerCase() == myinput.value.toLowerCase()) {
```
* 5). **Push data to page** (replace the alert)
- [https://www.w3schools.com/jsref/prop_html_innerhtml.asp](https://www.w3schools.com/jsref/prop_html_innerhtml.asp)
using code to access a specific tag in the body
```
mydiv.innerHTML = "<h1>" + data [i]['name']['english'] + "</h1><h3>" + data [i]['type'][0] + "</h3>"  
```
- `mydiv.innerHTML` - placing text in the inner HTML which is the empty div 

***
## Daily Checks:
* **back up & update my codes** in Github with lots of new changes on big data!!
* some **CSS** to do to make it more beautiful!
* Prepare for **wikis** :)
* ready for a **website show and tell** by the next class!