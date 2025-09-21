# 📌 Professional Authentication System

A **modern, responsive, and fully functional authentication system** built with **HTML, CSS, and JavaScript**.  
Designed for a professional look with **Login, Signup, Reset Password pages**, and **Dark Mode**.  

---

## 🌟 Features

### 1️⃣ General Features
- **Responsive Design**: Compatible with Desktop, Tablet, and Mobile.  
- **RTL & LTR Support**: Works perfectly for Arabic and English layouts.  
- **Modern UI/UX**: Clean cards, smooth shadows, hover effects, and rounded corners.  
- **Single CSS File**: All pages share `style.css` for consistent styling.  
- **Animated Gradient Background**: Smooth moving color gradient.  
- **Floating Shapes**: Subtle decorative shapes behind the cards for professional look.  
- **Dark Mode**: Toggle between Light/Dark mode with state saved across pages.  

---

### 2️⃣ Login Page
- Email and Password inputs with **hover & focus animations**.  
- **Password Toggle** icon to show/hide password.  
- **Remember Me** checkbox.  
- **Forgot Password** link to Reset Password page.  
- **Submit Button** with hover & active effects.  
- **Error Message** displayed dynamically.  

---

### 3️⃣ Signup Page
- Inputs for **Username, Email, Password, Confirm Password**.  
- Password toggle feature.  
- Form validation for **password match**.  
- Link to **Login Page** if the user already has an account.  
- Same design, animations, and dark mode as Login page.  

---

### 4️⃣ Reset Password Page
- Inputs for **Email, New Password, Confirm New Password**.  
- Password toggle icon for new password field.  
- Form validation for **new passwords match**.  
- Link to **Login Page** after reset.  
- Same modern design and dark mode support.  

---

### 5️⃣ Dark Mode
- Works on **all pages**.  
- State saved in **Local Storage** to keep preference across pages.  
- Smooth transition with **CSS variables** for colors.  
- Compatible with all elements: inputs, cards, buttons, texts, error messages.  

---

### 6️⃣ JavaScript Features
- Interactive form validations for all pages.  
- Toggle password visibility.  
- Dark Mode toggle with **Local Storage** persistence.  
- Dynamic error messages.  
- Separate JS files for clean logic:  
  - `js/app.js` → Login  
  - `js/signup.js` → Signup  
  - `js/reset.js` → Reset Password  

---

### 7️⃣ Professional Design Details
- Smooth **Hover & Focus Animations** on inputs and buttons.  
- **Card lift effect** on hover for depth.  
- Clean, readable typography: Segoe UI font.  
- Fully compatible with **RTL layouts** (Arabic).  

---

### 8️⃣ File Structure
project-folder/
│
├── index.html             # Login Page
├── signup.html            # Signup Page
├── reset-password.html    # Reset Password Page
│
├── css/
│   └── style.css          # Shared CSS file with dark mode
│
└── js/
├── app.js             # Login JS + Dark Mode
├── signup.js          # Signup JS + Dark Mode
└── reset-password.js  # Reset Password 
JS + Dark Mode
---

### ✅ Usage
1. Clone or download the repository.  
2. Open `index.html` in a browser.  
3. Toggle between **Dark/Light mode** using the 🌙 / ☀️ button.  
4. Navigate between **Login, Signup, and Reset Password pages**.  
5. All interactions handled by **JavaScript** – no backend required for demo.
