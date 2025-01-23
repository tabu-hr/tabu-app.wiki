Accessibility:
- none specifically implemented.

Performance:
- Each application page should open in less than **3 seconds**, with the user having an internet access speed of **1 Mbps (3G)**.
- Each chart on a page should load in less than **5 seconds**, with the user having an internet access speed of **1 Mbps (3G)**.
- **API response times** should be below **1 second** for 95% of requests.
- The application should be optimized for performance using **lazy loading**, **caching**, and **efficient database queries**.

Scalability
- The application must be able to serve multiple users simultaneously. At least **100 concurrent users** must be supported while maintaining performance.

Responsiveness
- The application should respond to the user’s input within **0.5 seconds**.
- The UI should be fully **responsive and adaptive**, ensuring usability on mobile, tablet, and desktop devices.

Reliability
- The application should not have any critical bugs that cause it to crash or become unusable.
- The application should not have any bugs that disable the user from using the application as intended.

Security
- The application requires logging in with an appropriate account to be used. The appropriate accounts are only those that match the email address associated with a Tabu account.
- The application **must not store** data on the device that can be accessed by unauthorized users.
- The authentication should use **OAuth 2.0** or another **secure authentication standard**.
- The application should be protected against **common security vulnerabilities**, including **SQL injection, XSS, and CSRF**.

Maintainability
- The application shouldn’t be overly complicated to upgrade and maintain.
- The codebase should be **modular and well-documented** to ease future updates and bug fixes.