# COMP229 Assignment 4 — remaining verification

Unit tests: six passed using Node 22. Run `npm test --prefix client` and capture the terminal.

## Local application and Cypress
1. Rotate the exposed MongoDB password. Copy server/.env.example to server/.env and fill in new credentials and a random JWT secret. Use a test database for Cypress.
2. From the project root run `npm ci --prefix server` and `npm ci --prefix client`.
3. In separate terminals run `npm run dev --prefix server` and `npm run dev --prefix client`.
4. In a third terminal run `cd client`, `npm install --save-dev cypress@14`, then `npx cypress run`. Capture terminal results and keep cypress/videos and cypress/screenshots. Commit the updated package and lock files.
5. Use Chrome DevTools Lighthouse on the original and revised production builds, same device settings, and record actual scores. Lazy loading is implemented but its effect is not yet measured.

## Deployment
Upload the extracted files (including .github) to the existing GitHub repository, not the ZIP. Remove the old ZIP from the current tree; rotate secrets because history retains it. In Render create a Web Service connected to main. Build: `npm ci --prefix client && npm run build --prefix client && npm ci --prefix server`. Start: `npm start --prefix server`. Set NODE_ENV=production, NODE_VERSION=22.16.0, MONGO_URI, JWT_SECRET, ADMIN_EMAIL and ADMIN_PASSWORD. Enable auto-deploy. Verify /api/health, contact, signup, signin and protected pages. Configure Atlas network access for the hosting service. Do not expose secrets in screenshots.

## CI/CD demonstration
Capture the deployed home page before the change. Create branch `assignment4-content`, edit client/src/pages/Home.jsx to add a paragraph, commit and push. Open a pull request, wait for CI, merge to main, wait for Render deployment, then refresh the deployed page and capture the after screenshot. Save the PR and deployment evidence.

## Submission
Word report must contain actual unit test screenshot, Cypress result and screenshot, Cypress code and video reference, performance evidence, deployed URL, GitHub URL and before/after CI/CD screenshots. Current build, Cypress, cloud database, deployment and CI/CD are not verified in this environment because dependency installation did not complete and cloud account access is unavailable.
