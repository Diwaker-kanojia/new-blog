# 📰 News & Blogs App

[![React](https://img.shields.io/badge/React-19.0.0-blue?logo=react&logoColor=white)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-4.5.0-green?logo=vite&logoColor=white)](https://vitejs.dev/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)
[![GitHub Repo](https://img.shields.io/badge/GitHub-News%20Blogs%20App-black?logo=github&logoColor=white)](https://github.com/diwaker-kanojia/news-blog)

A responsive web application 🚀 built with **React** and **Vite** that serves as your personal dashboard for news and blogs. It fetches the latest news articles from the **GNews API**, lets you create and manage your own blog posts 📝, and includes handy widgets for weather ☀️ and a calendar 📅.

## ✨ Features

### 📰 Dynamic News Feed
- Fetches top headlines from categories like **Technology 💻**, **Sports ⚽**, **Business 💼**, and more.

### 🔍 News Search
- Search for specific articles across the **GNews API** database.

### 📖 Article Details
- Click any news item to view full content, source, and publication date in a clean modal.

### ⭐ Bookmarking
- Save interesting articles for later—stored locally in your browser.

### ✍️ Personal Blogging
- Create new posts with title, content, and optional image 🖼️.
- Edit or delete existing posts 🗑️.
- All data persists in the browser's local storage 💾.

### 🛠️ Integrated Widgets
- **Weather** 🌤️: Current weather for your location via **OpenWeatherMap API**.
- **Calendar** 📆: Interactive view of current date with month/year navigation.

### 📱 Responsive Design
- Adapts seamlessly from desktop to mobile.

## 🛠️ Technologies Used

| Frontend | API Client | APIs | Linting |
|----------|------------|------|---------|
| [![React](https://img.shields.io/badge/React-19.0.0-blue?logo=react&logoColor=white)](https://reactjs.org/) ⚛️ | [![Axios](https://img.shields.io/badge/Axios-1.7.9-007FFF?logo=axios&logoColor=white)](https://axios-http.com/) | [![GNews](https://img.shields.io/badge/GNews-API-orange?logo=google&logoColor=white)](https://gnews.io/) 📰 | [![ESLint](https://img.shields.io/badge/ESLint-✔️-4B32C3?logo=eslint&logoColor=white)](https://eslint.org/) |
| [![Vite](https://img.shields.io/badge/Vite-4.5.0-green?logo=vite&logoColor=white)](https://vitejs.dev/) | - | [![OpenWeatherMap](https://img.shields.io/badge/OpenWeatherMap-API-blue?logo=openweathermap&logoColor=white)](https://openweathermap.org/api) 🌤️ | - |
| CSS3 ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) | - | - | - |

## 📸 Screenshot

[![News & Blogs App Screenshot](public/ui.png)](https://new-blog-azure-six.vercel.app/)

## 🔗 Live Demo

🔗 [Click here to view the live app](https://new-blog-azure-six.vercel.app/)


## 🔄 How It Works

- **State Management** 🧠  
  Uses React hooks `useState` and `useEffect`; main state lifted to `App.jsx`.

- **Data Fetching** 🌐  
  Axios handles asynchronous GET requests to **GNews** and **OpenWeatherMap** APIs.

- **Local Storage** 💾  
  Blogs and bookmarks persist across browser sessions.

- **Component Logic** ⚙️  
  - `News.jsx`: Fetches news on load, category change, or search input; displays news and blog previews.  
  - `Blogs.jsx`: Form with validation for creating or editing blog posts.  
  - Modals: Show detailed views without navigating away from the page 🖥️.

## 🚀 Get Started

Follow these steps to run the **News & Blogs App** locally:

### 1. Clone the Repository
```
git clone https://github.com/diwaker-kanojia/news-blog.git
cd news-blog
```
## 2. Install Dependencies
```
npm install
```
## 3. Start the Development Server
```
npm run dev
```
## 🙏 Thank You

Thank you for checking out the **News & Blogs App**!  
I hope you find it useful and enjoyable.  

If you have any feedback, suggestions, or issues, feel free to open an [issue](https://github.com/diwaker-kanojia/news-blog/issues) or contribute via pull requests.  

Happy coding! 🚀
