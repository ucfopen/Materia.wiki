Management commands must be run directly in the `app` container, or routed to the `app` container through the use of the `docker/run.sh` script. The instructions below assume the latter.

Note that while these commands are useful for creating local user accounts (for example, a superuser account), they are not intended to be the primary method by which user records are populated. It is recommended to leverage LTI authentication or implement your own auth module for regular user management.

### Creating a local user

In `docker/`, run the following:

```
$ ./run.sh php oil r admin:new_user <username> <first> <mi> <last> <email> <password>
```

### Assigning user roles

In `docker/`, run the following:

```
$ ./run.sh php oil r admin:give_user_role <username> <role>
```

Valid roles are `basic_author`, `support_user`, and `super_user`.