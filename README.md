# 📞 Phone Book Application - (React + Vite)

A modern React-based phone book application built with Vite, featuring user authentication, contact and group management, search, and a fully responsive interface for a smooth and efficient user experience.

## ✨ Features

- **🔐 Secure Authentication** – Role-based access control (Admin/User) with protected routes.
- **📇 Contact Management** – Full CRUD operations, favorites, and real-time search/filtering.
- **👥 Group Organization** – Categorize contacts into custom groups with bulk actions.
- **⚡ Optimized UI** – Responsive design with adaptive **Full** and **Compact** view modes.
- **📡 Data Integration** – Automatic contact generation using the [Random User API](https://randomuser.me/).
- **⚙️ State Management** – Efficient global state handling via React Context API.

## 🛠️ Tech Stack

- **Framework** – [React 18](https://reactjs.org/)
- **Build Tool** – [Vite](https://vitejs.dev/)
- **Routing** – [React Router 7](https://reactrouter.com/)
- **Styling** – [CSS Modules](https://github.com/css-modules/css-modules)
- **Icons** – [React Icons](https://react-icons.github.io/react-icons/)

## 📁 Project Structure

- `src/app/` - Main App entry and protected route layout.
- `src/components/` - Reusable UI components (e.g., Header, Footer).
- `src/pages/` - Core application views (Login, Home, Contacts, Groups, NotFound).
- `src/context/` - Contains the `PhoneBookContext` for global state management.
- `src/utils/` - API integration (Random User API).

## 🚀 Getting Started

### 📦 Prerequisites

- **Node.js** (Latest LTS recommended)
- **npm** or **yarn**

### 📥 Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   ```
2. Navigate to the project directory:

   ```bash
   cd phonebook-app-react-vite
   ```

3. **Install dependencies:**

   ```bash
   npm install
   ```

4. **Start development server:**

   ```bash
   npm start
   ```

5. **Access the application:**
   Open your browser and navigate to `http://localhost:3000`.

## 📖 Usage Guide

1. Launch the application using the steps above.
2. Sign in using one of the demo accounts listed below.
3. Use the **Home** dashboard for a quick overview.
4. Manage your network in the **Contacts** page.
5. Organize your contacts into categories in the **Groups** section.

> [!IMPORTANT]
> **Registration uses fixed demo data defined in `src/app/data/users.js`.**<br>
> **Authentication is session-based in-memory (data resets on refresh).**

| Username | Password    | Role  |
| :------- | :---------- | :---- |
| `admin`  | `123456`    | admin |
| `bshara` | `bshara123` | user  |
| `joker`  | `joker123`  | user  |
| `batman` | `batman123` | user  |

---

<p align="center">
  Made with ❤️ using <a href="https://reactjs.org/">React</a> + <a href="https://vitejs.dev/">Vite</a> ⚡
</p>
