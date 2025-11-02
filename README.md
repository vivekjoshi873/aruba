# Auth UI - Login & Signup Pages

A beautiful, modern authentication UI built with React, Tailwind CSS, and shadcn/ui components. Features smooth animations, comprehensive form validation, and a responsive design.

## 🎨 Features

### Login Page
- ✅ Email validation (format checking)
- ✅ Password validation (minimum 8 characters)
- ✅ Password visibility toggle
- ✅ Remember me checkbox
- ✅ Forgot password link
- ✅ Smooth animations using Framer Motion
- ✅ Loading states

### Signup Page
- ✅ Full name validation
- ✅ Email validation (format checking)
- ✅ Phone number validation (10 digits)
- ✅ Strong password requirements:
  - Minimum 8 characters
  - At least one uppercase letter
  - At least one lowercase letter
  - At least one number
  - At least one special character
- ✅ Confirm password matching
- ✅ Terms & Conditions checkbox
- ✅ Password visibility toggle for both fields
- ✅ Smooth animations using Framer Motion
- ✅ Loading states

### UI/UX Enhancements
- 🎨 Beautiful gradient animated backgrounds
- ✨ Glassmorphism card effects
- 🌟 Glow-on-hover button effects
- 🎭 Staggered entrance animations
- 📱 Fully responsive design
- 🔤 Clean typography and spacing
- 🎯 Accessible form labels and inputs
- 💫 Framer Motion transitions

## 🛠️ Tech Stack

- **React 18** - UI library
- **Vite** - Build tool
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - High-quality UI components
- **React Hook Form** - Form state management
- **Zod** - Schema validation
- **Framer Motion** - Animation library
- **React Router** - Client-side routing
- **Lucide React** - Beautiful icons

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager

## 🚀 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd project_4
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

## 📁 Project Structure

```
project_4/
├── src/
│   ├── components/
│   │   └── ui/
│   │       ├── button.jsx      # Reusable button component
│   │       ├── card.jsx        # Card container components
│   │       ├── input.jsx       # Input field component
│   │       └── label.jsx       # Label component
│   ├── pages/
│   │   ├── Login.jsx          # Login page
│   │   └── Signup.jsx         # Signup page
│   ├── lib/
│   │   └── utils.js           # Utility functions
│   ├── App.jsx                # Main app component with routing
│   ├── main.jsx               # Application entry point
│   └── index.css              # Global styles
├── index.html                 # HTML template
├── package.json               # Dependencies
├── vite.config.js             # Vite configuration
├── tailwind.config.js         # Tailwind configuration
└── postcss.config.js          # PostCSS configuration
```

## 🎯 Key Components

### Login Component
```12:14:src/pages/Login.jsx
const Login = () => {
  const [showPassword, setShowPassword] = useState(false)
```

- Implements email and password validation
- Password visibility toggle
- Form state management with React Hook Form
- Zod schema validation
- Framer Motion animations

### Signup Component
```12:16:src/pages/Signup.jsx
const Signup = () => {
  const [showPassword, setShowPassword] = useState(false)
  const [showConfirmPassword, setShowConfirmPassword] = useState(false)
```

- Comprehensive form validation
- Strong password requirements
- Password confirmation
- Additional fields (name, phone)
- Animated form elements

### Reusable UI Components

All UI components follow shadcn/ui patterns:
- **Button**: Multiple variants (default, outline, ghost, etc.)
- **Input**: Styled input fields with focus states
- **Label**: Accessible form labels
- **Card**: Flexible card containers

## 🔐 Validation Rules

### Email Validation
- Required field
- Must be a valid email format

### Password Validation
- Minimum 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character

### Phone Validation
- Required field
- Must be exactly 10 digits
- Numbers only

## 🎨 Styling

- **Primary Colors**: Purple to Pink gradient
- **Background**: Animated gradient background
- **Card Style**: Glassmorphism with backdrop blur
- **Typography**: Clean, modern font stack
- **Spacing**: Consistent Tailwind spacing scale
- **Animations**: Smooth Framer Motion transitions

## 📱 Responsive Design

The UI is fully responsive and works seamlessly on:
- 📱 Mobile devices (320px+)
- 📱 Tablets (768px+)
- 💻 Desktops (1024px+)
- 🖥️ Large screens (1440px+)

## 🧪 Code Quality

- ✅ Proper comments throughout the code
- ✅ Clean and standardized code structure
- ✅ Consistent naming conventions
- ✅ Reusable components
- ✅ Type-safe validation with Zod
- ✅ Accessible form elements
- ✅ SEO-friendly HTML structure

## 🚀 Build for Production

To create a production build:

```bash
npm run build
```

The built files will be in the `dist` directory.

To preview the production build:

```bash
npm run preview
```

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Developer

Built with ❤️ for modern web development

---

## 🌟 Additional Features You Can Add

- [ ] Dark mode toggle
- [ ] Social login buttons (Google, GitHub, etc.)
- [ ] Password strength indicator
- [ ] Email verification flow
- [ ] Two-factor authentication
- [ ] Remember me functionality persistence
- [ ] Real backend integration
- [ ] User dashboard after login

---

**Made with React, Tailwind CSS, and lots of ☕**

