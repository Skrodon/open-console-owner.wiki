The proof for ownership of an email address is currently pretty poor: it only checks whether someone can read the incoming mails for that email address.  At the moment, there is only one algorithm:
1. email: send an email with a challenge link.

# Algorithm "email"

Send an email to the provided address.  The email contains a challenge link which the user must follow.

This (very common) proof is really poor.  For instance, you may post the address of a public mailing-list.  The mailing-list
can be read by many people who will all be able to claim ownership.

The following is added to the default `study` structure:
```
"study": {
   ...,
   "verified": "2024-07-26T00:42:12Z",
}
```
The `verified` date expresses the moment that the challenge link was clicked last.