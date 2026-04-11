Tokens are the core unit of tracking in SignalTrace. How you design them determines how useful your data will be.

---

## Basic Principles

- One token = one tracking context
- Tokens should be descriptive and intentional
- Avoid generic paths

---

## Good vs Bad Examples

**Bad:**
```
/track
/link
/test
```

**Good:**
```
/password-reset-apr-2026
/invoice-customerA
/email-campaign-1
```

---

## Recommended Patterns

### Phishing simulations
- One token per campaign or user group
- Helps distinguish scanners vs humans

### Honeypot endpoints
- Use realistic paths:
  - `/wp-admin`
  - `/admin`
  - `/api/debug`

### Tracking pixels
- One token per email or document
- Enables attribution and correlation

---

## Feed Inclusion Strategy

Each token can be included or excluded from the threat feed.

### Include when:
- Token represents malicious probing
- You want IPs to be blocked downstream

### Exclude when:
- Token is noisy
- Token is used for testing
- Token is internal-only

---

## Naming Conventions

Use consistent naming:

```
<type>-<context>-<date>
```

Examples:
```
email-reset-2026-04
invoice-clientA
honeypot-admin
```

---

## Common Mistakes

- Using a single token for everything
- Including noisy tokens in threat feeds
- Not separating campaigns

---

## Summary

Well-designed tokens:
- Improve signal quality
- Reduce noise
- Make analysis easier
- Enable better automation