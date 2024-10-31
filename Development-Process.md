**1. Environment Setup**

- **Backend**: To set up the backend, install Node.js and MongoDB.
  ```bash
  git clone https://github.com/Asian-Restaurant/backend.git
  cd backend
  npm install
  npm start
  ```

- **Frontend (Web)**: Requires Node.js and React installation.
  ```bash
  git clone https://github.com/Asian-Restaurant/web.git
  cd web
  npm install
  npm start
  ```

- **Mobile Application**: Requires React Native and Android/iOS simulators for testing.
  ```bash
  git clone https://github.com/Asian-Restaurant/general.git
  cd general
  npm install
  npm start
  ```

**2. Environment Configuration**

- Create a `.env` file for the backend with environment variables such as:
  ```
  JWT_SECRET=your_jwt_secret
  MONGO_URI=your_mongodb_uri
  ```

**3. Primary Workflows**

- **Creating New Branches**: For each new feature, create a branch as `feature/<feature-name>`. For bug fixes, use `fix/<description>`.
  
- **Code Testing and Review**: 
  - All changes go through code review on GitHub.
  - Automated tests are run using GitHub Actions (configured in CI/CD workflows).
