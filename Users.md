# Accessing user information outside groups

## Database

There are two main tables where user information is stored: `jos_users` and `jos_xprofiles`.  These two tables appear to have duplicate information.  One key exception is for **profile fields** that are in addition to the default profile info.  This additional information is available in the tables `jos_user_profiles`, which stores the `profile_key` and `profile_value`s.  The `profile_key` corresponds to items in the table `jos_user_profile_fields`.  Important profile items stored in this table include `url`, `bio`, and `organization`.  

## Accessing with PHP classes

[HubZero Help Documentation](https://help.hubzero.org/documentation/22/webdevs/basics/user)

If you look at the HubZero help documentation above, you get the impression that you can use the following code to get profile information:

```php
$profile = User::getInstance($id);  
$bio = $profile->get('bio');
```

This does not work, however.  The way to access the information (at least that I have found) is through the model in the `com_members` component:

```php
require_once Component::path('com_members') . DS . 'models' . DS . 'member.php';
$profiles = \Components\Members\Models\Member::all()
    ->including('profiles')
    ->whereIn('id', $members)
    ->order('surname', 'asc')
    ->rows();
```

This will return all members from the array of ids in `$members`, _including their profile information_, ordered by their last names.  The resulting data will include all information needed, such as

```php
foreach ($profiles as $profile) {
    $profile->picture(0, false); // Profile pic (not thumnbnail)
    $profile->get('name'); // Full name
    $profile->get('bio'); // Biography
    $profile->get('organization'); // Organization
    $profile->link(); // Link to profile
    $profile->get('url'); // Personal website
}
```

Note that the personal website needs to have the scheme checked (i.e. `http` or `https`), or the Hub will assume it is a local page and insert `https://qubeshub.org` in front of it.  The following one-liner takes care of this:

```php
$url = (!empty(parse_url($profile->get('url'))['scheme']) ? $profile->get('url') : 'http://' . ltrim($profile->get('url'), '/'))
```

There are other classes that one could attempt to use (and are found throughout the code).  They are `\Hubzero\User\User` and `\Hubzero\User\Profile`.  
Each of these has a `getInstance` method that accepts ids, and can also be called using ORM techniques similar to above, such as

```php
$profiles = \Hubzero\User\User::all()
	->whereIn('id', $members)
	->rows();
```

Each of these (`User` and `Profile`) also have a `Helper` class that may be, er, helpful.  

# Accessing user information within a group

From within a group, there are some helpful classes and methods.  If you have an instance of a group in the variable `$group`, you can access all group members via the command 

```php
$group->get('members')
```

which will return an array of ids for all members in the group.

\Hubzero\User\Group::getInstance($this->get('owned_by_group'));

# Checking if a user is logged in

From [HubZero User documentation](https://help.hubzero.org/documentation/22/webdevs/basics/user):

```php
// If true, they are logged OUT  
// If false, they are logged IN  
if (User::isGuest())  
{  
    return false;  
}  
```

or 

```php
// Get the root object behind the facade  
$user = User::getInstance();  
  
// ... Do some processing on the $user  
  
if ($user->isGuest())  
{  
    return false;  
}  
```

## Logging a user in (and returning to previous page)

```php
// return url (if any)
$return = '/' . trim(str_replace(Request::base(),'', Request::current()), '/');

// Login link with return URL
echo Route::url('index.php?option=com_users&view=login&return=' . base64_encode($return));
```

# Access groups

From [HubZero User documentation](https://help.hubzero.org/documentation/22/webdevs/basics/user):

```php
// Get the groups of the current logged-in user  
$accessgroups = User::accessgroups();
```

This returns a `Hubzero\Database\Rows` object that can be iterated or counted.

```php
// Get the groups of the current logged-in user  
$accessgroups = User::getInstance(1000)->accessgroups();  
  
foreach ($accessgroups as $accessgroup)  
{  
    // Do something  
}
```