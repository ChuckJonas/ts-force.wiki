A common scenario when working with `SObjects` is the need to query the same data from different starting points.  


### EXAMPLE

Say we have a function that takes a Contact and validates that some fields are set correctly:

```ts
function checkContactInfo(c: Contact){
    if(!c.phone){
        console.warn('MISSING PHONE');
    }
    
    if(!c.email){
        console.warn('MISSING EMAIL');
    }
    
    if(!c.mailingStreet || !c.mailingCity || !c.mailingState){
        console.warn('MISSING ADDRESS FIELDS');
    }

    if(!c.owner.isActive){
        console.warn('RECORD OWNER IS INACTIVE');
    }
 }
```

Besides just querying the contacts directly, we might also want need to validate contacts originating from  `Account`, `Case`, `Opportunity`, etc...

To be able to reuse the SELECT requirements needed in all these places, we can create "view" functions.  A "view" is just a function that takes a FieldResolver and returns a `string[]`:


```ts
 const userView = (uFields: FieldResolver<User>) => {
    return uFields.select('isActive', 'department')  
 }

 const contactView = (cFields: FieldResolver<Contact>) => {
    return [
       ...cFields.select('phone', 'email', 'mailingStreet', 'mailingCity', 'mailingState'),
       ...userView(cFields.parent('owner')),
       ...userView(cFields.parent('lastModifiedBy')),
    ]
 }
```

You can already see how we are benefiting from reusability in the contactView, by ensuring that the User we retrieve for both the `Owner` and `LastModifiedBy` references have the same fields.

Now we could make a query directly against the views like so:

```ts
await Contact.retrieve(cFields => (
    {
        select: contactView(cFields),
        limit: 1
    }
));
```

Or from a relationship:

```ts
await Account.retrieve(accFields => (
    {
        select: [
            accFields.subQuery('contacts', cFields => (
                {
                    select: contactModel(cFields)
                }
            ))
        ],
        limit: 1
    }
));
```





