### Steps to install JSON Server Locally 
1. Install npm
   ```
   sudo apt install npm
   ```
2. Install json-server
  ```
   sudo npm install -g json-server
  ```
3. Create DB file with following content
 ```
/home/raj# touch db.json
/home/raj# vi db.json 
```

{
  "employees": [
    {
      "id": 1,
      "name": "Pankaj",
      "salary": "10000"
    },
    {
      "name": "David",
      "salary": "5000",
      "id": 2
    }
  ]
}

4. start JSON server with above DB file

```
json-server --watch db.json

```
5. By default this json server cannot be accessed by another machine within the LAN netwok,to enable that start json server with following command:
```
json-server db.json --host [Local LAN IP]
```

#### References:
* Basic Auth for JSON Server:  https://github.com/passport/express-3.x-http-basic-example/tree/master/db
* https://dzone.com/articles/basic-authentication-for-json-server
* https://www.journaldev.com/10660/json-server
* https://github.com/typicode/demo/blob/master/db.json
* https://www.codediesel.com/nodejs/how-to-create-a-mock-rest-api-for-testing-in-nodejs/
* https://www.mocky.io/
* https://github.com/julien-lafont/Mocky
* https://github.com/typicode/json-server

