It is common for bots to take action on messages.  There are several methods available 
to receive messages.  This guide summarizes the different ways your bot can receive message notifications
and provides examples of some best practice guidelines to ensure that messages are not missed.

The following examples assume that you have connected and [subscribed](https://github.com/LivePersonInc/node-agent-sdk#subscribeexconversations) to receive conversation change notifications. 

### Subscribe Messaging Events
The [subscribeMessagingEvents](https://github.com/LivePersonInc/node-agent-sdk#subscribemessagingevents) 
method performs a one time query of all messages that currently exist in the conversation.  As we will see below,
calling this method too early can occasionally result in missing the first message in a conversation. 

Example 1 -- subscribeMessagingEvents when there is a new conversation
```javascript
const conversations = {};
// connect agent
agentConnection = new Agent(config);

// Listen for conversation notification events
agentConnection.on('cqm.ExConversationChangeNotification', onExChangeNotification.bind(this));

// Listen for messaging events
agentConnection.on('ms.MessagingEventNotification', onMsNotification.bind(this));

function onMsNotification(body) {
    // implement logic for handling message event notifications
}



function onConversationChangeNotification(body) {
    for (let i = 0; i < body.changes.length; i++) {
        const change = body.changes[i];
        const conversationId = change.result.convId;

        // If we haven't seen this conversation, store it and subscribeMessagingEvents.
        // NodeAgentSDK will fire ms.MessagingEventNotification for every message event
        // in the conversation. Note that it is possible that, at this point, the first
        // message in the conversation has not been fully recorded in UMS and may not be instantly
        // available.  This could result in missing the first messaging event notification.
        if (!conversations.hasOwnProperty(conversationId)) {
            conversations[conversationId] = {
                subscribedMs: true
            }
            agentConnection.subscribeMessagingEvents({dialogId: conversationId}, (e) => {
                if (e) {
                    console.error(e);
                }
            });
        }
    }
}
```

### Last Content Notification

The [cqm.ExConversationChangeNotification](https://github.com/LivePersonInc/node-agent-sdk#cqmexconversationchangenotification)
has a lastContentEventNotification attribute that contains the last content event (if one exists). As we
will see in an example below, this attribute can be used in conjunction with [subscribeMessagingEvents](https://github.com/LivePersonInc/node-agent-sdk#subscribemessagingevents) 
to avoid missing message notifications. 

The last content event attribute can be used to verify that there is at least one messaging event available.
#### Example 2 - waiting to query available messages until there is at least one available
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
        // In contrast to Example 1, this snippet does not subscribeMessagingEvents
        // until there is a lastContentEventNotification; this ensures that there is 
        // at least one message available.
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

#### Example 3 - querying the available messages and joining the conversation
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



