# Day 8 Summary

**1**. **QUIZ!!!** **:((((((** **Wrong** Questions:
* **(1)**. `cars = ['bmw','volvo','ford'] // return 'ford' `
- hard brackets and index (**start with 0!!!!!!!!!!!!**)
- so it's **cars[2]**

* **(2)**. Event on a button (lower case, name only please) ?
- **onclick!!!!!!!!!!**

```
 <button class="inputbox" 
                onclick="myfunction()"><i class="fa fa-search"></i></button>
        <input class="inputbox"id="myinput">
```


**2**. **Review:**
- **array**: type of container variable- have many elements
- **alert**: popup
- `< >` this is for **HTML **
- All functions must have these character directly after their name: `( )`
- **onclick**- when I click on it, it goes to script and try to find my function; does everything in the `{ }`
- class="input box" (CSS)
- margin-top & margin-bottom
- float: right
- input: it allows the user to type in to search
- id:"myinput" (name - gain control)

**3**. **Loop** (in the console):
- **for loop**: the most common type of loop; use when you already know how many times you want to loop through something.
and while loop
- **while loop**: simply run the same code over and over until the condition becomes false; use when we don’t know how many times we want to loop through a problem beforehand.
* **three parts**: (to explain: use a counter that will either increment or decrement until a condition is met. Once the condition is met, the loop will stop.)
- **1).** counter variable: named as `i` (i stands for iteration)
- **2).** number of times to loop (condition): `i<100`
- **3).** increment or decrement of the value of `i`

**4**. **Algorithm** - simply a **step by step method** of solving a problem (ex. go to the fridge to get a piece of bread and then put the bread on the meat)
- ex. **Google search** algorithm is worth billions of $USD

**5**. **Create** a little **simple algorithm** by myself!
- **step 1**: create some **data** (a series of properties with values within `{ }`; ) ex. here I have three objects
```
 data = [{pokemon: "bulbasur", type: "grass"}, {pokemon: "pikachu", type: "electric"}, 
                  {pokemon: "charmander", type: "fire"}];
```
- **step 2**: finds the **user input**: `myinput = document.getElementById("myinput");`
- **step 3**: then **loop** through all of my data;  `for (i=0; i<3; i++)` 
* doing a **comparison** between what the user has enter and my data every single time to check does the user enter equally to the current pokemon; so we have to use an **IF statement**

```
if (data[i]['pokemon'] == myinput.value.toLowerCase()) {
                  alert (data[i] ['type']);
```

**ps.** 
- `i=i+1` can also be written as **shortcut `i++`**
- there is a command called **break** : `break;` (breaks out of a loop if you don't want to keep searching)


***

**6**. for **better user experience**:
- Trigger a Button Click on **Enter**:
- [https://www.w3schools.com/howto/howto_js_trigger_button_enter.asp](https://www.w3schools.com/howto/howto_js_trigger_button_enter.asp)

- String to **LowerCase**: `.toLowerCase()`

***
## Daily Checks:
* back up my file in Github with some new changes
* Prepare for **quiz** and **wikis** :)