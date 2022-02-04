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