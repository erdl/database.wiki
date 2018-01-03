# 1. What you will find here

# 2. Useful Database Commands

# 2.1 Manually upload missing data to database:
 1. Once you have the CSV containing the missing data, you will need to reformat it to be able to upload it to the database.
 1. 
 1. 

### 2.1.1 Option 1

### 2.2.2 Option 2


## 2.2 Roles

 * Add user to role
    * [GRANT admin to joe;](https://www.postgresql.org/docs/9.0/static/role-membership.html)
 * Create role with NOINHERIT (so it can be granted to other users without inheriting from anything else)
    * [CREATE ROLE admin NOINHERIT;](https://www.postgresql.org/docs/9.0/static/role-membership.html)

## 2.3 Permissions

 * Alter permissions table-wise:
    * https://www.postgresql.org/docs/9.5/static/sql-grant.html
 * Alter default permissions table-wise:
    * https://www.postgresql.org/docs/9.5/static/sql-alterdefaultprivileges.html