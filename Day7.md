# Day 7 Summary
Javascript - very popular language!! on a browser :)

**1**.**Javascript review** and something **new**!
- Javascript only works in a browser within a HTML file within the `<script>` tag (while most programming languages stand alone）
- Javascript is the programming language for the web!

***

- Lists of **data types**
**(a)**. string **(b)**.integer **(c)**. floating-point number **(d)**.array
```
name = "Phoenix"; // this is a string variable (quotation marks)
age = "13"; // this is a string also

my age =13;// this is an integer, whole number (negative numbers are also integers)
pi = 3.14/ this is a float, fractional number (can also be negative)

isOld=false; // Boolean data type

cars = ['bmw','ford','gmc'];//collection data type is called an array (container data type - multiple pieces of data in a single variable)
**each single can be accessed with hard brackets and numbers
alert (cars [0]); // this will return 'bmw'
```

- **math in javascript** follows the order of operations (**BEDMAS** stands for- brackets/exponents/division/multiplication/addition/subtraction)

* common math and **comparison operators**:
- (1)**>** greater than **<** is smaller than
- (2)**=** assigning a value to a variable
- (3)**==** checking the equality (only used in the IF statement)
- (4)**!=** not equal to if (x!= 25) {console. log ("ne")};
- (5) **/** (slash) division 

- Javascript works inside a browser! prove it using the **console** in Chrome. 
- string concatenation: adding strings together or a string and a number will concatenate them together

- ⭐︎ learned how to test conditions (IF statement) [normally programs run sequentially but this is a way to change the flow of my programs] 
- (A). I can have **as many** **_else if statements_** as required
```
x=5;
if (x > 0) { // primary condition
    console.log("greater");
} else if (x < 0) { // second condition if the first one isn't true
    console.log ("lesser");
} else { // any **other** circumstances 
    console.log ("0");
}
```

**2**. Introduction to an **array**:
- one variable with multiple parts (a length of three - three elements of the array)
```
students= ['seb', 'phoenix','andrew']
console.log(students[0])
seb
```

***


### 3. create a **user input search bar** (with a button)
* step **1**: `<input>` (no end tag)
- step **2**: `<input class="inputbox">`
- step **3**: **in CSS**
```
.inputbox{
    margin:20px;
    float:right;
} 
```
- step **4**: add _button_: `<button>submit</button>`
- step **5**: ` <button class="inputbox">submit</button>`
- step **6**: make it more beautiful!
```
.inputbox{
    margin-top:20px;
    margin-bottom:20px;
    float:right;
}
```
- step **7**: give the user input a name **`<id="myinput">`** so that I can assess my value of my input using code
- step **8**: **`onclick=""`**
- (a.) alert is built in the javascript but we can also create **our own function**!
- (b.) all code blocks have to go in curly brackets 

* My function **created process**:
```
function myfunction(){
          myinput = document.getElementById("myinput");
          alert(myinput.value);
          myinput.value = "";
      }
```
### LOGIC behind this `getElementByID`:
- (1)I asked the javascript to search for the document
- (2) .getElementById: all the function I can use with the document 
- (3) element means a specific tag find "myinput"
- (4) search the webpage the javascript called document
- (5) one of them is called getelementbyid 
- (6) go out and search the document that has the id and then it will be saved under "myinput"

- step **9**: for better **user experience**
`myinput.value="";` it **clears out** the input tag
- step **10**: replace the text "submit" with an **image** of 🔍 


***
## Daily Checks:
- prepare for the **quiz** and **wiki** for next class! :(
- look at the teacher's wiki!