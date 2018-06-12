We use SQL databases to keep track of stored data. You may, for some reason, want to add, edit, or delete existing data entries, columns, tables, etc. You can find an interactive tool for managing the database [here](https://turing.bowdoin.edu/phpmyadmin/index.php), using phpMyAdmin. See Sean for username & password.

Once you're in, you can see the main table, `energydata`. There are currently three tables here: Data, Labels, and OldData. Data is the table that current readings are inserted into, and the table that the website reads from when displaying charts. Labels contains one entry per sensor, and is a mapping of user-given label to sensor ID. OldData is a table of the same structure as Data, and contains, as the name suggests, old data. I moved some of the data from Data to here to shorten chart render times for shorter queries like past day or week, which don't require the last 4 months of data. While it's likely that these will all be wiped when/if the project is standardized & cleaned up, this is what we've got so far.

# SQL Queries
You can find a good tutorial for SQL [here](https://www.w3schools.com/sql/sql_intro.asp), if you're interested, but I'll briefly go over the basics right now. You can also check out some of the turing files for how SQL is used. Particularly, `chart_data.php` and `sqlconnect.php`.

There are two basic SQL queries you'll want to be comfortable with: `SELECT` and `INSERT`. We don't do any editing of entries, so the tables are pretty much read-only (aside from inserting). This is nice for table construction, as we can index some of the columns for fast lookup.

1. `SELECT` is a read command that returns the columns you've specified. We use this to get the entries from SQL and onto the website.


# Manually Connecting to MySQL
Type MySQL