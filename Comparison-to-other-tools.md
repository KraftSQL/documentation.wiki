To understand **Kraft**SQL better, let's have a look at other tools that might seem similar at first glance.
However, they differ in certain aspects that help to show what **KraftSQL** is and what not.

## Object-relational Mappings like Exposed

When you search for Kotlin™ and SQL, you will most likely come across [Exposed](https://www.jetbrains.com/exposed/) and other ORMs.
While they allow to connect your Kotlin™ application to a SQL database, they serve a very different purpose.

ORMs are meant to convert the data between the relational data models in the database and the object-oriented model in your application when reading or writing.
Thereby they also form an abstraction layer above different database systems.

**Kraft**SQL allows to load and write data between an application and a database to a certain extend, too.
But its main purpose is to run SQL and transform data *inside* the database or data warehouse, e.g. as part of ETL or ELT pipelines.
Furthermore, different SQL engines and dialects are not hidden under an abstraction layer, but made explicit, to allow you to get the most out of the database of your choice.

## dbt

With [dbt](https://www.getdbt.com/blog/what-exactly-is-dbt) there is already a tool that let's you run SQL transformations in your database, especially in data warehouses.
Indeed, **Kraft**SQL is inspired by dbt, but especially its insufficiencies.

dbt builds SQL just as text using jinja templating and has little to no understanding of its syntax and semantics.
Hence, it is not able to check your code and support you when writing it.
Errors are only detected when the SQL statements are executed.

In contrast, **Kraft**SQL builds an explicit model of SQL using Kotlin™.
It utilizes Kotlin™'s type-safety to run first checks already at compile-time wherever possible, and more checks when generating the SQL code, before ever executing it.
On top, **Kraft**SQL also comes with a simulator, that allows real self-contained unit-testing without integration with your database.

Another difference between dbt and **Kraft**SQL is the flexibility of the execution model.
dbt has strong but also rigid concepts how to manage data and run transformations.

**Kraft**SQL focuses on the SQL generation and aims for flexibility when it comes to the execution.
Since you are effectively writing a Kotlin™ application, you can implement as much logic as needed right in there.
At the same time, you can run it anywhere in your overall data transformation processes, as long as you have a JVM.

## Data manipulation tools like Pandas, Polars, etc.

There are also specialized data transformation libraries like [pandas](https://pandas.pydata.org/) or [Polars](https://pola.rs/).
They are mostly written in Python, which is highly adopted in Data Engineering and Science.
Choosing Kotlin™ might be a matter of taste, e.g. when you prefer a statically typed language, but the main difference lies elsewhere.

These tools load the data into their runtime, manipulate it and write it back.
Especially when you really have "Big Data" this requires apropriate compute resources and network bandwith.

**Kraft**SQL utilizes the built-in SQL engine of your database or data warehouse, which is already at hand, optimized for the storage model and usually close (in terms of network) to the data.