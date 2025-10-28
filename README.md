# Reflect – Journaling App

Reflect is a secure, interactive journaling web application designed to help users organize their thoughts, track moods, and reflect on daily activities efficiently.

---

## 🚀 Features

- **Secure Authentication:** Sign in using Google or email. Dashboard access is protected using **ArcJet** and **Clerk**.
- **Organize Entries:** Create multiple folders and add journal entries in each folder.
- **Rich Text Editor:** Format and express thoughts with a React-based editor.
- **Mood Tags:** Tag entries with moods and track emotional trends.
- **Search & Filter:** Quickly find entries by keywords, creation date, last updated date, or mood tags.
- **Draft Entries:** Save incomplete thoughts and edit later.
- **Mood Tracking:** Visualize moods over time with **line charts**.

---

## 🛠 Tech Stack & Tools 

### Frontend
| Technology | Function in App | Why Chosen |
|------------|----------------|------------|
| **Next.js** | Framework for building fast, SEO-friendly React apps with server-side rendering and API routes | Chosen for performance, routing simplicity, and scalability over plain React |
| **React** | Library for building dynamic, component-based UI | Chosen for reusability, flexibility, and large community support |
| **Tailwind CSS** | Utility-first CSS framework for styling | Chosen for rapid development, responsive design, and consistency |
| **ShadCN UI** | Prebuilt React components for UI | Chosen for beautiful, accessible, and ready-to-use components, saving design time |

### Authentication & Security
| Technology | Function in App | Why Chosen |
|------------|----------------|------------|
| **Clerk** | Handles user authentication, Google/email sign-in, session management | Chosen for easy integration, secure authentication, and modern auth features |
| **ArcJet** | Ensures secure dashboard access | Chosen to strengthen security and protect user data compared to building custom auth from scratch |

### Backend & Database
| Technology | Function in App | Why Chosen |
|------------|----------------|------------|
| **Prisma** | ORM for managing Neon DB queries | Chosen for type safety, faster development, and easier database management |
| **Neon DB** | Serverless PostgreSQL database for storing folders, entries, moods, and drafts | Chosen for ACID compliance, scalability, structured data support, and ease of integration |

### App Features & Logic
| Feature | Implementation / Tool | Reason |
|---------|---------------------|--------|
| Rich Text Editor | React-based editor | Provides formatted and expressive journaling |
| Mood Tags | Stored in Neon DB, displayed in UI | Helps track emotions over time |
| Search & Filter | Prisma + SQL queries | Allows fast retrieval by date, tag, or keyword |
| Line Chart for Mood Tracking | React chart library (e.g., Chart.js or Recharts) | Visualizes emotional trends, giving insights to the user |
| Draft Entries | Stored in Neon DB with draft status | Users can save incomplete thoughts and edit later |

---

## 🎯 Summary

Reflect is a secure journaling app built with **Next.js and React** for a fast, dynamic frontend, styled with **Tailwind CSS and ShadCN UI** for a clean, responsive design. Users sign in using **Clerk and ArcJet**, ensuring secure access. **Prisma with Neon DB** handles backend data management, supporting folders, entries, moods, and drafts. Mood tracking is visualized using line charts, and entries can be searched or filtered easily. Each tool was chosen for **efficiency, scalability, security, and rapid development**, making the app robust and user-friendly.

---

## 📁 Usage

1. Clone the repository
2. Install dependencies: `npm install`
3. Set up environment variables for **Clerk, Neon DB, ArcJet**
4. Run the development server: `npm run dev`
5. Open the app at `http://localhost:3000`
6. Sign in and start journaling!

---
