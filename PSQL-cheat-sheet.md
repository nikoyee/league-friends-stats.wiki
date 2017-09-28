# Enter Postgres
    psql

# Quit Postgres
    \q

# List All Database
    \l

# Connect to a Database
    \c NAME_OF_DB

# List Tables From a Database
    \dt

# View a Table From a Database
    \d "NAME_OF_DB"
without the quotes, psql will lowercase the entire string. (took me almost an hour to understand why \d Users fails but \d "Users" worked x_x see 
https://stackoverflow.com/questions/7910164/why-cant-i-see-the-column-names-of-a-table