As of 2.4.0, `ts-force` support streaming and platform events, via the new `Streaming` class!

## `PushTopic` Example

The `Streaming` class has two "subscribe" methods for listening to push topics:

- `subscribeToTopic`: Provides raw data. Does NOT map resulting data to an generated class SObject
- `subscribeToTopicMapped`: Maps returned data to a generated class SObject (type provided in first parameter)
 

[Live Code Playground](https://stackblitz.com/edit/ts-force-playground-1skajj?file=index.ts)

```
  let stream = new Streaming();
  await stream.connect();

  // sObject mapping
  await stream.subscribeToTopicMapped(
      Account,                      // generated SObject static
      'MyTopic',                    // topic name to subscribe to
      e => {                        // on event callback
          let acc = e.data.sObject;
          console.log(acc.name);
      }
  );
```

**Tip**: Add `PushTopic` to your `ts-force-config` to create topics from code:

``` typescript
        topic = new PushTopic({
            name: 'MyTopic',
            notifyForOperationCreate: true,
            description: 'for unit test',
            apiVersion: DEFAULT_CONFIG.version,
            query: buildQuery(Account, f => (
                {
                    select: [
                        ...f.select('id', 'name', 'active'),
                    ],
                    // where: [{ field: f.select('name'), val: TEST_ACC_NAME }]
                }
            ))
        });
        await topic.insert();
```

### Disconnect / Unsubscribing

It is important to call `disconnect()` or `unsubscribe` with you are done:

``` typescript
unsubscribe('MyTopic', 'topic'); //unsubscribes from `/topic/MyTopic`
await stream.disconnect(); //stop all subscriptions and closes client connection
```
