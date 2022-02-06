# Prisma & PlanetScale Best Practices
[Taken Mostly From This Video](https://www.youtube.com/watch?v=iaHt5_hg44c)
## Important Concepts

1. Referential Integrity
2. Migration workflows with ‘db push’
3. Indices on “foreign keys”

### Referential Integrity
Forcing tables to have correct connections. 

Example: Let’s assume that the ids of all **cards** range from 1 to 10. A **deck** table references these **card** ids as “foreign ids”. If the **deck** references a **card** with an id of 11, referential integrity is not properly upheld. This would also be true if, for example, a **deck** refers to *two* **cards** with id of 7—they must be unique.

PlanetScale DOES NOT have referential integrity, so it is important that this is enforced by Prisma. Therefore, we can use the following in the schema file:

```jsx
datasource db {
  provider = "mysql"
  url      = env("DATABASE_URL")
  referentialIntegrity = "prisma"
}

generator client {
  provider = "prisma-client-js"
  previewFeatures = ["referentialIntegrity"]
}
```

### Migration with ‘db push’

Prisma has a built in “migrate” option. This means that Prisma will generate SQL code for a migration when the schema is changed. This is helpful for many types of sql-based databases where changing the database structure is handled automatically via Prisma.

However, PlanetScale handles migration with its use of branches, etc. Therefore, Prisma migrations are unnecessary, and changes can simply be pushed into the database.

### Indices on “foreign keys”

Because referential integrity is upheld in Prisma and not PlanetScale, not foreign keys are actually being created in the database schema. Unfortunately, this means that no indexes are created for these relations. Relations, therefore, will be fetched by full table scans.

To avoid these full table scans, it is recommended to define these indexes on the foreign key fields.

## Further Notes on Best Practices

### An example of a foreign key relation:

- onDelete Cascade refers to the scenario where a DECK is deleted.
- All cards within the deck will also be deleted.

```jsx
@relation(fields: [cardId], references: [id], onDelete: Cascade)
```

### Branching in PlanetScale

- Primarily development and production.
    - Development branches are isolated copies of production. You can make direct schema changes against these and run experiments.
    - Production branches are highly available and ready for production traffic. They are protected from direct schema changes by default. They also have automated daily back-ups.

### Prisma Foreign Key Indexing

- Because there is no built-in indexing for PlanetScale, the indexing can be handled in Prisma.

```jsx
@relation(fields: [cardId], references: [id], onDelete: Cascade)

@@index([cardId])
```

And the result within PlanetScale:

```sql
dxgyrifier/main> SHOW CREATE TABLE DxCard;
+--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Table  | Create Table                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
+--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| DxCard | CREATE TABLE `DxCard` (
  `id` int NOT NULL AUTO_INCREMENT,
  `createdAt` datetime(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  `updatedAt` datetime(3) NOT NULL,
  `front` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `back` text COLLATE utf8mb4_unicode_ci NOT NULL,
  `source` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `xp` float NOT NULL,
  `cardId` int NOT NULL,
  PRIMARY KEY (`id`),
  KEY `DxCard_cardId_idx` (`cardId`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci |
+--------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
```

## Branching and Deploy Workflow
### Promoting the main branch to production on PlanetScale

- This can be done really simply in the website interface
- After promoting, all changes should be done on non-production branches that have been created out of the production branch.

### Branching from production

- When branching, all of the schema is copied over, but the data itself is not!
- Make any necessary changes, and use `npx prisma db push` to apply those changes up to the branch.
    - Major schema changes will likely result in the database being cleared out. The usefulness of prisma seeds is that they can be used to instantly test out new changes and branches which won’t have any data.

### Merging/Deploying into production

- Within a branch overview in the website interface, a **deploy request** can be created.
    - This is easy to think of as a **pull request**.
- When the request is made, PlanetScale checks to see if the change is possible without any downtime.
    - If there aren’t any conflicts, it should be easily pushed into production.
    - After successfully deploying, the merged branch can be deleted.

### Good workflow for deploying

1. Use a **production** and a **preview** (staging) branch.
    1. Vercel can be configured to have both production and preview URLs.
    2. Vercel also has three environments (**Production**, **Preview**, **Development**) and each can be configured with different URLs.
2. Deploy changes into the **preview** branch first. Use this to do any degradation tests, etc.
3. After deploying to and testing **preview** with Vercel and PlanetScale, these changes can be merged into **production**.

### Making big schema changes

- Prisma and PlanetScale recommend the “Expand and Contract Pattern”
    - [Prisma’s Guide](https://www.prisma.io/dataguide/types/relational/expand-and-contract-pattern)  

An example:
1. Assume the database and program uses the “name” column. This will be broken up into “first_name” and “last_name”.
2. Instead of modifying “name”, add “first_name” and “last_name” as separate, new columns.
    1. It is important that these additions don’t break existing behavior! This probably means that these new columns are nullable/optional.
3. Next, change the ORM/Application so that new data is written to the new schema as well as the old schema. Data should still be read from the old schema. This lets us confirm that the new schema persists data as intended moving forward while using the old schema as before.
4. Data from the old fields will now need to be copied into the new schema for all elements. In the case of “name” to “first_name” and “last_name”, special care will need to be made for how to split the strings (consider cases with two last names, middle names, etc.).
5. Functionally test the new schema with all of the old data. Can the new schema be exclusively used to handle all of the important tasks? Is all the necessary data properly retained?
6. Shift the ORM/Application to now read and write to the new schema. The old schema should still be written to at this point, although reads will have been migrated.
7. After all has been confirmed. Reading and writing can completely be separated from the old schema and set to completely depend on the new schema.
8. The old schema can now be deleted from the production branch safely!

Note: A concrete example using Prisma can be found in the link at the beginning of this section on expanding and contracting.