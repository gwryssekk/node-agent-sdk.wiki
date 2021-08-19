It is common for bots to take action on messages.  There are a couple of methods available
to receive messages.  This guide summarizes the different ways your bot can receive message notifications
and provides examples of some best practice guidelines to ensure that messages are not missed.

The following examples assume that you have connected and [subscribed](https://github.com/LivePersonInc/node-agent-sdk#subscribeexconversations) to receive conversation change notifications.

The [subscribeMessagingEvents](https://github.com/LivePersonInc/node-agent-sdk#subscribemessagingevents)
method performs a one time query of all messages that currently exist in the conversation.  This method 
should be used in conjunction with the waiting for a last content event notification or joining the conversation.
To ensure that your bot receives all message event notifications we recommend using one of the methods 
below. 

### Last Content Notification

The [cqm.ExConversationChangeNotification](https://github.com/LivePersonInc/node-agent-sdk#cqmexconversationchangenotification)
has a lastContentEventNotification attribute that contains the last content event (if one exists). As we
will see in an example below, this attribute can be used in conjunction with [subscribeMessagingEvents](https://github.com/LivePersonInc/node-agent-sdk#subscribemessagingevents)
to avoid missing message notifications.

The last content event attribute can be used to verify that there is at least one messaging event available.
#### Example 1 - waiting to query available messages until there is at least one available
```javascript
const conversations = {};
// connect agent
agentConnection = new Agent(config);

// Listen for conversation notification events
agentConnection.on('cqm.ExConversationChangeNotification', onConversationChangeNotification.bind(this));

// Listen for messaging events
agentConnection.on('ms.MessagingEventNotification', onMsNotification.bind(this));

function onMsNotification(body) {
    // implement logic for handling message event notifications
}

function onConversationChangeNotification(body) {
    for (let i = 0; i < body.changes.length; i++) {
        const change = body.changes[i];
        const conversationId = change.result.convId;
        const hasMessage = Boolean(change.result.lastContentEventNotification);
        // By waiting to perform subscribeMessagingEvents until a lastContentEventNotification
        // is present we can be sure that subscribeMessagingEvents will have at least one
        // message available.
        if (hasMessage) {
            agentConnection.subscribeMessagingEvents({dialogId: conversationId}, (e) => {
                if (e) {
                    console.error(e);
                }
            });
        }
        
        if (!conversations.hasOwnProperty(conversationId)) {
            conversations[conversationId] = {
                subscribedMs: true
            }
        }
    }
}
```
### Joining the conversation
Sometimes a bot needs to be aware of all messages in the conversation.  In this case, you can
join the conversation with [updateConversationField](https://github.com/LivePersonInc/node-agent-sdk#updateconversationfield)
Note that if this is used in conjunction with [subscribeMessagingEvents](https://github.com/LivePersonInc/node-agent-sdk#subscribemessagingevents)
it is possible that some messages may be received more than once since the message can be received both
as a result of joining the conversation as well as from the subscribeMessagingEvents call.  In this scenario,
your code will need to be able to handle receiving a messaging notification more than once.

#### Example 2 - querying the available messages and joining the conversation
```javascript
const conversations = {};
// connect agent
agentConnection = new Agent(config);

// Listen for conversation notification events
agentConnection.on('cqm.ExConversationChangeNotification', onConversationChangeNotification.bind(this));

// Listen for messaging events
agentConnection.on('ms.MessagingEventNotification', onMsNotification.bind(this));

function onMsNotification(body) {
    // implement logic for handling message event notifications
}

function onConversationChangeNotification(body) {
    for (let i = 0; i < body.changes.length; i++) {
        const change = body.changes[i];
        const conversationId = change.result.convId;
        const hasMessage = Boolean(change.result.lastContentEventNotification);
        // Join the conversation if we haven't joined previously
        if (!conversation.botJoined) {
            conversation.botJoined = true;
            agentConnection.updateConversationField({
                'conversationId': conversationId,
                'conversationField': [{
                    'field': 'ParticipantsChange',
                    'type': 'ADD',
                    'role': 'MANAGER'
                }]
            }, (e, resp) => {
                if (e) { console.error(e) }
                console.log(resp)
            });
        }
        if (hasMessage) {
            agentConnection.subscribeMessagingEvents({dialogId: conversationId}, (e) => {
                if (e) {
                    console.error(e);
                }
            });
        }
        
        if (!conversations.hasOwnProperty(conversationId)) {
            conversations[conversationId] = {
                botJoined: true
            }
        }
    }
}
```



