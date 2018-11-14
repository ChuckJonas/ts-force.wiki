Unfortunately, there are instances where the standard rest API does not cut it for you needs. This might be because:

1. You need more transactional control over a series of operations
2. The end user does not have access to object/fields/operations you need to perform
3. This is a public endpoint and you need to enforce logic on the service side

However, we can call these custom endpoints using `ts-force` and often even use our generated classes with the request and response.

1. Login to your org and add a new apex class called `RestServiceTesting` :

```apex
@RestResource(urlMapping='/myservice')
global with sharing class RestServiceTesting {
    @HttpPost
     global static Account doPost(Account acc) {
        return acc;
    }
}
```

2. Add the following code to your `ts-force` project

```typescript
let acc = new Account({
    id: '123',
    contacts: [new Contact({
        firstName: 'john',
        lastName: 'doe'
    })],
    owner: new User({
        'email': 'example@gmai.com'
    })
});

const sfSob = acc.prepareFor('apex');
let data = (await new Rest().request.post<SObject>(
    '/services/apexrest/myservice',
    { acc: sfSob }
)).data;
const retAcc = Account.fromSFObject(data);
console.log(retAcc.id, retAcc.contacts.length);
```

Notice how...

1. We can call our endpoint by using `new Rest().request.post<SObject>`.  
2. We can use `acc.prepareFor('apex');` to map our `Account` object into the format that salesforce is expecting
3. `Account.fromSFObject(data)` to parse the response from salesforce back to our `Account` object

## Next [Error Handling](https://github.com/ChuckJonas/ts-force/wiki/Error-Handling)