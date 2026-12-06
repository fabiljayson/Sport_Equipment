# Sport Equipment POS

A Java desktop point-of-sale and stock-management project built with the NetBeans project structure. The source includes screens/classes for products, clients, suppliers, sales, billing and reporting, plus a SQL database script.

> **Status:** Legacy learning project. The checked-in project configuration includes a machine-specific Windows path to the MySQL Connector/J JAR and targets Java 23. Expect to update the dependency configuration before building on another machine.

## Technology

- Java (NetBeans / Ant project)
- Swing forms
- MySQL database script: `pos.sql`
- MySQL Connector/J (the current project properties reference a local JAR path)

## Project areas

- Products and suppliers
- Client records
- Sales and billing
- Reports
- Database connection utilities

These are reflected in the source files under `src/pos/pro/`.

## Open in NetBeans

1. Install a JDK compatible with the project's configured Java source/target level.
2. Open the repository folder as an existing NetBeans project.
3. Add a compatible MySQL Connector/J dependency through the IDE; replace the absolute local path currently recorded in `nbproject/project.properties`.
4. Create a local MySQL database and review `pos.sql` before importing it.
5. Update the database connection settings in the project to match your local environment.
6. Build and run from NetBeans.

## Important maintenance notes

- Do not commit real database credentials or production data.
- Replace machine-specific dependency paths with a portable project dependency setup.
- Review SQL statements and database access before using the application with real records.
- Build/test results are not claimed by this README.

## License

No license is currently documented in this repository. Contact the repository owner before reuse or redistribution.
