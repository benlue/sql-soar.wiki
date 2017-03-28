Below is the brief review of what's new in release 1.2.3:

## Simplified SQL Command

A SQL command is what **sql-soar** used to perform its job. A SQL command is a JSON object with an **op** property specifying which CRUD (create, read, update & delete) action will be taken and an **expr** property specifying a SQL expression. A SQL expression is simply a JSON representation of SQL statement. For example, the following SQL command can be used to list all the records of a "Person" table:

    var  cmd = {
             op: 'list',
             expr: soar.sql('Person')
         };

In v 1.2.3, a SQL command can be specified in a shorter form. You can use "insert", "query", "list", "update" and "delete" as property names followed by a SQL expression. So the above SQL command can be specified as:

    var  cmd = {list: soar.sql('Person')};

You can do the same to "insert", "query", "update" and "delete".

## Simplified JOIN Syntax in a SQL Expression

A SQL expression is a JSON representation of SQL statement. It's much easier to compose and manage than a SQL statement. If you use a SQL expression to do table join, below is how you can do:

    var  sqlExpr = soar.sql('Person AS psn')
                       .join({
                           table: 'Job As jb',
                           onWhat: 'psn.jobID=jb.jobID'
                        });

In the new release, you can achieve the same with fewer key strokes:

    var  sqlExpr = soar.sql('Person AS psn')
                       .join({
                           table: 'Job As jb',
                           on: 'psn.jobID=jb.jobID'
                        });

That is you can use 'on' instead of the 'onWhat' propery in the join() function call. Furthermore, if the join keys of both table have the same name, it's enough just to specify the first key:

    var  sqlExpr = soar.sql('Person AS psn')
                       .join({
                           table: 'Job As jb',
                           on: 'psn.jobID'
                        });

The less verbose version shown above would still generate the correct JOIN statement for you.

## Database Alias

**sql-soar** allows you to easily access multiple databases in the same program. Now the new version allows you to designate
"alias" to databases. For example, assuming you'll access to databases in your application and below is the configuration file:

    [
	{
            "dbConfig": {
		"host"     : "127.0.0.1",
		"database" : "soar",
		"user"     : "your_acc",
		"password" : "your_passwd"
	    }
	},
	{
	    "dbConfig": {
		"alias"	   : "soar2",
		"host"     : "127.0.0.1",
		"database" : "soar",
		"user"     : "your_acc",
		"password" : "your_passwd"
	    }
	}
    ]

As shown in the above example, you can use "soar" or "soar2" to access the database and both would work!
