# AI Timetable Generator (NEP 2020 Compliant)

An advanced, AI-powered timetable generation system built with React 19 and Vite. This application is specifically designed to meet the requirements of the **New Education Policy (NEP) 2020**, featuring intelligent scheduling logic for Theory and Lab subjects, workload balancing for faculty, and multi-role access control.

## 🚀 Key Features

- **Intelligent Generation Engine**: Automatically schedules classes while respecting faculty workload limits, room availability, and break times.
- **NEP 2020 Compliance**: Handles complex subject types including Basket Courses, Continuous Lab Blocks (2-hour sessions), and Theory hours.
- **Multi-Role Dashboard**:
  - **Admin**: Full control over branches, subjects, teachers, and system settings.
  - **TTO (Timetable Officer)**: Manage specific schedules and generate reports.
  - **Teacher**: View personal schedules and counseling periods.
  - **Student**: Access class-wise timetables.
- **High-Quality Export**: Integrated PDF export functionality with professional formatting using `jsPDF`.
- **Dark Mode Support**: Sleek, modern UI with dynamic theme switching.
- **Persistence**: Local storage integration ensures your data is saved between sessions without needing a backend for demo purposes.

## 🛠️ Tech Stack

- **Frontend**: React 19, Vite
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **PDF Generation**: jsPDF, jsPDF-AutoTable
- **State Management**: React Hooks & LocalStorage

## 📦 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/ai-timetable-generator-nep2020.git
   cd ai-timetable-generator-nep2020
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

4. **Build for production:**
   ```bash
   npm run build
   ```

## 🔐 Demo Credentials

Use the following accounts to test different roles within the application:

| Role | Username | Password |
| :--- | :--- | :--- |
| **Admin** | `admin` | `admin123` |
| **TTO** | `tto1` | `tto123` |
| **Teacher** | `teacher1` | `teacher123` |
| **Student** | `student1` | `student123` |

## 📂 Project Structure

- `src/App.jsx`: Main application logic and core generation engine.
- `src/components/ProfessionalTimetable.jsx`: Component for professional timetable rendering.
- `src/styles/`: Application styles (index.css, App.css).
- `src/assets/`: Static assets and images.
- `public/`: Public static files.

## 📄 License

This project is licensed under the **MIT License**.

---
Built with ❤️ for educational excellence.
