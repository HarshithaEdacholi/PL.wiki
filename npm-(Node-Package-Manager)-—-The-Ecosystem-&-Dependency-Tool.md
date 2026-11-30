npm is the default package manager for Node.js. It lets us install third-party libraries (like Playwright, Axios, or Faker), manage exact dependency versions across local machines and CI/CD pipelines, and run custom test execution scripts.

Key npm Concepts to Know:

• package.json: The manifest file of your project. It holds project metadata, custom CLI commands (scripts), and listed dependencies.
• dependencies vs devDependencies:
	• dependencies: Packages needed for an app to run in production (e.g., express, react).
	• devDependencies: Packages needed only during development and testing (e.g., @playwright/test, eslint, prettier).
• Semantic Versioning (SemVer) — MAJOR.MINOR.PATCH (e.g., 1.48.2):
	• ^1.48.2 (Caret): Allows minor and patch updates (1.x.x), blocks breaking major changes.
	• ~1.48.2 (Tilde): Allows only bug-fix patch updates (1.48.x).
• package-lock.json: Records the exact dependency tree and versions installed so every team member and CI runner gets identical behavior.
• npm install vs npm ci:
	• npm install: Installs packages and may update package-lock.json (used locally).
	• npm ci: Performs a clean install strictly from package-lock.json and fails if files are out of sync (standard for CI/CD).
• npx (Node Package Execute): Runs package binaries directly without installing them globally (e.g., npx playwright test or npx playwright show-report).
