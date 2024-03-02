Messaging, either `internal` or external (`email`), is handled within the main plugin [`plugins\xmessage\handler`](https://github.com/qubeshub/hubzero-cms/tree/master/core/plugins/xmessage/handler), which calls (based on passed parameters) [`Hubzero\Message\Recipient::save()`](https://github.com/hubzero/framework/blob/master/src/Message/Recipient.php) to store in Hub inbox and/or the plugin [`plugins\xmessage\email`](https://github.com/qubeshub/hubzero-cms/tree/master/core/plugins/xmessage/email) via `plgXMessageEmail::onMessage`.

# How it functions

A new user will, by default, receive Hub messages via email AND their inbox.  If they visit their user message settings (e.g. https://192.168.33.10/community/members/1000/messages/settings), unfortunately it will show ALL settings for message types as being unchecked, even though the Hub is acting as if all of the `email` settings are checked (default behavior).  Once a user makes a change to ANY message type, it writes to a database (see below) and now all unchecked boxes are respected.  In other words, they will STOP receiving emails for message types that they did not explicitly set!  To see this in action, please see the method [`plgXMessageHandler::onSendMessage`](https://github.com/qubeshub/hubzero-cms/blob/3f3de039a93468ebfdb7959a330a1cb8766c25b5/core/plugins/xmessage/handler/handler.php#L89).

**Important**: All messages that are in the users Hub inbox are stored in the table `#__xmessage_recipient`.  If a message is sent via email, there is currently no way to track/store this action (that I know of).

**Example**: A good example in the codebase that sends a message is in the plugin `publications/comments` ([permalink](https://github.com/qubeshub/hubzero-cms/blob/4707ef410478bd2cf841866ba2325dcced8012aa/app/plugins/publications/comments/comments.php#L413)). Additionally, this function (`_save`) includes logging activity, which can be useful to use in conjunction with message sending.

For completeness, the key code is included here:
```php
$from = array(
  'name'  => (!$row->get('anonymous') ? $row->creator->get('name', Lang::txt('PLG_PUBLICATIONS_COMMENTS_UNKNOWN')) : Lang::txt('PLG_PUBLICATIONS_COMMENTS_ANONYMOUS')) . ' @ ' . Config::get('sitename'),
  'email' => Config::get('mailfrom'),
  'replytoname'  => Config::get('sitename'),
  'replytoemail' => Config::get('mailfrom')
);

$msg = array();

$eview = new Hubzero\Mail\View(array(
  'base_path' => __DIR__,
  'name'      => 'email',
  'layout'    => 'comment_plain' // app/plugins/publications/comments/views/email/tmpl/comment_plain.php
));

// plain text
$eview
  ->set('option', $this->option)
  ->set('comment', $row)
  ->set('publication', $this->obj);

$plain = $eview->loadTemplate(false);
$msg['plaintext'] = str_replace("\n", "\r\n", $plain);

// HTML
$eview->setLayout('comment_html'); // app/plugins/publications/comments/views/email/tmpl/comment_html.php
$html = $eview->loadTemplate();
$msg['multipart'] = str_replace("\n", "\r\n", $html);

$subject = Lang::txt('PLG_PUBLICATIONS_COMMENTS') . ': ' . $this->obj->title;

if (!Event::trigger('xmessage.onSendMessage', array('publications_new_comment', $subject, $msg, $from, $users, $this->option)))
{
  Notify::error(Lang::txt('PLG_PUBLICATIONS_COMMENTS_ERROR_EMAIL_MEMBERS_FAILED'));
}
```

# Sending a message

As mentioned above, the main method called to send a message is [`plgXMessageHandler::onSendMessage`](https://github.com/qubeshub/hubzero-cms/blob/3f3de039a93468ebfdb7959a330a1cb8766c25b5/core/plugins/xmessage/handler/handler.php#L89):

```php
/**
 * Send a message to one or more users
 *
 * @param   string   $type               Message type (maps to #__xmessage_component table)
 * @param   string   $subject            Message subject
 * @param   string   $message            Message to send
 * @param   array    $from               Message 'from' data (e.g., name, address)
 * @param   array    $to                 List of user IDs
 * @param   string   $component          Component name
 * @param   integer  $element            ID of object that needs an action item
 * @param   string   $description        Action item description
 * @param   integer  $group_id           Parameter description (if any) ...
 * @param   boolean  $bypassGroupsCheck  Can bypass checks or not?
 * @param   integer  $anonymous          Anonymous value in message
 * @return  mixed    True if no errors else error message
 */
public function onSendMessage($type, $subject, $message, $from=array(), $to=array(), $component='', $element=null, $description='', $group_id=0, $bypassGroupsCheck=false, $anonymous=0)
```

Notes:
 * Each row of the `#__xmessage_component` table corresponds to a message setting on the Hub (https://192.168.33.10/community/members/1000/messages/settings) and has the columns 

   `(id, component, action, title)`
   
   Here's an example entry:

   | **id** | **component** | **action** | **title** |
   | ---- | ----------- | -------- | ------- |
   | 39	   | com_publications | publications_new_comment | Someone adds a comment to one of my contributions or replies to my comment. |
 * Method in action ([permalink](https://github.com/qubeshub/hubzero-cms/blob/3f3de039a93468ebfdb7959a330a1cb8766c25b5/app/plugins/publications/comments/comments.php#L588)):
    ```php
    if (!Event::trigger('xmessage.onSendMessage', array('publications_new_comment', $subject, $msg, $from, $users, $this->option)))
	{
		Notify::error(Lang::txt('PLG_PUBLICATIONS_COMMENTS_ERROR_EMAIL_MEMBERS_FAILED'));
	}
    ```

## How are emails sent?

Emails are sent from [`plgXMessageEmail::onMessage`](https://github.com/qubeshub/hubzero-cms/blob/3f3de039a93468ebfdb7959a330a1cb8766c25b5/core/plugins/xmessage/email/email.php#L35). It uses `Hubzero\Mail\Message`, which is an extension of `Swift_Message` class from https://swiftmailer.symfony.com/docs/messages.html.

# Message table

The table that stores all messages is `#__xmessage` with the columns

  `(id, created, created_by, message, subject, component, type, group_id, anonymous)`

Here's an example entry:

  | **id** | **created** | **created_by** | **message** | **subject** | **component** | **type** | **group_id** | **anonymous** |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | 316	| 2020-06-16 15:48:09 |	1000 |	CMS Manager (admin) wrote (in xkcd: UPDATED!!):abcde<br><br>https://192.168.33.10/publications/91/comments/2#c133 |	Comments: xkcd: UPDATED!!	| com_publications |	publications_new_comment	| 0 |	0 |

Of particular importance is to note that the `type` variable in the `#__xmessage` table corresponds to the `action` variable in the `#__xmessage_component` table.

# Save user message settings

As mentioned in [Sending a message](#sending-a-message), the `#__xmessage_component` table contains the possible settings for messages.  The settings allow for users to specify if they would like to receive messages/notifications to their email, Hub inbox, or both.  Where are these user settings stored?  In the `#__xmessage_notify` table, which has the following columns:

 `(id, uid, method, type, priority)`

 Here's an example row:

 | **id** | **uid** | **method** | **type** | **priority** |
 | --- | --- | --- | --- | --- |
 | 34 |	1007 |	internal |	publications_new_comment |	1 |

 The `type` variable corresponds to the `action` variable in the `#__xmessage_component` table.  The `method` variable can be either `internal` (corresponding to Hub inbox) or `email`.  If both are checked for a `type`, two separate rows are used.

 # Recipient list

 The table `#__xmessage_recipient` tracks who has been sent a message, with the variables

  `(id, mid, uid, created, expires, actionid, state)`

Here's an example entry:

| **id** | **mid** | **uid** | **created** | **expires** | **actionid** | **state** |
| --- | --- | --- | --- | --- | --- | --- |
| 373 |	316 | 	1007 | 	2020-06-16 15:48:10 | 	2020-12-01 15:48:10 |	0 |	0 |

Not sure yet how the `expired` information is used, but the message duration [appears to be hard coded to 168 days](https://github.com/qubeshub/hubzero-cms/blob/3f3de039a93468ebfdb7959a330a1cb8766c25b5/core/plugins/xmessage/handler/handler.php#L203).  The column `mid` corresponds to the message id in the table `#__xmessage`, and `uid` is the user id.  The columns `state` and `actionid` don't appear to be used.

# Read/Unread messages

The Hub can track when a user reads a message from their Hub inbox.  This information is stored in the table `#__xmessage_seen`.

# Exceptions

Useful for getting a readable stacktrace/backtrace.

```php
throw new \Exception("Sup");
```

