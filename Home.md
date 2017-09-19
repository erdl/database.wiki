Useful command references:

 * Add user to role
    * [GRANT admin to joe;](https://www.postgresql.org/docs/9.0/static/role-membership.html)
 * Create role with NOINHERIT (so it can be granted to other users without inheriting from anything else)
    * [CREATE ROLE admin NOINHERIT;](https://www.postgresql.org/docs/9.0/static/role-membership.html)

 * Alter permissions table-wise:
    * https://www.postgresql.org/docs/9.5/static/sql-grant.html
 * Alter default permissions table-wise:
    * https://www.postgresql.org/docs/9.5/static/sql-alterdefaultprivileges.html