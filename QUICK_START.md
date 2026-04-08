# 🚀 WebinarHub - Quick Start Guide

## Installation Steps

### Step 1: Navigate to Project Directory
```bash
cd "c:\Users\gurra\Desktop\fsad pro"
```

### Step 2: Install Dependencies
```bash
npm install
```

This will install all required packages:
- react & react-dom
- react-router-dom (for routing)
- zustand (for state management)
- axios (for HTTP requests)
- date-fns (for date formatting)
- vite (build tool)

### Step 3: Start Development Server
```bash
npm run dev
```

The application will automatically open in your browser at `http://localhost:3000`

### Step 4: Start Building!

---

## 📁 Project Structure Overview

```
src/
├── components/        # Reusable React components
├── pages/            # Page components (Home, Login, Browse, etc.)
├── store/            # Zustand state management stores
├── services/         # API service (currently mock)
├── hooks/            # Custom React hooks
├── utils/            # Helper functions and mock data
├── styles/           # Global CSS styles
├── App.jsx           # Main app component
└── main.jsx          # Entry point
```

---

## 🎯 Key Pages

### Public Pages
- **Home** (`/`) - Landing page with features
- **Login** (`/login`) - User login
- **Register** (`/register`) - User registration

### Authenticated Pages
- **Browse** (`/browse`) - Browse all webinars
- **Webinar Detail** (`/webinar/:id`) - View webinar details
- **My Webinars** (`/my-webinars`) - User's registered webinars

### Admin Pages
- **Admin Dashboard** (`/admin`) - Admin webinar management

---

## 🔐 Demo Accounts

### Regular User
```
Email: user@example.com
Password: password123
```

### Admin User (access admin dashboard)
```
Email: admin@example.com
Password: password123
```

---

## 📝 Available Commands

```bash
# Development server with hot reload
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run linter
npm run lint
```

---

## 🎨 Features Implemented

### ✅ Authentication
- User login and registration
- Form validation
- Session persistence

### ✅ Webinar Browsing
- Search webinars
- Filter by category
- View webinar details
- Live webinar indicator

### ✅ User Features
- Register for webinars
- Unregister from webinars
- Track registered webinars
- Download resources

### ✅ Admin Features
- Create new webinars
- Edit webinar details
- Delete webinars
- View registration analytics

### ✅ UI/UX
- Responsive design (mobile, tablet, desktop)
- Dark/light theme support (via CSS variables)
- Loading states
- Error handling
- Form validation

---

## 🔧 Development Tips

### Adding a New Page
1. Create file in `src/pages/YourPage.jsx`
2. Add route in `src/App.jsx`
3. Create corresponding CSS file if needed

### Using State Management
```javascript
import { useAuthStore } from '../store/authStore'

// In your component
const { user, isAuthenticated, logout } = useAuthStore()
```

### Making API Calls
```javascript
import { apiService } from '../services/apiService'

// Example
const webinars = await apiService.getWebinars()
```

### Using Custom Hooks
```javascript
import { useAuth, useLocalStorage, useFetch } from '../hooks/useCustom'

// In your component
const { user, isAuthenticated, logout } = useAuth()
const [savedData, setSavedData] = useLocalStorage('key', defaultValue)
```

---

## 📚 File Locations Reference

| Feature | File Location |
|---------|--------------|
| Authentication Logic | `src/store/authStore.js` |
| Webinar Data Management | `src/store/webinarStore.js` |
| API Mock Service | `src/services/apiService.js` |
| Utility Functions | `src/utils/helpers.js` |
| Mock Data | `src/utils/mockData.js` |
| Global Styles | `src/styles/global.css` |
| App Styles | `src/App.css` |

---

## 🐛 Troubleshooting

### Port 3000 Already in Use
If port 3000 is in use, Vite will use port 3001 automatically.

### Dependencies Not Installing
```bash
# Clear npm cache and reinstall
npm cache clean --force
npm install
```

### Changes Not Reflecting
Make sure the development server is running with `npm run dev`

---

## 🚀 Deployment

To build for production:
```bash
npm run build
```

This creates a `dist/` folder with optimized production files.

To preview the production build locally:
```bash
npm run preview
```

---

## 📖 Next Steps

1. Customize the styling in `src/styles/global.css`
2. Update mock data in `src/utils/mockData.js`
3. Connect to a real backend by updating `src/services/apiService.js`
4. Add more features as needed
5. Deploy the application

---

## 💡 Quick Tips

- Hot reload works automatically when you save files
- Check browser console for any errors
- Use React DevTools browser extension for debugging
- Use Zustand DevTools for state management debugging

---

## 📧 Support

For issues or questions:
1. Check the README.md for detailed documentation
2. Review PROJECT_SUMMARY.md for file structure
3. Check browser console for error messages

---

**Happy coding! 🎉**
