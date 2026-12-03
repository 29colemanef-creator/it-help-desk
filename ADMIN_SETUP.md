# Admin prototype setup

The repository currently has no application framework or backend. `index.html` is a dependency-free, browser-openable UI prototype for an IT help-desk admin dashboard and admin sign-up screen.

## Preview

Open `index.html` in a browser. The dashboard uses sample tickets and supports in-memory search, status filtering, and status changes. The sign-up screen validates the form in the browser, then displays a message that account creation is not connected. No submitted form data or ticket changes are sent to a server or saved between page reloads.

## Important security boundary

This is not production authentication or an actual admin system. Do not use real credentials or sensitive school information with the prototype. The admin screen is not protected, and its sample ticket status changes are local to the current page. Before production use, add a trusted backend and authentication provider, a school-approved invitation/approval flow, server-side role checks for every admin operation, secure password handling, HTTPS, rate limiting, and audit logging. Do not rely on browser storage or a public self-service form to grant admin privileges.
