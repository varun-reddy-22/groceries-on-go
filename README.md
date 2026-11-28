# Groceries On Go (GOG)

Desktop grocery shopping application I built in Java Swing for a coursework
project, with a MySQL backend. It has a customer-facing side (browse, add to
cart, checkout, order history) and an employee side (add/remove products,
change prices, view a sales chart).

## Screenshots

See the `Images/` folder for screenshots of the login screen, the product
catalog, order details, the employee dashboard, and the checkout screen.

## What's in here

- `Groceries Portal/` - all the Java source (and the compiled `.class` files
  from when I last built it), plus the product category images used in the UI
- `Images/` - screenshots of the running app
- `Groceries Portal Report.pdf` - my write-up for this project

### The screens (one Java class per screen)

| File | What it does |
|---|---|
| `LoginFrame.java` | Login screen, routes to either the customer side or the employee side |
| `RegistrationFrame.java` | New account sign-up |
| `MainFrame.java` | Customer home screen - product categories |
| `TableFrame.java` | Shows the products in whichever category you clicked |
| `CartFrame.java` | Shopping cart and checkout |
| `UserFrame.java` | Account/order history page |
| `LastFrame.java` | Order confirmation screen after checkout |
| `EmployeeFrame.java` | Employee dashboard - add/remove products, change prices |
| `TimeSeriesChartExample.java` | Sales-over-time chart on the employee dashboard (built with JFreeChart) |
| `Item.java` | Simple data class for a single product (id, name, price, category, stock) |

## How it's built

- **Java Swing** for the whole UI - every screen above is its own `JFrame`.
- **MySQL**, accessed with plain JDBC (`java.sql.Connection` /
  `Statement` / `ResultSet`) - no ORM, just raw SQL queries written directly in
  each screen's code.
- **JFreeChart** for the one chart on the employee side.

The database has (at least) four tables based on what the queries reference:
`login`, `customer`, `product`, and `transaction`. I didn't include a `.sql`
schema file in this repo, so recreating the database means reading through the
queries in the Java files to reconstruct the table structure - that's the
biggest gap if someone wanted to actually run this from scratch.

## Running it

You'll need:
- A JDK (this was written against an older Swing/AWT API style, should still
  work with any reasonably recent JDK)
- MySQL running locally, with a `groceries_portal` database and the `login`,
  `customer`, `product`, and `transaction` tables set up
- MySQL Connector/J (the JDBC driver) and the JFreeChart jar on your classpath

```bash
javac -cp .:mysql-connector-j.jar:jfreechart.jar *.java
java -cp .:mysql-connector-j.jar:jfreechart.jar LoginFrame
```

**Heads up if you're setting this up yourself:** the database connection string
and password are hardcoded directly in each file
(`DriverManager.getConnection("jdbc:mysql://localhost:3306/groceries_portal", "root", ...)`),
rather than pulled from a config file or environment variable. That's fine for
a local coursework project where the DB only ever runs on `localhost`, but it's
not how I'd do it if this were going anywhere beyond my own machine - I'd move
the credentials out of the source and into an environment variable or a
`.properties` file that isn't committed to the repo.

## Notes

- This was a project about building a full Swing + JDBC application end to
  end - UI, database, and a basic admin/employee side - rather than about
  production-grade security practices. Most of the inserts/updates use
  `PreparedStatement` with parameterized queries, but a few things I'd do
  differently if I rebuilt this: login fetches the whole `login` table and
  checks the username/password match in Java instead of filtering in SQL, and
  passwords are stored and compared as plain text rather than hashed.
- The compiled `.class` files are checked into the repo alongside the source,
  which isn't something I'd normally commit - they're just left over from
  building it locally.
