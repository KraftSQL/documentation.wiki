A central idea of **Kraft**SQL is to use the available SQL engine usually included in modern data warehouse systems.

![KraftSQL Architecture](https://raw.githubusercontent.com/KraftSQL/documentation/main/media/kraftsql_architecture.svg)

You build a Kotlin™ application that uses **Kraft**SQL to generate SQL data transformations and execute them in the database.
This way the runtime environment for your application can be kept small and cheap, while the database does the heavy lifting and can leverage the builtin optimizations.
Furthermore, there's no need to transfer the data out of and back into the database.

To learn more about the unique features of **Kraft**SQL see the [Comparison to other tools](/KraftSQL/documentation/wiki/Comparison-to-other-tools).
