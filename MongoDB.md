When an object is a reference in a schema in mongoose, it needs "populate" method, otherwise, it just returns ID
Example: venture-cafe-backend

## How to pupulate after saving to MongoDB with Mongoose
```javascript
// return the created drink
return newRegisteredDrink
 .save()
 .then(newRegisteredDrink => newRegisteredDrink.populate('drinkType').execPopulate())
```