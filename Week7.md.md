<h1>SQLite C</h1>

SQLite is an embedded relational database engine. Its developers call it a self-contained, serverless, zero-configuration, and transactional SQL database engine. It is currently very popular and there are hundreds of millions copies worldwide in use today. SQLite is used in the Solaris 10, Mac OS, Android, or in the iPhone. The Qt4 library has built-in support for SQLite as well as the Python and PHP. Many popular applications use SQLite internally such as Firefox, Google Chrome, or Amarok. 

<h1>SQLite 3 Tool</h1>

he sqlite3 tool is a terminal based frontend to the SQLite library. It evaluates queries interactively and displays the results in multiple formats. It can also be used within scripts. It has its own set of meta commands including .tables, .load, .databases, or .dump. To get the list of all instructions, we type the .help command.

Now we are going to use the sqlite3 tool to create a new database. 

```
sqlite> .tables
sqlite> .exit
$ ls
test.db
```

<h1>C99</h1>

This tutorial uses C99. For GNU C compiler, we need to use the -std=c99 option. For Windows users, the Pelles C IDE is highly recommended. (MSVC does not support C99.) 

```
int rc = sqlite3_open("test.db", &db);
```

In C99, we can mix declarations with code. In older C programs, we would need to separate this line into two lines. 

<h1>Source :</h1>

* https://zetcode.com/db/sqlitec/