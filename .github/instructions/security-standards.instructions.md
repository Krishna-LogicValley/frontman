---
description: "Use when implementing features with user input, data storage, external dependencies, or sensitive information. Covers React security best practices, XSS prevention, secure headers, and data protection."
---

# React Security Standards

## Avoid Direct DOM Manipulation

Never use `document.getElementById()`, `innerHTML`, or other direct DOM methods as they bypass React's virtual DOM and open the door to XSS attacks.

```tsx
// Avoid
document.getElementById("input").innerHTML = userInput;

// Optimized
const inputRef = useRef(null);
```

## Prevent Cross-Site Scripting (XSS)

When rendering HTML content from untrusted sources, always sanitize using `dompurify`.

```bash
npm install dompurify
npm install --save-dev @types/dompurify
```

```tsx
import DOMPurify from "dompurify";

const SafeComponent = ({ html }: { html: string }) => (
  <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />
);
```

## Avoid Storing Sensitive Data in Local Storage

**Never store** the following in local storage, session storage, or cookies:

- Access tokens
- Passwords
- Personally Identifiable Information (PII)
- Refresh tokens (should be HTTP-only)

Consider alternatives:

- HTTP-only cookies for tokens (server-set, not accessible via JavaScript)
- In-memory state for temporary sensitive data
- Secure backend sessions

## Use HTTPS and Secure Headers

Ensure React apps are served over **HTTPS** and that your server includes security headers:

```javascript
// next.config.js (if using Next.js)
module.exports = {
  async headers() {
    return [
      {
        source: "/(.*)",
        headers: [
          { key: "X-Frame-Options", value: "DENY" },
          {
            key: "Strict-Transport-Security",
            value: "max-age=63072000; includeSubDomains",
          },
          { key: "Content-Security-Policy", value: "default-src 'self'" },
          { key: "X-Content-Type-Options", value: "nosniff" },
        ],
      },
    ];
  },
};
```

## Disable Source Maps in Production

Never expose internal logic, variable names, or code structure in production.

```javascript
// next.config.js
module.exports = {
  productionBrowserSourceMaps: false,
};
```

## Limit Error Details in Production

Do not expose stack traces or internal error messages to users.

```tsx
// In error boundaries
if (process.env.NODE_ENV === "production") {
  return <div>Something went wrong. Please try again later.</div>;
} else {
  return <div>Error: {error.message}</div>;
}

// In API responses
res.status(500).json({ message: "Something went wrong." });
```

## Content Security Policy (CSP)

Restrict where resources (scripts, styles, images) can be loaded from.

```html
<!-- In _document.tsx or <Head> -->
<meta
  http-equiv="Content-Security-Policy"
  content="default-src 'self'; script-src 'self' https://trusted-cdn.com; style-src 'self' 'unsafe-inline';"
/>
```

## Input Validation & Sanitization

Always validate and sanitize user input before use.

```tsx
const validateEmail = (email: string): boolean => {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
};

const handleInput = (value: string) => {
  if (!validateEmail(value)) {
    setError("Invalid email");
    return;
  }
  setEmail(value);
};
```

## Never Expose API Keys or Secrets

Use environment variables for sensitive configuration. They should never appear in client-side code.

```tsx
// ✅ Correct: Use environment variables
const API_URL = process.env.REACT_APP_API_URL;

// ❌ Wrong: Hardcoded secrets
const API_KEY = "sk_live_1234567890";
```

## Validate External Dependencies

Before adding third-party libraries:

1. Check for known vulnerabilities: `npm audit`
2. Review package security in npm registry
3. Verify the library is actively maintained
4. Check its dependency tree

```bash
npm audit
npm audit fix
```

## Protect Against CSRF

When making state-changing requests (POST, PUT, DELETE), include CSRF tokens if needed.

```tsx
const handleSubmit = async (formData: FormData) => {
  const response = await fetch("/api/submit", {
    method: "POST",
    headers: {
      "X-CSRF-Token": csrfToken, // Include CSRF token
      "Content-Type": "application/json",
    },
    body: JSON.stringify(formData),
  });
};
```

## Secure Authentication

- Use secure session management
- Implement proper logout (clear tokens, end server sessions)
- Use secure password hashing on the backend (never hash on client)
- Implement rate limiting for login attempts
- Use multi-factor authentication (MFA) when possible

## Data Encryption

Encrypt sensitive data in transit (HTTPS) and at rest (server-side encryption).

```tsx
// Client-side: Only send over HTTPS
const endpoint = `https://api.example.com/data`;

// Never mix HTTP and HTTPS
```

## Security Checklist

Before deploying:

- [ ] No hardcoded secrets or API keys
- [ ] HTTPS enabled
- [ ] Security headers configured
- [ ] Source maps disabled in production
- [ ] Error messages don't expose internals
- [ ] All user inputs validated and sanitized
- [ ] DOMPurify used for rendering untrusted HTML
- [ ] No direct DOM manipulation bypassing React
- [ ] Sensitive data not in local storage
- [ ] Dependencies audited for vulnerabilities
- [ ] Content Security Policy configured
