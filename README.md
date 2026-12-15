![Grocery store database: from the owner's interview to a PostgreSQL schema. Six entities become 13 tables in third normal form with 13 foreign keys, built by a DDL script, filled with test data and checked by 5 test queries. The right side shows the real functional diagram from dbdiagram](docs/hero-banner.png)

# Practice project for transactional databases

This project shows how to set up a transactional database: a PostgreSQL database for a local grocery store, from the owner's requirements to a tested SQL script. I first expected two or three tables. Normalizing the database and planning for later sales analysis required more, such as a *product history* table.

The **contents** are:
- [background](https://github.com/ThorstenWeberGER/grocery_store/blob/main/README.md#background) of project and customer [requirements](https://github.com/ThorstenWeberGER/grocery_store/blob/main/README.md#customer-requirements)
- functional model: [guidelines](https://github.com/ThorstenWeberGER/grocery_store/blob/main/README.md#guidelines-for-functional-design) and [functional diagram](https://github.com/ThorstenWeberGER/grocery_store/blob/main/README.md#functional-diagram)
- [physical model](https://github.com/ThorstenWeberGER/grocery_store/blob/main/README.md#guideline-for-physical-model) and SQL [DDL script](code/grocery_store_ddl.sql)
- [testing](https://github.com/ThorstenWeberGER/grocery_store#test-phase): populate with [test data](code/grocery_store_testdata.sql) and run [test queries](code/grocery_store_testqueries.sql)
- [final thoughts](https://github.com/ThorstenWeberGER/grocery_store#final-comments)

## Scope of project

The main goal is to demonstrate the main steps of a database design and to illustrate some of the important decisions made on the way. The project goes the full way but focuses on the main aspects and decisions. It also shortens the conceptual design phase, without compromising quality.

## Background

The owner of a local grocery store wants to manage his day-to-day business with a PostgreSQL database. He asked us to do the conceptual, functional and physical modeling, and to implement the database. Customers can come to the store and shop there. They can also call and place orders, which are delivered or which they pick up at the store. Promotions help to increase sales or attract new customers.

The **deliverables** of this project are:
- functional database model and functional diagram
- physical database model
- SQL script for creation of database
- SQL script for storing test data
- SQL script for testing database with simple to complex queries

## Customer requirements

The first interview with the owner showed these **entities** and **attributes**:
- *employees*: name, role in grocery store, hire date, salary
- *customers*: name, address, contact data, loyalty program points
- *orders*: order date, ordered products, price, quantity, payment method, if applicable delivery date
- *inventory*: location in warehouse, product, stock quantity, re-order limit
- *suppliers*: name, supplied products, contact person, contact information, our employee who manages the vendor
- *promotions*: name, discount, start time, end time, products on discount (all or specific)

## Guidelines for functional design

The next steps transform entities into tables and attributes into columns, and define their data types and the cardinality of their relationships.

Some **exemplary thoughts** for the functional design were:
- *primary keys*: generate surrogate primary keys
- *atomic values*: split some attributes into multiple columns, for example store the name attribute as firstname and lastname
- *normalization*: transform entities into third normal form, eventually adding tables for product categories and employee roles
- *constraints*: choose correct data types, key constraints, default values where applicable and not null constraints
- *historic values*: add a separate table with no relationships to store historic price and product information, separate from the operative products table, which holds only current data

### Pragmatic de-normalization

Saving the total bill of an order and its individual product prices can look like a violation of third normal form. For the order total, that is true, as you can calculate it from quantity and price. But sometimes you compromise, as it is pragmatic to simply store the total next to the order number.

You need the individual product prices if there are individual agreements besides the list prices, especially for b2b customers. Prices also change over time, so you need a place to store the price valid at that point in time. The order items table does this for each individual product.

All these thoughts are means to one end: database integrity and consistency over its lifecycle.

## Functional diagram

This diagram shows the resulting database design, including relevant information about data types, constraints and relationships.

![Functional diagram](image/functional%20diagram.png)

The [interactive visualization](https://dbdiagram.io/d/grocery-store-681f60745b2fc4582f05719c) shows more information when you hover over parts of the model.

## Guideline for physical model

Make use of Postgres advanced data types, implement on-delete actions for relations and make use of comments.

Besides good visualization, *dbdiagram* makes it easy to turn the model into usable, database-specific SQL DDL code. But there is still work to do. You cannot model triggers, views and check constraints in *dbdiagram*, so you have to add them yourself. Still, I like using dbdiagram very much. It supports the whole process: first visuals to discuss with clients, the SQL script and, if you want, documentation with dbdocs.

[SQL script for database creation](code/grocery_store_ddl.sql)

## Test phase

First, we populate the tables with test data. SQL DDL script here.

I used ChatGPT to create the test data. See [script](code/grocery_store_test_data.sql) here. It needed some debugging, but generally this is a great option to fill the tables.

Second, I created simple to complex queries that test the capabilities and constraints of the database. SQL query [script](code/grocery_store_test_queries.sql) here.

## Final comments

At first, I thought it would be a very simple database structure with two or three tables. But normalizing the database and thinking about later sales analysis made the design require more tables. One example is the *product history* table. Without storing the former product information, you never get a chance to refer to it, because the products table only contains current data.

**Points for further improvements:**
- Add tables that store all orders and promotion information of previous years.
- Let the employees table hold address information as well.
- For data analysis, include more qualitative information about customers, such as a flag for b2b or b2c.

For demonstration and learning purposes, the project concludes at this stage.
