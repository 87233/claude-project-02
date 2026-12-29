# mediateka-api: product requirements

## Product

mediateka-api is a REST API for a personal media list. Each user is one person who keeps their own list of books, movies, series and games. There is no frontend: clients call the API over HTTP.

## Users

- One account belongs to one person.
- A user sees and changes only their own records. Other users' records are invisible to them.

## Features

- **Account**: register with email and password, log in, log out, read the current user. A session cookie identifies the user.
- **Media list**: create, read, update and delete media items.
- **Browse**: list your own items, newest first, with an optional filter by status and with pagination.

The product has no other features.

## Media item

- `title`: required. Trimmed, 1 to 100 characters. Not unique.
- `type`: required. One of `book`, `movie`, `series`, `game`.
- `status`: one of `planned`, `in_progress`, `completed`. Default `planned`.
- `rating`: integer from 1 to 5. Only on completed items. Optional.
- `completedAt`: set by the server when the item becomes completed.

## Business rules

1. A user's records are private: every read, update and delete is limited to the owner's items. Another user's item answers 404, the same as a missing item.
2. The rating is an integer from 1 to 5.
3. Only a completed item has a rating. A rating sent for an item that is not completed is rejected with 400.
4. When an item becomes completed, `completedAt` is set to the current time. A completed item stays completed with the same `completedAt` when it is updated.
5. When an item leaves `completed`, its rating and `completedAt` are cleared.
6. The client cannot set `completedAt`.
7. An email identifies one account. Emails are compared in lower case.
8. A password has at least 8 characters.
9. A session lasts 7 days from login or registration. A user can have several sessions at once.

There are no other business rules.

## Open questions

1. Must a completed item have a rating? Today a completed item can have no rating.
2. Can a user remove the rating from a completed item? Today the API rejects `rating: null`, so the only way to remove it is to change the status.
3. When an item leaves `completed`, must `completedAt` be cleared as well? Today it is cleared together with the rating.
