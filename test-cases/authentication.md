# ShopSphere — Authentication Test Cases

## 1. Scope

This document contains functional, negative, boundary, session, and security-related test cases for ShopSphere authentication.

Covered areas:

- Registration
- Login
- Logout
- Protected resources
- Session behavior
- Invalid credentials
- Duplicate registration
- Authentication/API consistency

---

# 2. Test Case Format

Each test case contains:

- Test Case ID
- Requirement ID
- Title
- Priority
- Type
- Preconditions
- Test Data
- Steps
- Expected Result
- Actual Result
- Status
- Automation Status

---

# 3. Registration Test Cases

## AUTH-TC-001 — Register With Valid Details

| Field       | Value                 |
| ----------- | --------------------- |
| Requirement | AUTH-001              |
| Priority    | Critical              |
| Type        | Positive / Functional |
| Automation  | Planned               |
| Status      | Not Executed          |

### Preconditions

- User is not logged in.
- Registration page is accessible.
- Test email has not previously been registered.

### Test Data

```text
Name: QA Test User
Email: unique-test-email@example.com
Password: ValidPassword123!
```
