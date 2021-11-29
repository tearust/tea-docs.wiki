# Push notification in brief

Any application can send push notification to an address in TEA. 

## Cost and default setting

This is a paid service.

By default, sending a notification to a single address cost 1T.

Any user can change the default settings to a higher value so that others may need to pay more to send push notification to him. This may reduce the spam but may cause missing of important notification

## System notification ignore the default notification cost setting

No matter the setting in the user custom notification setting, the system notification can always send to any address. The list of [[System notifications]]



Sender pays the cost, except for system notifications.

# UI workflow
## Showing notification
When there is notification. The wallet shows a badge (with a number) on the user name at the top right corner.

If user ignore the notification, it will keep there until any notification expires 

If user click the badge, it goes to the Tea Party - [[Inbox table]].

## Delete notification
User need to delete the notification inside [[Inbox table]] app UI.

## Notification expire
Every notification has an expire block height. No matter user read or not, as long as the block height exceed this number the notification will not be shown. A corn job will later remove all expired notification from layer one storage.

The expiry block height is determined by how much the sender pays. By default it should be 100k. this means it will stay in your inbox for one week.

Sender can extend the notification in the sending app UI

## Sending message to others using Inbox

Private messages can be sent using [[Inbox table]] app to any address.

Sender can send to a single address or a group. The cost is calculated based on the total of all receivers threshold.

More detail please read [[Inbox table]]
# Tech design
## Layer one storage
The notifications are stored in layer one. Only one special account [[Push notification account]] can sign txn to store or delete.

The data stored is just expiry block height. No future information disclosed here.

Wallet browser js calls RPC to layer1 to check this storage from time to time. When there is notification and not expired, show the badge on the browser UI.

Click the badge to cause the browser to load a new tab to load a standard [[Inbox table]] tapp. User can read and delete noficiation in inbox

## Payment and signature
This is a layer two payment. Not a layer one txn. Sender needs to have enough balance in layer two account.

When sending, Tpty calculate the total cost by adding up the threshold of all receivers. Showing the number to the sender. If sender agree, the B host will send a txn to A statemachine. During the txn execution in A actor, the cost will be transfer from the sender to the [[Inbox Reserved Account]]. If the payment is pass through, the B will find the executed successful and sign the layer one transaction to add a push notification storage using the [[Push notification account]] private keys. Note: A cannot sign the layer one txn but the B can. B will need to query the system push notification account private key and nonce to sign the layer one tx.

So the actual payment and sign layer one push notification is happened inside the A CML.

But what happened in CML B.

The B host doesn't need to wait till the payment pass though then continue update the OrbitDb. It can go directly update the OrbitDb and put the message into receiver's inbox storage. Note. if the payment is declined later from the A state machine, the B host has responsibility to roll back. Roll back means remove the message that has been put into receiver's inbox.

This is the typical optimistic update. To prevent this happen too frequent, we will need to check the sender layer two balance first. If the balance is too low, then do not continue. Asking user to topup first.



