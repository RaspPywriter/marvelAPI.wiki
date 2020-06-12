Javascript is used in the project to parse the response from Marvel.

This line converts a json object to a javascript object
var jsonResponse = JSON.parse(data);

Results is the name of the nested json object returned from the Marvel API. This object looks like this:

var description = results[0].description;
console.log(results[0].description);


Accessing JSON objects
