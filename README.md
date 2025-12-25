# Nxt Watch - Video Streaming Application

**Nxt Watch** is a React-based video streaming application built to simulate a platform like YouTube. It features distinct video categories, robust theme management (Light/Dark modes), and user-specific features like saving videos and tracking liked content.

## 🚀 Live Demo
🔗 **[Launch Nxt Watch App](https://akilwatch5.ccbp.tech/login)**

### 🔐 Demo Credentials
* **Username:** `henry`
* **Password:** `henry_the_developer`

---
## 🚀 Features

* **Authentication & Security**: 
  * Protected routes ensuring only authenticated users can access video content.
  * Login functionality using JWT tokens stored in cookies.
* **Theme Customization**: 
  * **Light & Dark Mode**: Global theme state managed via React Context, allowing users to toggle the interface appearance across the entire application.
* **Video Browsing**:
  * **Home**: Main feed of videos.
  * **Trending**: A dedicated section for trending content.
  * **Gaming**: A specialized category for gaming videos.
  * **Video Details**: Detailed view for individual videos, including playback, description, and channel info.
* **User Interactions**:
  * **Save/Unsave Videos**: Users can build a personal library of "Saved Videos".
  * **Like/Dislike**: Interactive buttons to rate videos locally.
* **Routing**: Client-side routing for seamless navigation between views.

## 🛠 Tech Stack

* **Frontend**: React.js (v17)
* **Routing**: React Router DOM (v5.2)
* **State Management**: React Context API
* **Styling**: Styled Components & CSS
* **Video Player**: React Player
* **Icons**: React Icons
* **HTTP Client**: Fetch API
* **Authentication**: JS Cookie
* **Loaders**: React Loader Spinner

## 📂 Project Structure

The core global logic is handled in `App.js` and `ThemeAndVideoContext.js`:

* **`src/context/ThemeAndVideoContext.js`**: Defines the shape of the global context, including theme flags, the list of saved videos, and handler functions.
* **`src/App.js`**: 
    * Manages the root state for `savedVideos`, `isDarkTheme`, and `activeTab`.
    * Implements the logic for toggling themes and adding/removing videos from the saved list.
    * Configures the application routing and wraps routes in the `ThemeAndVideoContext.Provider`.

## 🧭 Application Routes

| Path | Component | Description | Protected |
| :--- | :--- | :--- | :--- |
| `/login` | `LoginForm` | User authentication page | No |
| `/` | `Home` | Main video feed | **Yes** |
| `/trending` | `TrendingVideos` | List of trending videos | **Yes** |
| `/gaming` | `GamingVideos` | List of gaming-specific videos | **Yes** |
| `/videos/:id` | `VideoDetailView` | Video player and details | **Yes** |
| `/saved-videos` | `SavedVideos` | User's saved video collection | **Yes** |
| `/not-found` | `NotFound` | 404 Error page | No |

## ⚙️ Context Methods

The `App.js` file exposes the following methods to the component tree via Context:

1.  **`toggleTheme()`**:
    * Switches the `isDarkTheme` boolean state, triggering a re-render of styled components with the new color scheme.
2.  **`addVideo(video)`**:
    * Functions as a **toggle**:
    * Checks if the `video` already exists in `savedVideos`.
    * If it exists, it **removes** it from the list.
    * If it does not exist, it **adds** it to the list.
3.  **`changeTab(tab)`**:
    * Updates the `activeTab` state to highlight the current section in the navigation bar.
4.  **`removeVideo(id)`**:
    * Explicitly filters out a video from the `savedVideos` list based on its `id`.

## 📦 Installation & Setup

1.  **Clone the repository**.

2.  **Install dependencies**:
    ```bash
    npm install
    # or
    yarn install
    ```

3.  **Start the development server**:
    ```bash
    npm start
    ```
    The app will launch at `http://localhost:3000`.

## 🧪 Scripts

* `npm start`: Runs the app in development mode.
* `npm build`: Builds the app for production.
* `npm test`: Runs tests using the Create React App test runner.
* `npm run lint`: Checks code for linting errors.
* `npm run format`: Formats code using Prettier.
