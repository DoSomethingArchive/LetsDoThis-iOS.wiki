## Network Requests
`https` is used for all protocols.

Docs: [Northstar API](https://github.com/DoSomething/northstar/blob/dev/documentation/README.md) | [Phoenix API](https://github.com/DoSomething/phoenix/wiki/api)

### Authentication
- **POST** `northstar.dosomething.org/v1/auth/register?create_drupal_user=1`

- **POST** `northstar.dosomething.org/v1/auth/token` 

- **POST** `northstar.dosomething.org/v1/auth/invalidate`

### Current User
- **GET** `northstar.dosomething.org/v1/profile` -- Used when continuing a saved authenticated session. We inspect the user's saved device tokens (stored as `parse_installation_ids`, and then **POST** to same endpoint if we have a new device to save for this user)

- **POST** `northstar.dosomething.org/v1/users/:current_user_id/avatar`

- **POST**  `northstar.dosomething.org/v1/signups`

- **POST**  `northstar.dosomething.org/v1/reportbacks`

### Campaign

- **GET**  `www.dosomething.org/api/v1/campaigns/:id`

- **GET**  `www.dosomething.org/api/v1/reportback-items?load_user=true&status=approved,promoted&campaigns=%id&count=50`

### Profile
We only need to load a User's signups because we get passed a `user` object in the `reportback-items` response when viewing a Campaign (or from the `[DSOUserManager sharedInstance].user` if Current User).

- **GET**   `northstar.dosomething.org/v1/signups?user=:id&count=200`

### Actions

- **GET**   `http://live-ltd-news.pantheon.io/api/get_category_index/` -- Cause List (initial Actions screen)

- **GET**  `www.dosomething.org/api/v1/campaigns?term_ids=:id&count=100` -- Cause Detail list of Campaigns

### News

- **GET**   `http://live-ltd-news.pantheon.io/api/get_posts?count=50/` -- News Feed



## Notes

### Count parameters

The requests where we're setting a `count` value is a hack until add pagination support to API requests (infinite scrolling). [#967](https://github.com/DoSomething/LetsDoThis-iOS/issues/967)

### User language and Campaign status

A campaign's `status` is set to `active` or `closed` based on the start/end dates of the Campaign's current Run in the US English language (because the endpoint is checking against our Northstar API user's language is set to, which is US English).



