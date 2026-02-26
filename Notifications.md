We started work on a notifications system for handling email notifications resulting from in-app events. Currently it's used only for chat notifications (task notifications are sent via a different mechanism), but the goal is to use it for all notifications and also for managing in-app alerts (e.g. the alert indicators that show in menu and dashboard when a task becomes overdue).

## Kotahi Notifications system
### Controlling options for notifications
Notifications are controlled as a tree of options, where the user can choose options at any node of the tree, such as:
- 'off'
- 'on' (send notifications immediately)
- '30MinSummary' (notifications are sent immediately if user is directly addressed (@mentioned); otherwise a summary notification is sent after 30 minutes _if no summary has yet been sent today_ or at the start of the following day if a summary has already been sent today)
- ‘Inherit’ (inherit the option from the node above)

A simple tree of options might be something like this:
```
Notifications in general
    Chat
        Channel asdf1234
        Channel qwer2345
        Channel zxcv3456
    Tasks
	Assigned to me
	Created by me
    Wax comments
	Manuscript sdfg3456
	Manuscript wert6789
```

In future we'd like the user to be able to go into their profile page and browse a tree like this to choose at any level how/whether they receive notifications for that branch of the tree. We might possibly suppress parts of the tree, for instance, not showing individual channels in their profile page.

Switching on/off individual channels via the profile page is probably overkill, and it would be a nicer experience if the user can just 'mute'/'unmute' a channel via a control in the chat pane, rather than having to find it in a tree in their profile page.

But the data structure should allow any or all of these approaches. We keep a table, `notification_user_options`, with this structure:
```
id: ID!,
created: DateTime!,
updated: DateTime,
user_id: ID!,
object_id: ID,
path: [String!]!,
option: String!,
group_id: ID!
```

Each row represents a node in the tree of options, with the position in the tree specified by `path`. Some example paths might be:
```
['chat', 'qwer2345']
['waxComment', 'sdfg3456']
['task', 'assignee']
['chat']
['waxComment']
[] // The global setting at root of the tree, for all notification sources.
```

For options with an object ID (such as a chat channel ID), the `object_id` is stored in its own column as well as in the `path`, to enable efficient queries.

If no record exists for a particular node in the tree, that node is treated as inheriting the `option` from the node above. (Equivalently, the record may exist, and have `option` set to 'inherit'.)

One benefit of this approach is that we don't have to generate rows for every node in the tree, e.g. when a new channel is created. We assume its setting is inherited unless there's a record present to tell us otherwise.

This is how we determine what `option` to apply for, e.g. a message in a particular chat with channel ID `'qwer2345'`:
1. Get all notification_user_options where `user_id === userId` and `object_id` is either `qwer2345` or null.
2. Exclude any records whose `path` is not some subset of `['chat', 'qwer2345']`. (Note, the path `[]` _is_ a subset of this.)
3. Order records by longest path first
4. The first record containing an `option` other than `'inherit'` determines the option to apply.
5. If no records have any option other than `'inherit'`, we fall back to a hardcoded value of `'30MinSummary'`.

### Sending notification events
Events should be reported via the [`notify` method](https://gitlab.coko.foundation/kotahi/kotahi/-/blob/f2559b737d7e2708a881b2ca6291376fb052c160/packages/server/server/model-notification/src/notificationCommsUtils.js#L174), passing `path, {context, time, users, groupId, currentUserId}`, where
- `time` is the timestamp of the event, e.g. the message's created datetime.
- `path` is the full path for the notification source, e.g `['chat', 'asdf1234-ghjk5678']`
- `users` is an array of IDs of all users who are possible recipients of the notification, in this example, all members of the channel
- `context` is an object containing any extra info that may be important; e.g. for chat notifications, `context.messageId` is the message ID and `context.mentionedUsers` is an array of IDs of all users who are direct recipients of the message (because they are @mentioned).

The object that initiates the event (e.g. a chat channel) shouldn't have to worry about anything more than calling `notify` when the event happens. It shouldn’t have to know anything about digests, emailing, etc. That should all be handled by the notifications system.

### Sending notifications
The notification system determines the option for the notification source, as detailed above.
The notification_digest table has the following structure:
- `id`
- `created`
- `updated`
- `time` (timestamptz not null. Creation time of the item, e.g. message)
- `max_notification_time` (timestamptz not null, indexed. This is time plus the digest period e.g. 30 minutes)
- `path_string` (text, indexed. This is `path.join('/')`.)
- `userId`
- `option`
- `actioned` (boolean not null) (determines whether the notification was sent or not for the user and notification source object combination)
- `context` (JSON)

If the option is:
- `off`: Do nothing
- `on`: Send notification immediately
- `30MinSummary`: the event is added to the `notification_digest` table as a separate entry for each user, with the exception that @mentioned users get sent a notification immediately instead.

The `notification_digest` table is periodically checked for any unactioned items whose `max_notification_time` is in the past. We initially implemented a scheduled check every minute to check for elapsed `max_notification_time`s, but this prevented the database going idle (which some customers desire in order to save on cloud costs), so we made it a bit smarter so that it checks only when it knows a `max_notification_time` will have elapsed. _Note: I think this should be safe in future with multiple servers accessing a single database, because even if the next `max_notification_time` is not known to all servers, it will be known to at least one server, and that server will correctly process it._

A daily cron deletes all the actioned rows from the `notification_digest` table.

