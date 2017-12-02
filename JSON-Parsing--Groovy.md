JSON Parsing -Groovy

***

* Groovy comes with integrated support for converting between Groovy objects and JSON. 
* The classes dedicated to JSON serialisation and parsing are found in the groovy.json package.

### **JsonSlurper**
JsonSlurper is a class that parses JSON text 

```
import groovy.json.JsonSlurper;

def jsonSlurper = new JsonSlurper();
def object = jsonSlurper.parseText('{ "name": "Rajendra Prasad" }');
assert !(object .isEmpty())
assert object instanceof Map;
assert object.name == 'John Doe';
```