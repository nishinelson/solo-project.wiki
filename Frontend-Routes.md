#User-facing web pages

  * `home page`
  * `groups page`
  * `events page`

## `/login`
***
### Log in page
This page displays a login form.

  * `GET /login`
  * `POST /login`
***

## `/signup`
***
This page displays a signup form.

  * `Get /signup`
  * `POST /signup`
***

## `/`
***
This page will display buttons linked to the groups page and events page.  All users will be able to search for events and groups by location from here as well.
  * `GET /`
***

## `groups page`
***
This page will display all groups in a specific location. Logged in users will be able to create new groups.
  * `GET /groups`
  * `GET /groups/new`
  * `POST /groups/new`
***

## `/groups/:id`
***
This page will display a specific group page with all of its members, events, and owner. A logged in user that owns the page can create and update an 'about' section, add events 