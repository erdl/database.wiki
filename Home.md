# 1. What you will find here

# 2. Useful Database Commands

## 2.1 Manually upload missing data to database:
 1. Once you have a CSV containing the missing data, you will need to reformat it to be able to upload it to the database.
 1. Open the CSV in Excel
 1. Delete any unnecessary columns
 1. Type in the purpose ID as the header for one of the columns
 1. Select the cell directly beneath the purpose ID and go to the Tableau menu, and click the "Reshape data" button (if you haven't installed this add-on you will need to)
 1. Click ok
 1. A new worksheet should pop up with your reshaped data, so delete the original worksheet. (When you go to save the CSV it only saves the 1st worksheet.)
 1. Order the columns as they appear in the table you wish to insert the data into. 
 1. Save the file

### 2.1.1 Option 1 (SQL shell):
 1. Open SQL shell 
 1. Press enter to get into LocalHost
 1. Type the database name
 1. Enter the port number from Local Forwarding.
 1. Type in your Putty username
 1. Use the \copy command to upload your CSV (see example below):

\copy tablename (column1, column2, column3) from 'C:\Users\Kat\Desktop\filename.csv' CSV HEADER;

 1. Your file is now uploaded to the database!

### 2.2.2 Option 2 (WinSCP):
 1. Open winSCP
 1. Find the folder that you want to put your file in, and place your file in the folder(?).
 1. Once the file is in the folder, copy the file address to use in the \copy command that you will use in the next steps [You can right click the file, mouse over File Names, and select "Copy to Clipboard (include paths)"]
 1. Putty into the server
 1. Type the following: psql databasename (type the name of the database that you want to upload the data to)
 1. Paste the following (*make sure the file address that you previously copied is from the SERVER, NOT your computer):

\copy tablename (column1, column2, column3) from '/home/kathryn/practice_upload/filename.csv' CSV HEADER;

 1. Your file is now uploaded to the database!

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