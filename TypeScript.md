##### Parameter Property
https://stackoverflow.com/questions/48571592/private-parameters-in-typescript

Access modifier is mandatory to make a parameter in the constructor to be a property.



##### Return in forEach loop
Should not use return statement in forEach loop
```typescript
myList.forEach( v => { if (v.age>10) return 'older youth found'; });
```
use some instead
```typescript
if (myList.some(v=>v.age>10)) return 'older youth found';
```