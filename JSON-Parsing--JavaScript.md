**JSON Parsing -JavaScript**

***
* When receiving data from a web server, the data is always a string.
* Parse the data with JSON.parse(), and the data becomes a JavaScript object

`var obj = JSON.parse('{ "name":"Rajendra", "age":16, "city":"Bangalore"}');`

now:
* obj.name="Rajendra";
* obj.age=16;
* obj.city="Bangalore";
