# MySql Installation on Mac

## MySql Installation

I just used Homebrew: `brew install mysql`

Once installed, I started the server with `brew services start mysql'

## MySqlWorkbench Installation

To use a GUI with MySql, [[MySqlWorkbench|https://www.mysql.com/products/workbench/]] is a free option.  Once added and configured, we make a new user from View > Home > Local Instance 3306 > Users and Privileges > Add Account.  The Login Name (like 'devuser'), Password, and Confirm Password are mandatory.  You can set Limit to Hosts Matching to localhost if you want to lock down your users to the dev machine, but there aren't any other mandatory fields.  I also had to give it Administrative Rights.

Once that is complete, you can make a development instance by going to View > Home, clicking the `+` symbol above the Local Instance 3306 entry, and then setting up a new connection.  Name the new connection 'Development', pair it to the new user, and you're good to go.

# Using MySqlWorkbench

We will use the common snake-case (`company_name`) for our table information, and to use singular table names without any spaces.

## Make a New Schema

Make a new schema by opening the connection and going to the New Schema button (currently the 4th button on the toolbar).  Name the table and then Apply the changes and Apply the Schema.

## Make a New Table

Now that the schema is available and appears on the left-side nav window, open it and right-click Table > New Table.  Enter the table name and the fields/properties, remembering that there should be a primary key in most tables and that some fields will be non-null and/or auto-incrementing.

## Inserting Rows

There are two ways to enter rows of data using MSW.  The first is entering directly into the result grid.  The second is to make a query to put the data in.  There is no need to add examples for this, but here's an example query:

```sql
INSERT INTO organization (company_name, year_of_incorporation, postal_code, employee_count, slogan) 
  VALUES ('Amazon', 1994, '77575', 20000, 'Amazon Slogan');
```

## Exporting Data

MSW has a data export function that will make it easy to export data.  Go to Data Export, choose the table to export and the filename.  You can plug the exported file contents into MSW to reconstitute the data.

