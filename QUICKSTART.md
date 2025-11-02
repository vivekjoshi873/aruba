# Quick Start Guide

## 🚀 Getting Started

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Start Development Server**
   ```bash
   npm run dev
   ```

3. **Open in Browser**
   - Navigate to: `http://localhost:5173`
   - You'll see the Login page

## 📍 Routes

- `/` - Redirects to login
- `/login` - Login page
- `/signup` - Signup page

## ✅ Testing the Forms

### Login Page
Try these email/password combinations:
- ✅ Valid: `test@example.com` / `password123`
- ❌ Invalid: `invalid-email` (shows email error)
- ❌ Invalid: `test@example.com` / `123` (shows password too short)

### Signup Page
Test the validation:
- Full Name: Must be at least 3 characters
- Email: Must be valid format
- Phone: Must be exactly 10 digits
- Password: Must have uppercase, lowercase, number, and special character
- Confirm Password: Must match password

## 🎨 Features to Notice

1. **Animated Background**: Gradient animation
2. **Password Toggle**: Click eye icon to show/hide
3. **Real-time Validation**: Errors appear as you type
4. **Smooth Animations**: Staggered entrance effects
5. **Glow Effects**: Hover over buttons to see glow
6. **Loading States**: Shows spinner during submission
7. **Glassmorphism**: Frosted glass card effect

## 🔧 Build Commands

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## 🎯 Key Technologies

- React 18
- Vite
- Tailwind CSS
- React Hook Form
- Zod validation
- Framer Motion animations
- React Router
- shadcn/ui components

Enjoy your beautiful authentication UI! 🎉

