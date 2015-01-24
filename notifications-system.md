#### What is a notification for? ####
Certain events in the digidemo web-app can trigger user notifications.  For example, a user that has posted a question will get a notification when another user answers that question, or comments on the question.

#### The notification Lifecycle ####
The lifecycle of a notification is as follows.  First, the event happens that can trigger a notification, say, an issue is edited.  Depending on how many users are following that issue, there might be a lot of notifacations to send out!  So, rather than send all of these notifications out as soon as the issue is edited, the system just logs the fact that notifications need to be sent, using the `Publication` table.  Otherwise, the user who made the edit might have to wait along time for their edit to submit, while the server logs all of the notifications that need to be made; this way just a single entry into the publications table is made at edit-time.

A separate process runs continuously, which looks for `Publication`s that haven't yet been "posted" to all the subscribed users.  When this process finds an unposted entry in the `Publication`s table, it looks through a `Subscription`s table in order to determine which users need to be notified of the event, and then it inserts a new `Notification` in the `Notification`s table for each user to be notified.  It finds the users that need to be notified by looking at the `Subscription`s table, which links `user_name`s to `subscription_id`s.  Every `Subscribable` object in the application gets globally unique `subscription_id` to identify it, distinct from the primary key of that particular object.  So, every `Issue` has both a `subscription_id` and a primary key.  Same for `Question`s, `Answer`s, `Discussion`s, `Reply`s, and `Petition`s.

Whenever a user visits a page on the website, the notifications table is checked, and any `Notification`s for that user having `was_sent = False` show up on click of a little glowing notifications icon.  If the user clicks the icon and sees the notifications, then they are marked as `was_seen=True`.

Depending on the users email preferences (which we'll discuss in a second), notifications might trigger email.  Emailing of notifications is handled by yet another continuously running process, which looks for `Notifications` that have both `was_seen=False` and `was_emailed=False`.  If these conditions are met, and if the user's preferences allow it, an email might be sent.  One more condition applies, which is that the oldest notification satisfying the previous conditions should be at least 18hrs old.  This gives enough time for the user to come back and check for notifications themselves, and also increases the likelihood that multiple notifications can be grouped together into one email.  Both of these contribute to reducing the amount of email, and sending emails that have more usefulness.  

#### User email preferences ####
As mentioned, a notification can trigger email to be sent to a user, but this depends on the user's email preferences. New to the user page are the following settings:
 - Send me important community updates
 - Let me know when people respond to my questions and discussions
 - Let me know when people sign my petitions
 - Let me know when there is activity on issues that I'm subscribed to

### Objects related to notifications ###
#### Publication ####
 - **`source_user`** - The user that caused the event which will lead to notifications.
 - **`subscription_id`** - The subscription id for the object (Proposal, Letter, etc), the subscribers of which will get notifications.
 - **`event_type`** - The kind of event triggering notification (editing an issue, posting a question, answer discussion, reply, or comment, starting a new petitition, or system-initiated notifications)
 - **`was_posted`** - Whether the publication has been posted (turned into user notifications).  Initially `False`.
 - **`event_data`** - A field that can contain some event-specific text, e.g. the beginning of the comment that was posted.
 - **`link_back`** - A url that links back to the page where the event occurred.

#### Notification ####
 - **`source_user`** - The user that caused the event which will lead to notifications.
 - **`target_user`** - The user that will be notified.
 - **`event_type`** - The kind of event triggering notification (editing an issue, posting a question, answer discussion, reply, or comment, starting a new petitition, or system-initiated notifications)
 - **`event_data`** - A field that can contain some event-specific text, e.g. the beginning of the comment that was posted.
 - **`link_back`** - A url that links back to the page where the event occurred.
 - **`was_seen`** - Whether the user has seen the notification yet.
 - **`was_emailed`** - Whether an email was sent about this notification.

#### Subscription ####
 - **`user_id`** - The subscriber
 - **`reason`** - How they became a subscriber (e.g. because they are the author of a question, or because they commented on the question, or because they actively chose to subscribe).
 - **`subscription_id`** - subscription id of the content to which the user is subscribed (identifies an Issue, Question, etc...)

#### SubscriptionId ####
 - **`subscription_id`** - table of unique susbcription_ids.  This is used both to ensure subscription_id's that are handed out to subscribable objects (Issues, Questions, etc.) are globally unique (not just unique for the particular kind of subscribable object), and because this allows subscribers to be linked to subscribable objects via proper ForeignKey relationships, even though the subscribable objects are of many different types.
