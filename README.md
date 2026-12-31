# The register

## Set up, about 10 minutes

1. Unpack the ZIP file into a folder of its own.
2. Make your guess from part 1, and read `Zoe_writes.pdf`.
3. Open `register.html` in a browser from 2024 or later. A double click is enough. The page works without the internet.
4. Type this into the box, and choose Run:

```sql
select * from cats where chip = 'C07714';
```

You are ready when you see one row.

## How the page works

- The page holds a real database, SQLite. The SQL of this project is the same in PostgreSQL, a database that many companies use.
- Run runs everything in the box, from the top. Put a semicolon after each command.
- `copy.cats` means: the table `cats` in last night's copy. You can only read it. In PostgreSQL, such a copy would be a schema, a named group of tables.
- After `begin`, nothing is saved until you run `commit`. With `rollback`, you take everything back. Without `begin`, each change is saved at once.
- Count works after your first `commit`.
- "Start this register again" brings the first state back.
- The browser keeps your work on this computer. Also save your SQL in a text file, because private windows forget it.

## The files

Read `Zoe_writes.pdf` in part 1 and `Worked_example.pdf` in part 3. Leave the two files with "Open in" closed until their part begins. Write in `Logbook.docx`. If you are stuck, `Hints.pdf` has three hints for each part.
