---
name: database-architecture
description: Comprehensive guide for designing and working with databases effectively in web applications. Covers relational database design, normalization, schema patterns, indexes, query optimization, migrations, ORMs (Prisma, TypeORM, Drizzle), SQL vs NoSQL decisions, connection pooling, transactions, ACID properties, soft deletes, timestamps, security, Redis caching, pagination, and practical PostgreSQL examples. Use this skill whenever designing databases, writing queries, creating schemas, working with migrations, optimizing database performance, or handling any data persistence layer.
---

# Database Architecture for Web Applications

## Relational Database Design & Normalization

Database normalization prevents data redundancy and anomalies. Each normal form builds on the previous:

**1NF (First Normal Form)**
- Eliminate repeating groups
- All attributes contain atomic (indivisible) values

**2NF (Second Normal Form)**
- Must be in 1NF
- Remove partial dependencies (non-key attributes depend on entire primary key)
- Example: In an order-items table, item_price shouldn't depend only on item_id

**3NF (Third Normal Form)**
- Must be in 2NF
- Remove transitive dependencies (non-key attributes shouldn't depend on other non-key attributes)
- Example: In a users table, storing both city_id and country_id is redundant if city_id already implies country_id

**When to Denormalize**
- Heavy analytical queries on normalized data (use materialized views instead)
- Real-time counters (denormalize counts, update atomically)
- Performance bottlenecks after profiling (measure before denormalizing)
- Cache-friendly data shapes for specific queries

## Schema Design Patterns

**Naming Conventions**
```sql
-- Tables: plural, snake_case
CREATE TABLE users (id BIGINT PRIMARY KEY);
CREATE TABLE user_profiles (id BIGINT PRIMARY KEY);

-- Foreign keys: singular_id
CREATE TABLE orders (
  id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Boolean fields: is_* or has_*
ALTER TABLE users ADD COLUMN is_active BOOLEAN DEFAULT true;
ALTER TABLE users ADD COLUMN has_verified_email BOOLEAN DEFAULT false;

-- Datetime fields: *_at for timestamps
ALTER TABLE orders ADD COLUMN completed_at TIMESTAMP;
```

**Primary Keys**
- Use BIGINT (64-bit) for auto-incrementing IDs in most cases
- UUIDs (UUID v4) for distributed systems, cross-database references, or privacy
- Composite keys only when modeling many-to-many relationships with attributes

```sql
-- Standard auto-increment
CREATE TABLE products (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL
);

-- UUID primary key
CREATE TABLE events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL
);

-- Composite primary key
CREATE TABLE user_roles (
  user_id BIGINT NOT NULL REFERENCES users(id),
  role_id BIGINT NOT NULL REFERENCES roles(id),
  assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (user_id, role_id)
);
```

**Foreign Keys & Referential Integrity**
```sql
CREATE TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- ON DELETE options:
-- RESTRICT: prevent deletion if referenced (default, safest)
-- CASCADE: delete related records (dangerous, audit trail loss)
-- SET NULL: set to NULL (only if column is nullable)
-- SET DEFAULT: use default value
```

## Indexes: Performance Optimization

**When to Index**
- Foreign key columns (join performance)
- WHERE clause columns in frequent queries
- ORDER BY and GROUP BY columns
- High-cardinality columns (many unique values)

**Avoid Indexing**
- Boolean columns (low cardinality, query planner often ignores)
- Columns with many NULL values
- Columns updated frequently (maintenance overhead)

**Index Types**

```sql
-- Single column index
CREATE INDEX idx_users_email ON users(email);

-- Composite index (order matters!)
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);
-- Good for: WHERE user_id = ? ORDER BY created_at DESC
-- Bad for: WHERE created_at = ? (can't use index)

-- Partial index (filter index, saves space)
CREATE INDEX idx_active_users ON users(email) WHERE is_active = true;

-- UNIQUE index
CREATE UNIQUE INDEX idx_users_email_unique ON users(email);

-- Full-text search index
CREATE INDEX idx_products_search ON products USING GIN (to_tsvector('english', name));
```

**Composite Index Order**
1. Equality predicates (WHERE column = ?) first
2. Range predicates (WHERE column > ?) second
3. ORDER BY columns last

## Query Optimization

**EXPLAIN & ANALYZE**
```sql
-- Review execution plan
EXPLAIN ANALYZE
SELECT u.*, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.id;

-- Look for: Sequential Scans on large tables, nested loops, high actual rows
```

**N+1 Problem** (most common mistake)
```javascript
// BAD: N+1 queries
const users = await prisma.user.findMany();
for (const user of users) {
  user.orders = await prisma.order.findMany({ where: { userId: user.id } });
}
// This runs 1 + N queries (1 for users, N for each user's orders)

// GOOD: Eager loading
const users = await prisma.user.findMany({
  include: { orders: true }
});
// Single query with JOIN

// GOOD: Batch loading
const ordersByUserId = await prisma.order.groupBy({
  by: ['userId'],
  _count: { id: true }
});
```

**Lazy Loading vs Eager Loading**
- Lazy: Load related data on demand (causes N+1 if not careful)
- Eager: Load all related data upfront (can load unnecessary data)
- Best practice: Load only what you need in one query

## Database Migrations

**Versioned Migrations Pattern**
```sql
-- 001_initial_schema.sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 002_add_user_profiles.sql
CREATE TABLE user_profiles (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
  bio TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Rollback Strategy**
- Keep down() migrations alongside up() migrations
- Test rollbacks in staging before production
- Some changes can't be rolled back (data deletions) - be explicit

**Zero-Downtime Migrations**
```sql
-- BAD: Blocks table while adding NOT NULL column
ALTER TABLE users ADD COLUMN status VARCHAR(50) NOT NULL;

-- GOOD: Add column nullable, backfill, then add constraint
ALTER TABLE users ADD COLUMN status VARCHAR(50);
UPDATE users SET status = 'active' WHERE status IS NULL;
ALTER TABLE users ALTER COLUMN status SET NOT NULL;

-- For renaming columns:
-- 1. Create new column with correct name
-- 2. Copy data in batches (don't lock table)
-- 3. Update application to read/write both
-- 4. Remove old column after deployment complete
```

## ORM Best Practices (Prisma, TypeORM, Drizzle)

**Prisma Schema Example**
```prisma
model User {
  id        Int     @id @default(autoincrement())
  email     String  @unique
  password  String
  isActive  Boolean @default(true)

  // Relations
  orders    Order[]
  profile   UserProfile?

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Order {
  id        Int    @id @default(autoincrement())
  userId    Int
  user      User   @relation(fields: [userId], references: [id])

  items     OrderItem[]
  status    String @default("pending")

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model OrderItem {
  id        Int   @id @default(autoincrement())
  orderId   Int
  order     Order @relation(fields: [orderId], references: [id], onDelete: Cascade)

  productId Int
  quantity  Int
  price     Decimal
}
```

**ORM Anti-Patterns**
- Lazy-loading in loops (causes N+1)
- Loading entire related collections when you need one
- Skipping .select() to load unnecessary fields
- Using ORMs for complex analytical queries (use raw SQL)

## SQL vs NoSQL Decision Framework

**Use Relational (PostgreSQL, MySQL)**
- Complex relationships and joins
- Strong consistency requirements
- ACID transactions critical
- Unknown query patterns
- Data integrity paramount
- Large teams (structured, predictable)

**Use NoSQL (MongoDB, DynamoDB, Firestore)**
- Horizontal scaling at massive scale (>10M documents)
- Flexible schema (rapidly evolving)
- Unstructured or semi-structured data
- High-volume read-only workloads
- Known query patterns (query optimization)
- Real-time updates and subscriptions

Most web applications should start with PostgreSQL.

## Connection Pooling

**Node.js Connection Pool Pattern**
```javascript
// Prisma handles pooling automatically
const prisma = new PrismaClient();
// Default: 10 connections per pool

// Connection pool exhaustion - common issue
// Solution: Use connection limits
const prisma = new PrismaClient({
  datasources: {
    db: {
      url: process.env.DATABASE_URL + '?connection_limit=5'
    }
  }
});

// Serverless: Use PrismaClient carefully
// Each Lambda invocation creates new connection
// Use Prisma Data Proxy or RDS Proxy for connection pooling
```

## Transactions & ACID Properties

**ACID Breakdown**
- **Atomicity**: All or nothing (entire transaction succeeds or fails)
- **Consistency**: Database moves from valid state to valid state
- **Isolation**: Concurrent transactions don't interfere
- **Durability**: Committed data survives failures

```javascript
// Prisma transaction
const transfer = await prisma.$transaction(async (tx) => {
  const sender = await tx.account.update({
    where: { id: senderId },
    data: { balance: { decrement: amount } }
  });

  const receiver = await tx.account.update({
    where: { id: receiverId },
    data: { balance: { increment: amount } }
  });

  return { sender, receiver };
});
// If either update fails, both rollback automatically
```

## Soft Deletes vs Hard Deletes

**Hard Delete** (default)
- Permanently remove record
- Cannot recover
- Simplifies queries
- Good for: GDPR compliance, PII, temporary data

**Soft Delete** (logical delete)
- Mark as deleted with flag/timestamp
- Keep data for audit trail
- Requires WHERE clauses to filter deleted records
- Good for: Financial records, user data, audit requirements

```sql
-- Soft delete pattern
ALTER TABLE users ADD COLUMN deleted_at TIMESTAMP;

-- Query active records
SELECT * FROM users WHERE deleted_at IS NULL;

-- Restore
UPDATE users SET deleted_at = NULL WHERE id = 1;

-- Ensure unique constraints work with soft deletes
CREATE UNIQUE INDEX idx_users_email_active ON users(email)
WHERE deleted_at IS NULL;
```

## Timestamps: created_at & updated_at

**Standard Pattern**
```sql
ALTER TABLE users ADD COLUMN created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP;
ALTER TABLE users ADD COLUMN updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP;

-- Trigger to auto-update updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = CURRENT_TIMESTAMP;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_users_updated_at
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION update_updated_at_column();
```

Why timestamps matter:
- Audit trail
- Detecting stale data
- Conflict resolution in distributed systems
- API filtering (only fetch recently updated records)

## Database Security

**Principle of Least Privilege**
```sql
-- Create read-only application user
CREATE ROLE app_readonly WITH LOGIN PASSWORD 'secure_password';
GRANT CONNECT ON DATABASE mydb TO app_readonly;
GRANT USAGE ON SCHEMA public TO app_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_readonly;

-- Create read-write application user
CREATE ROLE app_readwrite WITH LOGIN PASSWORD 'secure_password';
GRANT CONNECT ON DATABASE mydb TO app_readwrite;
GRANT USAGE ON SCHEMA public TO app_readwrite;
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO app_readwrite;

-- Never use root/admin account in application
```

**Parameterized Queries**
```javascript
// DANGEROUS: SQL injection vulnerability
const user = await prisma.$queryRaw(
  `SELECT * FROM users WHERE email = '${email}'`
);

// SAFE: Parameterized (Prisma does this automatically)
const user = await prisma.user.findUnique({ where: { email } });

// SAFE: Raw query with parameters
const user = await prisma.$queryRaw`
  SELECT * FROM users WHERE email = ${email}
`;
```

## Caching with Redis

**Cache-Aside Pattern**
```javascript
async function getUserWithCache(userId) {
  // Check cache first
  const cached = await redis.get(`user:${userId}`);
  if (cached) return JSON.parse(cached);

  // Cache miss - fetch from database
  const user = await prisma.user.findUnique({ where: { id: userId } });

  // Store in cache with TTL (30 minutes)
  await redis.setex(`user:${userId}`, 1800, JSON.stringify(user));

  return user;
}

// Invalidate cache on update
await prisma.user.update({
  where: { id: userId },
  data: { name: newName }
});
await redis.del(`user:${userId}`);
```

**Cache Invalidation Strategies**
- TTL: Auto-expire (safest, simple)
- Event-based: Invalidate on database write (real-time, complex)
- Hybrid: TTL + event invalidation

## Pagination Patterns

**Offset Pagination** (simple but inefficient at scale)
```javascript
const page = req.query.page || 1;
const limit = 20;
const offset = (page - 1) * limit;

const [users, total] = await Promise.all([
  prisma.user.findMany({ skip: offset, take: limit }),
  prisma.user.count()
]);

// Problem: Offset 1,000,000 scans 1M rows before returning results
```

**Cursor-Based Pagination** (efficient, use for large datasets)
```javascript
// First page
const users = await prisma.user.findMany({
  take: 20,
  orderBy: { id: 'asc' }
});

// Next page: use last item as cursor
const lastId = users[users.length - 1].id;
const nextPage = await prisma.user.findMany({
  skip: 1, // Skip cursor itself
  cursor: { id: lastId },
  take: 20,
  orderBy: { id: 'asc' }
});
// Always O(1) regardless of page number
```

## Key Takeaways

1. **Normalize by default**, denormalize by measurement
2. **Index strategically**, avoid premature optimization
3. **Eager load related data**, prevent N+1 queries
4. **Use transactions for multi-step operations**
5. **Cache frequently-read, rarely-changed data**
6. **Parameterize all queries**, never concatenate SQL
7. **Monitor with EXPLAIN ANALYZE** before complaining about speed
8. **Choose PostgreSQL unless you have a specific reason not to**
9. **Soft delete sensitive data**, hard delete when safe
10. **Test migrations in staging** before production deployment
