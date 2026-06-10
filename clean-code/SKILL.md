---
name: clean-code
description: Master the art of writing clean, maintainable, and high-quality code for web applications. Use this skill whenever writing or reviewing code—it covers SOLID principles, DRY methodology, naming conventions, component architecture, error handling patterns, TypeScript best practices, anti-pattern avoidance, testing mindset, and refactoring techniques. Apply these principles to improve code quality, reduce bugs, enable easier maintenance, and make collaboration smoother.
---

# Clean & Effective Code for Web Applications

## Why Clean Code Matters

Clean code isn't about style preferences—it's about **communicating intent** to future developers (including yourself). Every hour spent writing clear, maintainable code saves 10 hours of debugging and refactoring later. This skill teaches you to write code that other humans can understand, modify, and extend without fear.

---

## SOLID Principles

SOLID is a set of five principles that make software more understandable, flexible, and maintainable.

### S: Single Responsibility Principle (SRP)

**A module, class, or function should have only one reason to change.**

*Why:* Changes to one responsibility shouldn't break unrelated functionality. Easier to test, reuse, and reason about.

**Bad:**
```javascript
// UserService handles both user logic AND API calls
class UserService {
  getUser(id) { /* fetch + transform + validate */ }
  saveUser(user) { /* validate + format + HTTP POST */ }
  sendWelcomeEmail(email) { /* email logic */ }
  generateReport(users) { /* CSV generation */ }
}
```

**Good:**
```javascript
// Each class owns one concern
class UserRepository {
  getUser(id) { /* database fetch */ }
  saveUser(user) { /* database persist */ }
}

class UserValidator {
  validate(user) { /* validation rules */ }
}

class EmailService {
  sendWelcomeEmail(email) { /* email delivery */ }
}
```

### O: Open/Closed Principle (OCP)

**Open for extension, closed for modification.** Add new features without changing existing code.

**Bad:**
```javascript
// Adding new payment method requires modifying PaymentProcessor
class PaymentProcessor {
  processPayment(method, amount) {
    if (method === 'card') { /* card logic */ }
    else if (method === 'paypal') { /* paypal logic */ }
    // Adding crypto? Modify this function.
  }
}
```

**Good:**
```javascript
// Define interface, implement strategies
class PaymentProcessor {
  constructor(strategy) { this.strategy = strategy; }
  process(amount) { return this.strategy.execute(amount); }
}

class CardPayment { execute(amount) { /* card */ } }
class PayPalPayment { execute(amount) { /* paypal */ } }
class CryptoPayment { execute(amount) { /* crypto */ } }
// New payment methods just add a new class
```

### L: Liskov Substitution Principle (LSP)

**Subtypes must be substitutable for their base types without breaking behavior.**

**Bad:**
```javascript
class Bird {
  fly() { return 'flying'; }
}

class Penguin extends Bird {
  fly() { throw new Error('Penguins cannot fly'); } // Breaks contract
}
```

**Good:**
```javascript
class Bird { move() { /* abstract */ } }
class Sparrow extends Bird { move() { return 'flying'; } }
class Penguin extends Bird { move() { return 'swimming'; } }
// Both fulfill the Bird contract
```

### I: Interface Segregation Principle (ISP)

**Clients shouldn't depend on interfaces they don't use.**

**Bad:**
```javascript
// Component forced to implement unused methods
class Worker {
  work() { /* implement */ }
  manage() { /* implement */ }
  plan() { /* implement */ }
}

class Developer extends Worker {
  manage() { return 'N/A'; } // Forced to implement
  plan() { return 'N/A'; }
}
```

**Good:**
```javascript
// Segregate into focused interfaces
class Developer {
  work() { /* implementation */ }
}

class Manager {
  work() { /* implementation */ }
  manage() { /* implementation */ }
  plan() { /* implementation */ }
}
```

### D: Dependency Inversion Principle (DIP)

**Depend on abstractions, not concrete implementations.**

**Bad:**
```javascript
class UserController {
  constructor() {
    this.db = new PostgresDatabase(); // Tight coupling
  }
}
```

**Good:**
```javascript
class UserController {
  constructor(database) {
    this.database = database; // Depends on abstraction
  }
}
// Inject PostgresDatabase, MySQLDatabase, or MockDatabase as needed
```

---

## DRY: Don't Repeat Yourself

**Write code once. Reuse everywhere else.**

The cost of DRY is the cognitive burden of abstraction. Only abstract when:
- Logic is repeated in 2+ places
- Changes to that logic should propagate everywhere
- The abstraction clearly represents a single concept

**Bad (repeated logic):**
```javascript
function getAdminUsers(users) {
  return users.filter(u => u.role === 'admin').map(u => ({
    id: u.id, name: u.name, email: u.email
  }));
}

function getModeratorUsers(users) {
  return users.filter(u => u.role === 'moderator').map(u => ({
    id: u.id, name: u.name, email: u.email
  }));
}
```

**Good (abstracted):**
```javascript
function filterByRole(users, role) {
  return users.filter(u => u.role === role);
}

function toSafeUser(user) {
  return { id: user.id, name: user.name, email: user.email };
}

const getAdminUsers = (users) => filterByRole(users, 'admin').map(toSafeUser);
const getModeratorUsers = (users) => filterByRole(users, 'moderator').map(toSafeUser);
```

---

## Naming Conventions

**Names should reveal intent immediately.** If you need a comment to explain a variable, the name is wrong.

### Variables
```javascript
// Bad
const d = new Date();
const hl = [];
const c = user.calc();

// Good
const createdAt = new Date();
const highlightedItems = [];
const totalCost = user.calculateTotalCost();
```

### Functions
Use verbs. Be specific about what they do.
```javascript
// Bad
function data() { /* fetch users */ }
function process(x) { /* filter invalid items */ }

// Good
function fetchActiveUsers() { /* ... */ }
function filterInvalidItems(items) { /* ... */ }
```

### Components (React/Vue)
Use descriptive names. Avoid generic names like `Box`, `Container`, `Item`.
```javascript
// Bad
<Component />
<Wrapper>

// Good
<UserProfileCard />
<AuthenticationLayout>
<CheckoutForm />
```

### Files & Directories
Match the primary export. Use kebab-case for files, PascalCase for React components.
```
src/
  components/UserCard.jsx
  hooks/useAuthContext.js
  utils/format-currency.js
  pages/checkout-page.jsx
```

---

## Function Design

### Keep Functions Small

**One function = one job.** If you can't summarize it in one sentence, it's doing too much.

**Bad:**
```javascript
function handleUserUpdate(userId, updates) {
  // Validation
  if (!updates.email || updates.email.length === 0) throw new Error('Invalid email');

  // Fetch user
  const user = fetchUserFromDB(userId);

  // Merge updates
  const updated = { ...user, ...updates };

  // Permission check
  if (!currentUser.isAdmin && currentUser.id !== userId) throw new Error('Unauthorized');

  // Save to DB
  saveUserToDb(updated);

  // Log activity
  logActivity('user_updated', userId);

  // Send notification
  sendNotification(user.email, 'Your profile was updated');

  return updated;
}
```

**Good:**
```javascript
function updateUser(userId, updates) {
  validateUserUpdates(updates);
  ensureUserCanUpdate(currentUser, userId);

  const user = fetchUserFromDB(userId);
  const updated = mergeUpdates(user, updates);

  saveUserToDb(updated);
  notifyUserOfChanges(updated);

  return updated;
}

// Helper functions, each with single responsibility
function validateUserUpdates(updates) { /* ... */ }
function ensureUserCanUpdate(actor, userId) { /* ... */ }
function mergeUpdates(user, updates) { /* ... */ }
function notifyUserOfChanges(user) { /* ... */ }
```

### Prefer Pure Functions

A pure function always returns the same output for the same input and has no side effects.

**Bad (impure):**
```javascript
let totalCost = 0;

function addToCart(item) {
  totalCost += item.price; // Modifies external state
  cart.push(item);
  saveToDB(); // Side effect
  return totalCost;
}
```

**Good (pure):**
```javascript
function calculateCartTotal(items) {
  return items.reduce((sum, item) => sum + item.price, 0);
}

function addItemToCart(cart, item) {
  return [...cart, item]; // Returns new array
}

// Side effects isolated
function commitCartChanges(cart) {
  saveToDB(cart);
}
```

### Limit Parameters (Max 3-4)

More than 4 parameters signals the function is doing too much or needs refactoring.

**Bad:**
```javascript
function createUser(name, email, age, country, timezone, preferences) { }
```

**Good:**
```javascript
function createUser(userInfo) {
  // userInfo = { name, email, age, country, timezone, preferences }
}

// Or use builder pattern for complex objects
const user = new UserBuilder()
  .withName('John')
  .withEmail('john@example.com')
  .withPreferences({ darkMode: true })
  .build();
```

---

## Component Architecture (Frontend)

### Smart vs Dumb Components

**Dumb (Presentational) Components:**
- Receive all data via props
- No API calls or business logic
- Pure functions (same props = same render)
- Highly reusable

**Smart (Container) Components:**
- Manage state and side effects
- Fetch data and handle business logic
- Connect to stores/context
- Less reusable, more domain-specific

**Bad (logic everywhere):**
```javascript
function UserProfile() {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch('/api/user').then(r => r.json()).then(setUser);
  }, []);

  return (
    <div className="profile">
      <img src={user?.avatar} />
      <h1>{user?.name}</h1>
    </div>
  );
}
```

**Good (separated concerns):**
```javascript
// Smart component (container)
function UserProfileContainer() {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetchUser().then(setUser);
  }, []);

  return user ? <UserProfileDisplay user={user} /> : <LoadingSpinner />;
}

// Dumb component (presentational)
function UserProfileDisplay({ user }) {
  return (
    <div className="profile">
      <img src={user.avatar} alt={user.name} />
      <h1>{user.name}</h1>
    </div>
  );
}
```

### Composition Over Props Drilling

Avoid passing props through many layers. Use composition or context.

**Bad (prop drilling):**
```javascript
function App() {
  const [theme, setTheme] = useState('light');
  return <Page theme={theme} />;
}

function Page({ theme }) {
  return <Header theme={theme} />;
}

function Header({ theme }) {
  return <Nav theme={theme} />;
}

function Nav({ theme }) {
  return <Button theme={theme} />;
}
```

**Good (composition):**
```javascript
function App() {
  return (
    <ThemeProvider>
      <Page />
    </ThemeProvider>
  );
}

function Button() {
  const { theme } = useTheme(); // Access directly
  return <button className={theme}>Click me</button>;
}
```

---

## Error Handling Patterns

### Use Try/Catch for Async Operations

```javascript
async function fetchUserData(userId) {
  try {
    const response = await fetch(`/api/users/${userId}`);

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }

    return await response.json();
  } catch (error) {
    console.error('Failed to fetch user:', error);
    throw new UserFetchError(`Could not fetch user ${userId}`, { cause: error });
  }
}
```

### Result Type Pattern (TypeScript)

Explicit error handling without throwing:

```typescript
type Result<T> = { ok: true; value: T } | { ok: false; error: string };

function parseJSON(text: string): Result<unknown> {
  try {
    return { ok: true, value: JSON.parse(text) };
  } catch (error) {
    return { ok: false, error: error.message };
  }
}

// Usage
const result = parseJSON(someString);
if (result.ok) {
  console.log(result.value);
} else {
  console.error(result.error);
}
```

### React Error Boundaries

Catch errors in component trees:

```javascript
class ErrorBoundary extends React.Component {
  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error);
  }

  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong</h1>;
    }
    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <UserProfile />
</ErrorBoundary>
```

---

## Code Comments: When and How

**Don't comment the obvious.** Comments should explain *why*, not *what*.

**Bad comments:**
```javascript
// Increment i
i++;

// Check if user is admin
if (user.role === 'admin') { }

// Loop through users
for (const user of users) { }
```

**Good comments:**
```javascript
// We sort in reverse to show most recent first, matching user expectations
const recentItems = items.sort((a, b) => b.date - a.date);

// Cache this value for 5 minutes to avoid hammering the external API
const cachedResult = memoize(expensiveApiCall, { ttl: 5 * 60 * 1000 });

// HACK: The payment API sometimes returns 200 with error in the body.
// See ticket #4521—waiting for vendor fix.
if (response.ok && response.body.error) {
  throw new PaymentError(response.body.error);
}
```

**Use JSDoc for APIs:**
```javascript
/**
 * Calculate the total cost of items in a cart.
 * @param {Array<{ price: number }>} items - Items with prices
 * @param {number} taxRate - Tax rate as decimal (e.g., 0.08 for 8%)
 * @returns {number} Total cost including tax
 */
function calculateTotal(items, taxRate) {
  const subtotal = items.reduce((sum, item) => sum + item.price, 0);
  return subtotal * (1 + taxRate);
}
```

---

## Common Anti-Patterns to Avoid

### Callback Hell (Pyramid of Doom)

**Bad:**
```javascript
getUser(id, function(err, user) {
  if (err) handleError(err);
  else {
    getOrders(user.id, function(err, orders) {
      if (err) handleError(err);
      else {
        getOrderDetails(orders[0].id, function(err, details) {
          if (err) handleError(err);
          else {
            processPayment(details, function(err, result) {
              if (err) handleError(err);
              else console.log(result);
            });
          }
        });
      }
    });
  }
});
```

**Good (use async/await):**
```javascript
async function processUserOrder(id) {
  try {
    const user = await getUser(id);
    const orders = await getOrders(user.id);
    const details = await getOrderDetails(orders[0].id);
    const result = await processPayment(details);
    console.log(result);
  } catch (error) {
    handleError(error);
  }
}
```

### Prop Drilling

See the component architecture section above for composition patterns.

### God Objects

An object that knows or does too much.

**Bad:**
```javascript
class User {
  constructor(data) { this.data = data; }
  validate() { /* 50 lines */ }
  save() { /* 30 lines */ }
  sendEmail() { /* 40 lines */ }
  generateReport() { /* 60 lines */ }
  calculateMetrics() { /* 50 lines */ }
  // ... 300+ lines total
}
```

**Good (split responsibilities):**
```javascript
class User { /* data + basic operations */ }
class UserValidator { validate(user) { /* ... */ } }
class UserRepository { save(user) { /* ... */ } }
class EmailService { send(user) { /* ... */ } }
class UserReporter { generate(user) { /* ... */ } }
```

---

## TypeScript Best Practices

### Avoid `any`

`any` disables type safety. Use `unknown` or more specific types.

**Bad:**
```typescript
function process(data: any) {
  return data.property.nested.value; // No type checking
}
```

**Good:**
```typescript
interface DataShape {
  property: { nested: { value: string } };
}

function process(data: DataShape) {
  return data.property.nested.value; // Type safe
}

// Or use unknown when type is truly unknown
function process(data: unknown) {
  if (typeof data === 'object' && data !== null && 'property' in data) {
    // Now TypeScript knows it's safe
  }
}
```

### Use Discriminated Unions for Type Safety

```typescript
// Bad: Optional properties create confusion
interface Response {
  status: string;
  data?: unknown;
  error?: string;
}

// Good: Discriminated union is unambiguous
type Response =
  | { status: 'success'; data: User[] }
  | { status: 'error'; error: string }
  | { status: 'loading' };

function handleResponse(response: Response) {
  switch (response.status) {
    case 'success':
      console.log(response.data); // TypeScript knows data exists
      break;
    case 'error':
      console.error(response.error); // TypeScript knows error exists
      break;
  }
}
```

### Leverage Generics for Reusability

```typescript
// Generic function works with any type
function fetchResource<T>(url: string): Promise<T> {
  return fetch(url).then(r => r.json() as T);
}

const users = await fetchResource<User[]>('/api/users');
const config = await fetchResource<Config>('/api/config');
```

---

## Testing Mindset

Write testable code from the start. Testability is a sign of good design.

### Dependency Injection

```javascript
// Hard to test: creates its own dependencies
class UserService {
  constructor() {
    this.db = new Database(); // Tightly coupled
  }

  getUser(id) { return this.db.find(id); }
}

// Easy to test: accepts dependencies
class UserService {
  constructor(database) {
    this.database = database;
  }

  getUser(id) { return this.database.find(id); }
}

// Test
const mockDb = { find: jest.fn().mockResolvedValue({ id: 1, name: 'John' }) };
const service = new UserService(mockDb);
const user = await service.getUser(1); // Can control the database
```

### Keep Logic Out of Components

```javascript
// Hard to test: logic inside React component
function UserForm({ onSave }) {
  const [email, setEmail] = useState('');
  const [error, setError] = useState('');

  const handleSubmit = () => {
    if (!email.includes('@')) {
      setError('Invalid email');
      return;
    }
    onSave(email);
  };

  return <form onSubmit={handleSubmit}>{/* ... */}</form>;
}

// Easy to test: extract validation logic
export function validateEmail(email) {
  return email.includes('@');
}

// Then test the pure function
test('validateEmail', () => {
  expect(validateEmail('user@example.com')).toBe(true);
  expect(validateEmail('invalid')).toBe(false);
});
```

---

## Performance Considerations

### Avoid Premature Optimization

Don't optimize before profiling. Measure first.

```javascript
// DON'T do this without proof it's slow
const memoizedExpensiveCalc = useMemo(() => {
  return items.filter(x => x.active);
}, [items]);

// Instead: profile, find the bottleneck, THEN optimize
```

### Know the Traps

**Re-renders in React:**
```javascript
// Bad: creates new function on every render
<UserList onItemClick={() => handleClick(item.id)} />

// Good: stable reference
const handleItemClick = useCallback((id) => {
  // ...
}, []);
```

**Object comparisons:**
```javascript
// Bad: new object on every render, always different
const style = { color: 'blue' }; // <-- new object
<Component style={style} /> // Triggers re-render

// Good: stable reference
const style = useMemo(() => ({ color: 'blue' }), []);
```

---

## Code Review Checklist Mindset

When reviewing code (or your own), ask:

- **Clarity:** Can I understand this without a comment?
- **Testability:** Could I write a test for this easily?
- **Reusability:** Could this function/component be used elsewhere?
- **Error Handling:** What happens when things fail?
- **Performance:** Any obvious inefficiencies or unnecessary renders?
- **Dependencies:** Are all dependencies properly injected?
- **SOLID:** Does it follow single responsibility?
- **Naming:** Are names clear and descriptive?
- **Side Effects:** Are they isolated and necessary?

---

## Refactoring Techniques

### Extract Method
Pull repeated logic into its own function.

**Before:**
```javascript
function generateReport(users) {
  const activeUsers = users.filter(u => !u.deleted && u.verified);
  const report = activeUsers.map(u => ({
    name: u.name,
    email: u.email,
    joinedAt: u.createdAt
  }));
  return report;
}
```

**After:**
```javascript
function generateReport(users) {
  return getActiveUsers(users).map(toReportRow);
}

function getActiveUsers(users) {
  return users.filter(u => !u.deleted && u.verified);
}

function toReportRow(user) {
  return { name: user.name, email: user.email, joinedAt: user.createdAt };
}
```

### Replace Conditional with Polymorphism
Use classes/functions instead of if/else chains.

**Before:**
```javascript
function calculatePrice(item, userType) {
  if (userType === 'premium') return item.price * 0.8;
  if (userType === 'vip') return item.price * 0.6;
  return item.price;
}
```

**After:**
```javascript
const pricingStrategies = {
  premium: (price) => price * 0.8,
  vip: (price) => price * 0.6,
  standard: (price) => price
};

function calculatePrice(item, userType) {
  return pricingStrategies[userType](item.price);
}
```

---

## Practical Example: Before & After

**Before (messy):**
```javascript
function handleFormSubmit(e, form, user) {
  e.preventDefault();
  let isValid = true;
  let errorMessage = '';

  if (!form.email || form.email.length === 0) {
    isValid = false;
    errorMessage = 'Email is required';
  } else if (!form.email.includes('@')) {
    isValid = false;
    errorMessage = 'Invalid email format';
  }

  if (!form.password || form.password.length < 8) {
    isValid = false;
    errorMessage = 'Password must be at least 8 characters';
  }

  if (isValid) {
    fetch('/api/auth/register', {
      method: 'POST',
      body: JSON.stringify({ email: form.email, password: form.password })
    })
    .then(r => r.json())
    .then(data => {
      localStorage.setItem('token', data.token);
      window.location.href = '/dashboard';
    })
    .catch(err => {
      alert('Registration failed: ' + err.message);
    });
  } else {
    alert(errorMessage);
  }
}
```

**After (clean):**
```typescript
// Pure validation function (testable, reusable)
function validateRegistration(email: string, password: string): Result<null> {
  if (!email) return { ok: false, error: 'Email is required' };
  if (!email.includes('@')) return { ok: false, error: 'Invalid email' };
  if (password.length < 8) return { ok: false, error: 'Password too short' };
  return { ok: true, value: null };
}

// Service layer (dependency injected, testable)
class AuthService {
  constructor(private api: ApiClient, private storage: TokenStorage) {}

  async register(email: string, password: string): Promise<AuthResult> {
    const validation = validateRegistration(email, password);
    if (!validation.ok) {
      return { ok: false, error: validation.error };
    }

    try {
      const response = await this.api.post('/auth/register', { email, password });
      await this.storage.setToken(response.token);
      return { ok: true, value: response };
    } catch (error) {
      return { ok: false, error: 'Registration failed' };
    }
  }
}

// React component (focused on UI, testable)
function RegisterForm() {
  const [formData, setFormData] = useState({ email: '', password: '' });
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(false);
  const auth = useAuth(); // Injected service

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);

    const result = await auth.register(formData.email, formData.password);

    if (result.ok) {
      navigate('/dashboard');
    } else {
      setError(result.error);
    }

    setLoading(false);
  };

  return (
    <form onSubmit={handleSubmit}>
      <Input value={formData.email} onChange={(e) => setFormData({ ...formData, email: e.target.value })} />
      <Input type="password" value={formData.password} onChange={(e) => setFormData({ ...formData, password: e.target.value })} />
      {error && <ErrorMessage>{error}</ErrorMessage>}
      <Button type="submit" disabled={loading}>Register</Button>
    </form>
  );
}
```

Key improvements:
- Validation is a pure function (testable, reusable)
- API logic is in a service (can swap implementations, testable)
- Component is focused on rendering (doesn't know about HTTP or tokens)
- Error handling is explicit and typed
- Clear separation of concerns

---

## Key Takeaways

1. **Clarity over cleverness.** Code is read far more often than it's written.
2. **One responsibility per function/component.** If you can't describe it in one sentence, split it.
3. **Isolate side effects.** Keep pure logic separate from I/O, API calls, and state mutations.
4. **Make impossible states impossible.** Use TypeScript types, discriminated unions, and structure to prevent bugs at compile time.
5. **Test-driven thinking.** If code is hard to test, it's probably hard to understand and maintain.
6. **Name things well.** Spend the extra 30 seconds on a better variable name.
7. **Refactor continuously.** Clean code is a process, not a destination. Review and improve incrementally.

Use this skill whenever writing or reviewing code to ensure quality, maintainability, and long-term sustainability.
