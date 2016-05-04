# API Documentation

### Users 
`/api/users`

Finds the user entry specified by `:id`, Twitter `:username`, or Twitter `:displayname`

- `/:id`
- `/username/:username`
- `/displayname/:displayname`

### Reports
`/api/reports`

Finds reports created from Watson responses

- `/latest` Finds the latest report of the logged in user.
- `/:id` Finds the report by specified `:id`