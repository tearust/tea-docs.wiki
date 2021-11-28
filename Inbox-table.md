a special Tea Party table. it is a [[system tapp]]. Another system tapp is [[Help Desk]].

# Mandatory showing in all Tea Party apps UI

Because this is a system app. It (along with [[Help Desk]]) will be shown in all Tea Party generated tapps. That means any one create a Tea Party table, there will be these two system table on the UI.
# UI
## View messages
## Mark spam
a button that receiver mark as spam.
## Mark block list
a button that receiver mark the sender as block list.
## Delete message
a button to delete message
## Send private message
## Send group message

## Payment calculation
After write a message (private or group), a message will tell the user how much he is supposed to pay. The B CML also query the user layer two balance. If not enough, this is also the best place to show the error asking them to top up. If the balance is enough, user agree with the cost. click send. the message is sent. see [[Push notification design#payment-and-signature]].

# Anti spam design
Although sender need to pay to send message to receiver. In most cases, if the receiver read the message and did not click "spam" or "block list" button. The cost will be refunded to the sender.

If the receiver clicks "spam" or "block list". The cost will be slashed.

An [[Inbox reservation account]] is needed to store the funds that are prepared to refund. 

