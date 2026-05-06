## Round 1: Natural Baseline

**My Prompt:**
> "Build a user authentication system. Users should be able to register, log in, and manage their passwords."

**What AI Assumed (that wasn't specified):**
- **Tech Stack:** React and Node.js/Express (or Python/Django)
- **Auth Method:** JWT (JSON Web Tokens) or Session-based
- **Database:** MongoDB or PostgreSQL
- **Password Rules:** Simple length check
- **Error Handling:** Console logging or a generic "An error occurred" message

**Missing Critical Pieces:**
- [x] Security measures (Rate limiting, Brute-force protection, CORS, etc.)
- [x] API structure and data formats
- [x] Data validation (Email format, password complexity)
- [x] Specific error messages

**Confidence Level:** 3/10
*(This code cannot be used in production; it requires too many changes.)*

---

## Round 2: Applying Precision Techniques

**Techniques Applied:**
- Clear and direct
- Context given
- Tech stack specified

**My Prompt:**
> "Create a user authentication system.
> 
> **Requirements:**
> - Email-based login instead of username.
> - Password must contain at least 8 characters, 1 uppercase letter, and 1 number.
> - Email-based password reset flow.
> 
> **Tech Stack:**
> - Frontend: React + TypeScript
> - Backend: Node.js, Express
> - Database: PostgreSQL
> 
> **Success Criteria:**
> - User can register, log in, and reset their password.
> - Passwords must be hashed with bcrypt before saving to the database.
> - Backend must return a JWT token upon successful login."

**Improvements from Round 1:**
- **AI no longer assumed:** It didn't need to guess which technologies or database to use; it knows clearly.
- **Now includes:** JWT integration, bcrypt password hashing, email login, basic password validation rules.
- **Better handling of:** Secure password storage standards.

**Confidence Level:** 6/10 (Was 3/10 in Round 1)
*(This code is suitable for a prototype but not fully production-ready.)*

---

## Round 3: Maximum Precision

**Additional Techniques Applied:**
- Security requirements
- Error scenarios
- API endpoints defined
- Success criteria and data schemas

**My Prompt:**
> "Create a user authentication API. 
> 
> **Context & Tech Stack:**
> Backend: Node.js, Express, TypeScript, PostgreSQL (with Prisma ORM)
> 
> **Requirements:**
> 1. Register with Email and Password
> 2. Login with Email and Password
> 3. Reset Password via Email
> 
> **Security & Performance Rules:**
> - Password hashing: bcrypt (cost factor: 12)
> - Rate limiting: Max 5 failed attempts per hour per IP for the login endpoint.
> - Session: JWT will be used, expiring in 24 hours.
> - Password complexity: Min 8 characters, 1 uppercase, 1 number, 1 special character.
> 
> **Error Handling:**
> - Invalid credentials: `401 Unauthorized`, message: "Invalid email or password" (For security, do not specify which one is wrong).
> - Locked account: `429 Too Many Requests`, message: "Too many attempts. Please try again in 1 hour."
> - Existing email registration: `409 Conflict`, message: "This email address is already in use."
> 
> **API Endpoints:**
> - `POST /api/auth/register`
> - `POST /api/auth/login`
> - `POST /api/auth/reset-password`
> 
> **Standard JSON Response Format:**
> Success:
> `{ "success": true, "data": { "token": "jwt_string", "expiresIn": 86400 } }`
> Failure:
> `{ "success": false, "error": { "code": "AUTH_01", "message": "Invalid email or password" } }`"

**Production Readiness:**
- [x] Could be deployed as-is (mostly).
- Only requires minor environment variable (ENV) setup.

**Confidence Level:** 9/10 (R1: 3/10, R2: 6/10)
*(Requires significantly less revision; it's secure and testable.)*

---

## Compare & Measure

| Metric | Round 1 | Round 2 | Round 3 |
|--------|---------|---------|---------|
| **Prompt Length** | ~2 lines | ~15 lines | ~30 lines |
| **Quality Score** | 3/10 | 6/10 | 9/10 |
| **Assumptions Made by AI**| Many | A Few | Almost None |
| **Rework Time Needed** | Hours | Minutes | None / Very little |
| **Production Ready?** | No | No | Yes |

**Key Insights:**
1. **Which techniques had the biggest impact?:** Specifying the tech stack, data format (JSON schema), and specific error messages dramatically improved the output quality.
2. **Was the extra precision time worth it?:** Absolutely. Writing a long prompt took 10 minutes, but it eliminated a 2-hour debugging and fixing cycle. (The Precision Paradox)
3. **Where would you use this in real work?:** When implementing a new feature, creating a Jira story, or building a new service from scratch.

**This Week's Commitment:**
"This week I will apply 'Precision' techniques to my Feature Implementation processes."
