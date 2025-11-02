# Installation & Testing Guide

## 📦 Installation Steps

### 1. Install Dependencies

Open your terminal in the project directory and run:

```bash
npm install
```

This will install all required packages including:
- React & React DOM
- Vite (build tool)
- Tailwind CSS
- React Router
- React Hook Form
- Zod validation
- Framer Motion
- shadcn/ui dependencies

**Expected output:** Dependencies installed successfully, no errors

### 2. Start Development Server

```bash
npm run dev
```

**Expected output:**
```
VITE v5.4.x  ready in xxx ms

➜  Local:   http://localhost:5173/
➜  Network: use --host to expose
```

### 3. Open in Browser

Navigate to: **http://localhost:5173**

You should see the **Login page** with:
- Animated gradient background
- White frosted glass card in center
- Decorative floating blob animations
- Email and Password input fields
- "Sign In" button

---

## ✅ Testing Checklist

### Login Page Tests

#### Test 1: Empty Form Submission
1. Click "Sign In" without entering anything
2. ✅ Should show: "Email is required" and "Password is required"

#### Test 2: Invalid Email
1. Enter email: `invalid-email`
2. Enter password: `password123`
3. ✅ Should show: "Invalid email address"

#### Test 3: Short Password
1. Enter email: `test@example.com`
2. Enter password: `123`
3. ✅ Should show: "Password must be at least 8 characters"

#### Test 4: Valid Login
1. Enter email: `user@example.com`
2. Enter password: `password123`
3. Click "Sign In"
4. ✅ Should show loading spinner
5. ✅ After 1.5s: Alert "Login successful! Welcome back."

#### Test 5: Password Toggle
1. Enter any password
2. Click eye icon
3. ✅ Password should toggle between hidden/visible

#### Test 6: Navigation
1. Click "Sign up" link at bottom
2. ✅ Should navigate to Signup page

---

### Signup Page Tests

#### Test 1: Empty Form Submission
1. Click "Create Account" without entering anything
2. ✅ Should show multiple validation errors

#### Test 2: Short Name
1. Enter name: `AB`
2. ✅ Should show: "Full name must be at least 3 characters"

#### Test 3: Invalid Phone
1. Enter phone: `123`
2. ✅ Should show: "Phone number must be 10 digits"

#### Test 4: Weak Password
1. Try password: `weakpass`
2. ✅ Should show detailed error about uppercase, number, special char

#### Test 5: Password Mismatch
1. Enter password: `StrongPass123!`
2. Enter confirm: `DifferentPass123!`
3. ✅ Should show: "Passwords don't match"

#### Test 6: Strong Password
1. Enter password: `StrongPass123!`
2. ✅ No errors should appear

#### Test 7: Valid Signup
1. Fill all fields correctly
2. Check "Terms & Conditions"
3. Click "Create Account"
4. ✅ Should show loading spinner
5. ✅ After 1.5s: Alert "Account created successfully!"

#### Test 8: Navigation
1. Click "Sign in" link at bottom
2. ✅ Should navigate back to Login page

---

## 🎨 UI/UX Verification

### Visual Checks
- ✅ Animated gradient background flows smoothly
- ✅ Decorative blob animations move in background
- ✅ Cards have frosted glass effect
- ✅ Icons appear in inputs
- ✅ Error messages have red color
- ✅ Buttons have gradient backgrounds
- ✅ Hover effects work on buttons and links
- ✅ Loading spinner rotates smoothly

### Animations
- ✅ Elements fade in on page load
- ✅ Elements appear with staggered timing
- ✅ Smooth transitions when switching pages
- ✅ Hover effects activate smoothly

### Responsiveness
- ✅ Works on mobile (320px+)
- ✅ Works on tablet (768px+)
- ✅ Works on desktop (1920px+)
- ✅ Form remains centered at all sizes

### Accessibility
- ✅ All inputs have labels
- ✅ Form fields are keyboard navigable
- ✅ Focus states visible
- ✅ Screen reader friendly (if using NVDA/JAWS)

---

## 🔧 Troubleshooting

### Issue: "Module not found" error

**Solution:**
```bash
rm -rf node_modules package-lock.json
npm install
```

### Issue: Port 5173 already in use

**Solution:**
```bash
# On Windows PowerShell
netstat -ano | findstr :5173
taskkill /PID <PID_NUMBER> /F

# Or use a different port
npm run dev -- --port 3000
```

### Issue: Tailwind styles not applying

**Solution:**
1. Check that `index.css` is imported in `main.jsx`
2. Verify `tailwind.config.js` is in root directory
3. Restart dev server

### Issue: "require is not defined" in tailwind.config

**Solution:** Already fixed - uses ES module syntax now

---

## 📊 Build for Production

### Create Production Build

```bash
npm run build
```

**Expected output:**
```
vite v5.x.x building for production...
✓ 123 modules transformed
dist/index.html                  0.50 kB
dist/assets/index-xxxxx.css     xx.xx kB
dist/assets/index-xxxxx.js     xxx.xx kB
```

### Preview Production Build

```bash
npm run preview
```

Opens production build at http://localhost:4173

---

## 🎯 Success Criteria

Your project is successful if:

✅ All tests pass
✅ No console errors
✅ Animations work smoothly
✅ Forms validate correctly
✅ Navigation works
✅ Responsive on all screen sizes
✅ Builds without errors
✅ Professional appearance

---

## 📝 Final Checklist

Before submission, verify:

- [ ] All files are committed to git
- [ ] README.md is complete
- [ ] No console errors in browser
- [ ] Forms validate as expected
- [ ] Animations are smooth
- [ ] Code is clean and commented
- [ ] Build succeeds
- [ ] Works on multiple browsers
- [ ] Mobile responsive
- [ ] Professional appearance

---

**🎉 If all tests pass, your project is ready for submission!**

Good luck with your shortlisting! 🚀

