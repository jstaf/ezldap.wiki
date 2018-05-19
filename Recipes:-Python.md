This is a "recipe book" of things that can be done using the ezldap Python API.
These examples all assume that you've imported the `ezldap` package like so:

```python
import ezldap
```

You *must* run `ezldap config` on the command-line before the package will work.

## Bind to a directory

Anonymous bind:

```python
connection = ezldap.Connection('ldap://localhost')
```

Bind as a user:

```python
connection = ezldap.auto_bind()
```