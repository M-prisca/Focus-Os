# 🌿 FocusOS

**FocusOS** is a productivity web app that unifies the power of **Trello**, **Toggl Track**, and **Google Calendar** into one platform — helping individuals and teams manage **tasks, time, and schedules** without switching between tools.

---

## 🚀 Features (v1)

| Feature                          | Description                                                                           |
| -------------------------------- | ------------------------------------------------------------------------------------- |
| 🧩 **Kanban Board**              | Organize projects and tasks with drag-and-drop columns (To-Do, In-Progress, Done).    |
| ⏱️ **Time Tracker**              | Start, pause, and stop tracking time spent on each task.                              |
| 📅 **Calendar View**             | Schedule tasks visually in a weekly or monthly calendar.                              |
| 📊 **Reports Dashboard**         | View charts showing time spent per project, planned vs. actual, and completion rates. |
| 🌗 **Light/Dark Mode**           | Simple toggle to stay focused in any environment.                                     |
| 🔐 **Authentication (optional)** | User login and account management (to be added in later versions).                    |

---

## 🧠 Project Goals

- Reduce the friction of switching between multiple productivity apps.
- Help users align **planned schedules** with **actual productivity**.
- Offer a unified workspace that supports both **task planning** and **time awareness**.

---

## 🏗️ Tech Stack

| Area                    | Technology                               |
| ----------------------- | ---------------------------------------- |
| **Frontend**            | React (Vite) + Tailwind CSS              |
| **State Management**    | React Context API (or Redux for scaling) |
| **Backend (future)**    | Node.js + Express + MongoDB              |
| **Deployment (future)** | Vercel / Render / Docker                 |

---

## ⚙️ Installation

```bash
# 1️⃣ Clone the repository
git clone https://github.com/your-username/focusos.git
cd focusos

# 2️⃣ Install dependencies
npm install

# 3️⃣ Run development server
npm run dev
```

## 📁 Folder Structure

focusos/
├── src/

│ ├── components/ # Reusable components (Sidebar, TimerWidget, etc.)

│ ├── pages/ # Views (Dashboard, Projects, Calendar, Reports)

│ ├── context/ # App-wide contexts (Auth, Task, Timer)

│ ├── utils/ # Helper functions

│ ├── App.jsx # Main app structure

│ └── main.jsx # Entry point

## 🧩 Roadmap

| Version  | Description                                           |
| -------- | ----------------------------------------------------- |
| **v1.0** | Kanban Board + Calendar + Timer (MVP)                 |
| **v2.0** | Add Notion-style pages + Note linking                 |
| **v3.0** | Team collaboration, real-time sync, and cloud backend |
| **v4.0** | AI productivity assistant and insights dashboard      |

---

## 🧑‍💻 Author

**Prisca Masereli**  
Software Engineering Student | React Developer | Innovator  
🌍 Kigali, Rwanda

---

## 💬 Contribution

Pull requests are welcome!  
If you'd like to suggest an enhancement or report a bug:

1. **Fork** the repository
2. **Create** a new branch
   ```bash
   git checkout -b feature-name
   ```
3. **Commit your changes**

   ```bash
   git commit -m "Add new feature"
   ```

4. **Push to your branch**

   ```bash
   git push origin feature-name
   ```
