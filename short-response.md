# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**
A data type refers to the kind of data a column accepts, with some examples being:

- `TEXT`
- `INT`
- `BOOLEAN`
- `SERIAL`
- `TIMESTAMPTZ`

Choosing the right data type for each column matters because each data type affects storage, correctness, ability to sort, and which operations are able to be performed. Using the wrong type can result in errors depending on which data type we use. For example, in a table of shoes and their prices, storing prices as `TEXT` rather than `NUMERIC` can cause errors with future operators we could use, such as `SUM(PRICE)` because the price is not strictly a number.

---

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**
A constraint is a strict rule placed on data inserted into a database. By placing these constraints, Postgres is able to reject any `INSERT` or `UPDATE` that would violate these constraints. An example of constraints would be `NOT NULL`, meaning that the data in the column must always have a value written in, there cannot be an absence of values. Another example would be `UNIQUE`, which enforces the rule of making sure each row in a column has a value unique to itself.

---

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**
The difference between `WHERE` and `HAVING`, is that `WHERE` is used to filter data from rows _before_ we group them, whereas `HAVING` filters data groups after aggregation. It is possible to use both in the same query, with `WHERE` filtering rows before they are grouped, and `HAVING` filtering groups that appear in the result based on the aggregate results.

An example of using both would be a books table, that uses a query with `WHERE` to filter books by genre, and then filtering grouped results by count with `HAVING`:

```sql
SELECT genre, COUNT(*) AS book_genre
FROM books
WHERE year > 2000
GROUP BY genre
HAVING COUNT(*) > 5;
```

---

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**
A seed file is a file that allows for the populating of a database. Seed files typically contain SQL `INSERT` statements as well as `CREATE TABLE` statements that are run to populate the database with an initial dataset. Seed files allow for three main features:

- Any developer is able to recreate the same database
- The database can be reset to a known state at any time
- Database designs or schema stay in sync

Seeding lets all members within a team have all needed SQL commands automatically, as well as ensuring every member has identical data.

---

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
SELECT customer_name, SUM(total) AS customer_total_spending
FROM orders
GROUP by customer_name
HAVING SUM(total) > 100;
```
