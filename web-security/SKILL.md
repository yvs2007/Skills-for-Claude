---
name: web-security
description: Essential reference for securing web applications. Use this skill ALWAYS when security is mentioned, relevant to web development tasks, or whenever implementing authentication, handling user input, preventing vulnerabilities (OWASP Top 10, XSS, CSRF, SQL injection), managing API security, configuring HTTP headers, handling passwords, or building secure web systems. Covers practical Node.js/Express examples with clear vulnerability prevention patterns.
---

# Web Application Security

Building secure web applications requires understanding common attack vectors and implementing proven defense mechanisms. This skill covers the practical security practices every web developer must know.

## OWASP Top 10 Vulnerabilities

The OWASP Top 10 represents the most critical web application security risks. Understanding and preventing these is foundational.

### 1. Broken Access Control
**Problem**: Users access resources or functions they shouldn't.

**Prevention**:
- Implement role-based access control (RBAC)
- Check permissions on every protected route
- Use middleware to enforce authorization

```javascript
// Express middleware for RBAC
const authorize = (requiredRole) => {
  return (req, res, next) => {
    if (!req.user || !req.user.roles.includes(requiredRole)) {
      return res.status(403).json({ error: 'Forbidden' });
    }
    next();
  };
};

app.delete('/users/:id', authenticate, authorize('admin'), (req, res) => {
  // Only admins can delete users
  User.deleteOne({ _id: req.params.id });
  res.json({ success: true });
});
```

### 2. Cryptographic Failures
**Problem**: Sensitive data exposed due to weak encryption or transmission over unencrypted channels.

**Prevention**:
- Always use HTTPS/TLS in production
- Encrypt sensitive data at rest
- Never log passwords or tokens
- Use secure hashing for passwords (bcrypt, argon2)

```javascript
const bcrypt = require('bcrypt');

// Hashing passwords with bcrypt (salt rounds = 12 is standard)
async function hashPassword(password) {
  const salt = await bcrypt.genSalt(12);
  return bcrypt.hash(password, salt);
}

// Comparing during login
async function verifyPassword(password, hash) {
  return bcrypt.compare(password, hash);
}

// Store hash in database, never the plain password
const user = await User.create({
  email: req.body.email,
  passwordHash: await hashPassword(req.body.password)
});
```

### 3. Injection (SQL, Command, NoSQL)
**Problem**: Unsanitized input allows attackers to execute arbitrary code or queries.

**Prevention**:
- Use parameterized queries/prepared statements
- Never concatenate user input into queries
- Validate and sanitize all inputs

```javascript
// VULNERABLE - never do this
const query = `SELECT * FROM users WHERE email = '${req.body.email}'`;
db.query(query);

// SECURE - use parameterized queries
const query = 'SELECT * FROM users WHERE email = ?';
db.query(query, [req.body.email]);

// For MongoDB, use schema validation
const userSchema = new Schema({
  email: { type: String, required: true, lowercase: true },
  name: { type: String, trim: true }
});
```

### 4. Insecure Design
**Problem**: Missing security controls in the architecture and design phase.

**Prevention**:
- Design security into applications from the start
- Use threat modeling
- Implement secure authentication flows
- Apply principle of least privilege

### 5. Security Misconfiguration
**Problem**: Default credentials, unnecessary services enabled, outdated dependencies.

**Prevention**:
- Remove default credentials and unnecessary features
- Keep dependencies updated
- Configure security headers properly
- Use environment-specific configurations

```javascript
// .env (never commit this)
DATABASE_URL=postgresql://user:pass@localhost/db
JWT_SECRET=your-secret-key-here
NODE_ENV=production

// config.js
require('dotenv').config();
module.exports = {
  database: process.env.DATABASE_URL,
  jwtSecret: process.env.JWT_SECRET,
  nodeEnv: process.env.NODE_ENV
};
```

### 6. Vulnerable and Outdated Components
**Problem**: Using libraries with known security vulnerabilities.

**Prevention**:
- Regularly audit dependencies: `npm audit`
- Update packages promptly: `npm update`
- Use tools like Snyk or Dependabot
- Monitor for security advisories

```bash
# Check for vulnerabilities
npm audit

# Fix automatically
npm audit fix

# View detailed vulnerability info
npm audit --verbose
```

### 7. Authentication Failures
**Problem**: Weak authentication allows account takeover.

**Prevention**:
- Implement strong password requirements
- Use multi-factor authentication (MFA)
- Hash passwords with bcrypt/argon2
- Implement rate limiting on login endpoints

### 8. Data Integrity Failures
**Problem**: Untrusted data sources, missing validation.

**Prevention**:
- Validate all input data with schemas
- Verify data integrity with signatures
- Use HTTPS to prevent man-in-the-middle attacks

### 9. Logging and Monitoring Failures
**Problem**: No visibility into security events.

**Prevention**:
- Log authentication attempts, errors, and sensitive operations
- Monitor for suspicious patterns
- Alert on critical events
- Never log sensitive data (passwords, tokens, PII)

```javascript
// Safe logging
const logger = require('winston');

logger.info('User login attempt', {
  userId: user.id,
  timestamp: new Date(),
  ip: req.ip
});

// NEVER do this
logger.info('User logged in', {
  password: req.body.password, // WRONG
  token: jwt // WRONG
});
```

### 10. Server-Side Request Forgery (SSRF)
**Problem**: Application makes requests to attacker-controlled URLs.

**Prevention**:
- Validate and whitelist URLs before making requests
- Never allow user input directly in URL construction
- Disable dangerous protocols (file://, gopher://)

## Authentication & Authorization

### JWT (JSON Web Tokens)

```javascript
const jwt = require('jsonwebtoken');

// Generate token after login verification
const token = jwt.sign(
  { userId: user.id, email: user.email },
  process.env.JWT_SECRET,
  { expiresIn: '24h', algorithm: 'HS256' }
);

// Middleware to verify token
const authenticate = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'No token' });

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    res.status(403).json({ error: 'Invalid token' });
  }
};
```

### OAuth 2.0 & OpenID Connect
Use established OAuth providers (Google, GitHub) for authentication rather than building your own. This offloads security to specialized providers.

### Sessions
For server-rendered apps, use secure session handling:

```javascript
const session = require('express-session');
const RedisStore = require('connect-redis').default;

app.use(session({
  store: new RedisStore({ client: redisClient }),
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: true,        // HTTPS only
    httpOnly: true,      // No JavaScript access
    sameSite: 'strict',  // CSRF protection
    maxAge: 3600000      // 1 hour
  }
}));
```

## Input Validation & Sanitization

### XSS (Cross-Site Scripting) Prevention

```javascript
// Use a library for escaping HTML
const DOMPurify = require('isomorphic-dompurify');

// Sanitize user input before storing or rendering
const cleanInput = DOMPurify.sanitize(userInput, {
  ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a'],
  ALLOWED_ATTR: ['href']
});

// Use templating engines that auto-escape by default
// Handlebars/EJS/Nunjucks escape by default: {{ variable }}
// Force escaping in React: React elements escape content automatically
```

### CSRF (Cross-Site Request Forgery) Prevention

```javascript
const csrf = require('csurf');
const cookieParser = require('cookie-parser');

app.use(cookieParser());
app.use(csrf({ cookie: true }));

// In forms, include the token
app.get('/form', (req, res) => {
  res.send(`<form action="/submit" method="POST">
    <input type="hidden" name="_csrf" value="${req.csrfToken()}">
    <input type="text" name="data">
    <button type="submit">Submit</button>
  </form>`);
});

// Automatically validated by middleware on POST/PUT/DELETE
app.post('/submit', (req, res) => {
  // CSRF token was verified by middleware
  res.json({ success: true });
});
```

### Input Validation with Joi

```javascript
const Joi = require('joi');

const userSchema = Joi.object({
  email: Joi.string().email().required(),
  password: Joi.string().min(12).required(),
  name: Joi.string().max(100),
  age: Joi.number().integer().min(0).max(150)
});

app.post('/register', (req, res) => {
  const { error, value } = userSchema.validate(req.body);
  if (error) return res.status(400).json({ error: error.details });

  // value contains validated data
  createUser(value);
});
```

## Secure HTTP Headers

Implement security headers to instruct browsers on security policies:

```javascript
const helmet = require('helmet');

app.use(helmet()); // Sets sensible defaults

// Or configure individually
app.use(helmet.contentSecurityPolicy({
  directives: {
    defaultSrc: ["'self'"],
    scriptSrc: ["'self'", "'unsafe-inline'"],  // Avoid unsafe-inline in production
    styleSrc: ["'self'", 'fonts.googleapis.com'],
    imgSrc: ["'self'", 'data:', 'https:']
  }
}));

app.use(helmet.hsts({
  maxAge: 31536000,           // 1 year in seconds
  includeSubDomains: true,
  preload: true
}));

app.use(helmet.frameguard({ action: 'deny' })); // X-Frame-Options: DENY
app.use(helmet.referrerPolicy({ policy: 'no-referrer' }));
app.use(helmet.noSniff());    // X-Content-Type-Options: nosniff
```

Key headers:
- **CSP**: Controls what resources can load
- **HSTS**: Force HTTPS
- **X-Frame-Options**: Prevent clickjacking
- **X-Content-Type-Options**: Prevent MIME-sniffing

## HTTPS/TLS Best Practices

- Always use HTTPS in production
- Use TLS 1.2 or higher
- Enable HSTS with preload
- Use modern cipher suites
- Get certificates from Let's Encrypt (free) or other CAs
- Renew certificates before expiration

```javascript
const https = require('https');
const fs = require('fs');
const express = require('express');

const app = express();

const options = {
  key: fs.readFileSync('/path/to/private-key.pem'),
  cert: fs.readFileSync('/path/to/certificate.pem')
};

https.createServer(options, app).listen(443);
```

## Secrets Management

**Never hardcode secrets.** Use environment variables:

```javascript
// WRONG
const dbPassword = 'MyPassword123';
const apiKey = 'sk-1234567890abcdef';

// CORRECT - use .env file (not in git)
require('dotenv').config();
const dbPassword = process.env.DB_PASSWORD;
const apiKey = process.env.API_KEY;

// In .env (add to .gitignore)
DB_PASSWORD=secure-password-here
API_KEY=sk-1234567890abcdef
JWT_SECRET=your-jwt-secret
```

For production, use secret management services:
- AWS Secrets Manager
- HashiCorp Vault
- Google Cloud Secret Manager
- Azure Key Vault

## Rate Limiting & Brute Force Protection

```javascript
const rateLimit = require('express-rate-limit');

// General rate limiting
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minutes
  max: 100,                   // 100 requests per windowMs
  message: 'Too many requests, try again later'
});

app.use(limiter);

// Stricter limits on login endpoint
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,  // 5 attempts per 15 minutes
  skipSuccessfulRequests: true
});

app.post('/login', loginLimiter, (req, res) => {
  // Handle login
});
```

## Password Hashing

Always use modern, slow hashing algorithms:

```javascript
const argon2 = require('argon2');

// Argon2 is slower and more resistant to GPU attacks
async function hashPassword(password) {
  return argon2.hash(password, {
    type: argon2.argon2id,
    memoryCost: 65540,
    timeCost: 3,
    parallelism: 4
  });
}

async function verifyPassword(password, hash) {
  return argon2.verify(hash, password);
}
```

## CORS Configuration

```javascript
const cors = require('cors');

// Restrict to specific origins
app.use(cors({
  origin: 'https://trusted-domain.com',
  credentials: true,
  optionsSuccessStatus: 200
}));

// Or configure per-route
app.get('/api/public', cors(), (req, res) => {
  res.json({ data: 'public' });
});
```

## Error Handling

**Never expose internal details in error messages:**

```javascript
// WRONG - exposes database structure
app.get('/user/:id', (req, res) => {
  try {
    const user = db.query('SELECT * FROM users WHERE id = ?', [req.params.id]);
  } catch (error) {
    res.status(500).json({ error: error.message }); // Exposes DB error
  }
});

// CORRECT - generic errors to users, log details server-side
app.get('/user/:id', (req, res) => {
  try {
    const user = db.query('SELECT * FROM users WHERE id = ?', [req.params.id]);
  } catch (error) {
    logger.error('Database error:', error); // Log actual error
    res.status(500).json({ error: 'Internal server error' }); // Generic to user
  }
});
```

## API Security

```javascript
// API key validation
const validateApiKey = (req, res, next) => {
  const apiKey = req.headers['x-api-key'];
  const validKey = process.env.API_KEY;

  if (!apiKey || apiKey !== validKey) {
    return res.status(401).json({ error: 'Invalid API key' });
  }
  next();
};

// Require API keys on all protected endpoints
app.use('/api/protected', validateApiKey);

// Rate limit per API key
const apiLimiter = rateLimit({
  keyGenerator: (req) => req.headers['x-api-key'],
  windowMs: 60000,
  max: 100
});

app.use('/api', apiLimiter);
```

## Dependency Security

```bash
# Audit dependencies
npm audit

# Update to patch versions (safe)
npm update

# Check for outdated packages
npm outdated

# Use npm ci instead of npm install in CI/CD
# (ensures exact versions from package-lock.json)
npm ci
```

## Key Takeaways

1. **Always use HTTPS** - Non-negotiable for production
2. **Hash passwords** with bcrypt/argon2, never store plain text
3. **Validate input** - Sanitize everything that comes from users
4. **Implement authentication & authorization** - Check permissions on every protected action
5. **Use environment variables** - Never hardcode secrets
6. **Set security headers** - CSP, HSTS, X-Frame-Options
7. **Keep dependencies updated** - Run `npm audit` regularly
8. **Log safely** - Never log sensitive data
9. **Handle errors gracefully** - Don't expose internal details
10. **Use rate limiting** - Protect against brute force attacks

Remember: **Security is not a feature, it's a requirement.** Build it in from day one, not as an afterthought.
