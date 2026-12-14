# DishCraft: Craft Your Own Dish

## Project Overview
DishCraft is a full-stack recipe web app (React + Node/Express + MongoDB): type the ingredients you have, and it suggests matching recipes written by chefs on the platform. Chefs get a dashboard to publish and manage recipes; users can like, rate, comment on and save them. It was built as a team project (see [Contributors](#contributors)).

**In 30 seconds:** register as a user or a chef, add ingredients on the home page, get up to 5 recipes ranked by how many of your ingredients they contain, then like/rate/save them. Requires a MongoDB database to run locally.

## Video Demo
👉 [Click here to watch the demo](https://drive.google.com/file/d/1BKRdZT6tuoSloiujmZKebCQHJn_sFOCp/view?usp=sharing)

## Features

### Core Features
*   **User Profiles:** Each user has a personalized profile, with distinct roles for normal users and chefs. Users can customize their profile pictures and manage their collection of saved recipes.
*   **Recipe Suggestions (ingredient matching):** The home page fetches the public chef-authored recipes from `GET /api/recipes` and the browser scores each one by how many of the user's ingredients appear in it (exact or partial, case-insensitive name match). Recipes matching at least 50% of the entered ingredients are kept, ranked by match count, de-duplicated, and the top 5 are shown. This is simple matching and sorting, not machine learning, and it does not take diet or allergy preferences into account.
*   **Template recipe generator (backend only):** `POST /api/generate-recipe` in `backend/server.js` returns 3 template recipes (random adjective + cuisine + cooking method + first ingredient, fixed step-by-step instructions per cooking method, randomised quantities by keyword, and the same placeholder difficulty/prep time/servings/calories). The current React UI does not call this endpoint.
*   **Chef Capabilities:** Chefs have enhanced functionalities, including the ability to create and add detailed recipes. They can specify ingredients, instructions, preparation and cooking times, ingredient quantities, optional chef notes, and calorie information. A dedicated chef dashboard shows the chef's total recipes, views, likes and average rating, and lets them create, edit and delete their recipes. New recipes are checked against existing ones for similarity (name, ingredients, method, cuisine, difficulty) before they are accepted.
*   **User Interaction with Recipes:** Users can engage with recipes by liking them, providing star ratings, submitting detailed feedback, and saving them to their personal collections.

### Planned (not implemented)
*   **Diet and Allergy Preferences:** Filtering by user-defined diets and allergies. (Chefs can tag recipes with dietary tags, but the ingredient search does not filter on them.)
*   **E-commerce Integration:** Enable users to purchase missing ingredients or related products directly through the platform.
*   **Community Platform:** Develop a robust social platform to connect food lovers and chefs, facilitating recipe sharing, discussions, and collaborations.
*   **Application-Based System:** Expand DishCraft into a dedicated application that can be utilized by hotels or catering services for meal planning, feedback collection, and new recipe development.
*   **AI/ML:** Explore machine learning for smarter suggestions and personalization. (Nothing in the repo uses ML today.)

## Technologies Used

### Frontend
*   **React 18** (Create React App / `react-scripts` 5) with **React Router** 6 and **react-icons**.
*   **Axios** for API requests.
*   **Plain CSS** files per component (Tailwind CSS is not used by the app).

### Backend
*   **Node.js:** A JavaScript runtime built on Chrome's V8 JavaScript engine.
*   **Express.js:** A fast, unopinionated, minimalist web framework for Node.js.
*   **Mongoose:** An ODM (Object Data Modeling) library for MongoDB and Node.js.
*   **JSON Web Tokens (JWT)** and **bcryptjs** for authentication and password hashing.
*   **Multer** for image uploads (stored on the server's local disk) and **Resend** for emails (contact form, password reset).

### Database
*   **MongoDB:** A NoSQL document database.
*   **MongoDB Atlas:** Cloud-hosted database service.

### Deployment
*   **Render** for the standalone backend (`backend/server.js`) and **Vercel** for the frontend. The repo also contains an experimental all-in-one Vercel setup (`vercel.json` + `api/index.js`); see the limitations below.

## Getting Started

To get a copy of the project up and running on your local machine for development and testing purposes, follow these steps:

### Prerequisites
*   Node.js (v18.x or higher recommended)
*   npm (Node Package Manager)
*   MongoDB Atlas account (or a local MongoDB instance)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/laila2005/DishCraft.git
    cd DishCraft
    ```

2.  **Backend Setup:**
    Navigate to the `backend` directory and install dependencies:
    ```bash
    cd backend
    npm install
    ```
    Create a `.env` file in the `backend` directory. These two are required for the server to start and for login to work:
    ```
    MONGO_URI=your_mongodb_connection_string_here
    JWT_SECRET=your_super_secret_jwt_key_here
    ```
    Replace the placeholders with your MongoDB connection string and a strong, random string. Optional variables used by the code: `PORT` (default 5000), `RESEND_API_KEY` and `EMAIL_FROM` (contact form and password-reset emails), `FRONTEND_URL` (link in reset emails), and `SPOONACULAR_API_KEY` (only for `backend/enrich_database.js`).

3.  **Frontend Setup:**
    Navigate to the `frontend` directory and install dependencies:
    ```bash
    cd ../frontend
    npm install
    ```

4.  **(Optional) Seed sample data:** from the `backend` directory run `node seed.js`. **Warning:** it first deletes every document in the ingredients, recipe components, users and chef recipes collections, then inserts the sample ingredients, chef accounts and recipes. Only run it against a database you are happy to wipe.

### Running the Application

1.  **Start the Backend Server:**
    From the `backend` directory, run:
    ```bash
    node server.js
    ```
    (`npm start` runs the same command.) You should see `Server running on port 5000`, after the MongoDB connection message. The server exits if `MONGO_URI` is missing or the connection fails.

2.  **Start the Frontend Development Server:**
    From the `frontend` directory, run:
    ```bash
    npm start
    ```
    This will open the application in your browser (usually at `http://localhost:3000`). With no `REACT_APP_BACKEND_URL` set, the frontend talks to `http://localhost:5000`.

### Tests

There is no working automated test suite. `backend` has the placeholder `npm test` script ("no test specified"), and `frontend/src/App.test.js` is the unmodified Create React App sample that looks for a "learn react" link, so `npm test` in `frontend` will fail.

## Development Report

### Successes
*   Successfully implemented secure user authentication (login/signup) with JWT.
*   Built ingredient-based recipe suggestions that rank chef-authored recipes by how many of the user's ingredients they use.
*   Established robust user and chef profile management, including saved recipes and profile customization.
*   Integrated an interactive system for users to like, rate, and provide feedback on recipes.
*   Achieved a responsive and intuitive UI design, overcoming initial styling challenges.

### Challenges
*   **Authentication State Management:** Initial difficulties with handling authentication state and `BACKEND_URL` configuration.
*   **Persistent Frontend Caching:** Encountered persistent caching and build issues on the frontend, leading to incorrect HTTP request methods (GET vs. POST for signup).
*   **UI Styling Discrepancies:** Debugging unstyled UI due to mismatches between CSS class names in `App.js` and `App.css`.
*   **MongoDB Connection Errors:** Resolved issues related to MongoDB connection string configuration and authentication failures.
*   **Recipe matching and generation logic:** Getting ingredient matching (partial names, 50% threshold) and the template recipe generator to behave sensibly required careful design and debugging.

### Lessons Learned
*   The critical importance of thorough dependency management (`npm install`) for both frontend and backend.
*   The necessity of correctly configuring environment variables (`.env`) for database connections and security.
*   Effective debugging strategies for identifying and resolving frontend-backend communication issues.
*   The value of strict adherence to CSS class naming conventions for consistent UI styling.
*   The benefits of an iterative development approach and persistent problem-solving in overcoming technical hurdles.

## What it cannot do (yet)

Gaps found by reading the code:

- **Not an AI recommender.** Suggestions are ingredient-name overlap against recipes chefs have added, so results depend entirely on what is in the database; with an empty database you get "no recipes found". The template generator (`/api/generate-recipe`) produces generic, non-personalised text and fixed placeholder nutrition ("Approximately 350-450 per serving"), and the UI does not use it.
- **No diet or allergy filtering** in suggestions, and no ingredient purchasing, community or social features (those are the planned items above).
- **Chef approval is API-only.** Registering as a chef creates a regular `user` with `chefStatus: pending`; an admin approves or rejects via `GET /api/admin/chef-applications` and `PUT /api/admin/chef-applications/:id` (`{"decision":"approve"|"reject"}`). There is no admin screen for this yet, and the sign-up form does not tell the user their application is pending. Admin accounts must be created directly in the database. Not tested against a live database.
- **Auth logging.** The middleware no longer prints the JWT, but it still logs user ids on failed lookups and has no rate limiting.
- **Server-side matching is paginated before filtering.** `GET /api/recipes?ingredients=...` filters after applying `page`/`limit` and always reports `totalPages: 1`; the UI avoids this by requesting `limit=1000` and scoring client-side, which will not scale to a large recipe catalogue.
- **The Vercel all-in-one deployment is incomplete.** `api/index.js` re-implements only a subset of the backend (register, login, me, logout, ingredients, generate-recipe, public recipes, contact, health). Chef recipe CRUD, likes/ratings/feedback, saved recipes, profiles, uploads and password reset exist only in `backend/server.js`, so the full app needs that server (for example on Render).
- **Uploaded images are stored on the server's local disk** (`backend/uploads`), which is lost on hosts with ephemeral storage. Some sample uploads are committed to the repo.
- **Repository hygiene.** `backend/node_modules` is committed (about 4,900 files) despite `.gitignore`, and a `.env` file was committed in earlier history (it has since been removed from the tree, but any credentials it held should be treated as exposed and rotated). Dependencies are not pinned beyond `package-lock.json` files.
- **No automated tests** (see above), no CI, and no screenshots in this README yet; the demo is the linked video.
- **Docs drift.** `DEPLOYMENT_STATUS.md` and the `VERCEL_*` guides describe a deployment checklist and may be out of date. The root `npm run dev` script calls `npm run dev` in `backend`, but `backend/package.json` defines no `dev` script, so use the two separate commands above instead.

## Contributors

Git history shows commits from three people. Based on the commit authors:

- **Laila Mohamed Fikry** ([@laila2005](https://github.com/laila2005)): commits under several names (Laila Mohamed, Laila2005, Laila Mohamed Fikry) include the contact page, UI styling and the Vercel deployment setup, judging by the commit messages.
- **Yusuf Abu Egila**: frontend work such as the user feedback/alert system, recipe recommendation and save-to-profile features, and the like/rating improvements.
- **Madonna Medhat**: listed as a team member in `AUTHORS`; the git history shows one commit under her name (the contributors list).

## Contact
For any inquiries, please open an issue in the GitHub repository.
