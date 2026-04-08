# WebinarHub - Educational Webinars & Workshops Platform

A modern React + Vite web application for hosting and managing educational webinars and workshops online.

## Features

### User Features
- **User Registration & Authentication** - Sign up and login securely
- **Browse Webinars** - Explore upcoming, live, and completed webinars
- **Search & Filter** - Find webinars by category or keyword
- **Register for Webinars** - Join webinars of interest
- **Access Recordings** - Download presentation slides and videos
- **My Webinars** - Track registered webinars and attendance

### Admin Features
- **Create Webinars** - Schedule new webinars with detailed information
- **Manage Webinars** - Edit, delete, and monitor webinar details
- **Registration Analytics** - View participant registration and attendance
- **Resource Management** - Upload and manage post-event materials
- **Live Streaming** - Stream webinars in real-time

## Tech Stack

- **Frontend Framework**: React 18
- **Build Tool**: Vite
- **Language**: JavaScript (ES6+)
- **State Management**: Zustand
- **Routing**: React Router v6
- **Styling**: CSS3 with Custom Variables

## Project Structure

```
src/
├── components/
│   ├── Header.jsx          # Navigation header
│   ├── Header.css
│   ├── Footer.jsx          # Footer component
│   ├── Footer.css
│   ├── WebinarCard.jsx     # Webinar card component
│   └── WebinarCard.css
├── pages/
│   ├── Home.jsx            # Landing page
│   ├── Login.jsx           # Login page
│   ├── Register.jsx        # Registration page
│   ├── Browse.jsx          # Browse webinars page
│   ├── WebinarDetail.jsx   # Webinar details page
│   ├── MyWebinars.jsx      # User's webinars page
│   └── AdminDashboard.jsx  # Admin dashboard
├── store/
│   ├── authStore.js        # Authentication state management
│   └── webinarStore.js     # Webinar state management
├── services/
│   └── apiService.js       # API service (mock)
├── hooks/
│   └── useCustom.js        # Custom React hooks
├── utils/
│   ├── helpers.js          # Utility functions
│   └── mockData.js         # Mock data
├── styles/
│   └── global.css          # Global styles
├── App.jsx                 # Main App component
├── App.css                 # App styles
└── main.jsx                # Application entry point
```

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
cd fsad pro
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The application will open in your browser at `http://localhost:3000`

## Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint

## Demo Credentials

### User Account
- Email: `user@example.com`
- Password: `password123`

### Admin Account
- Email: `admin@example.com`
- Password: `password123`

## Features Explained

### Home Page
- Hero section with call-to-action
- Display of live webinars
- Featured upcoming webinars
- Feature highlights
- Platform benefits overview

### Browse Page
- Search functionality
- Category filtering
- Webinar registration
- Real-time list updates

### Webinar Details
- Complete webinar information
- Instructor profile
- Participant statistics
- Live stream link (for active webinars)
- Resource downloads
- Registration management

### Admin Dashboard
- Platform overview statistics
- Create new webinars
- Manage existing webinars
- Track registrations and participation

### My Webinars
- View registered webinars
- Organize by status (upcoming, live, completed)
- Access webinar resources
- Unregister from webinars

## Architecture

### State Management
The application uses Zustand for state management with two main stores:

- **authStore** - Handles authentication and user state
- **webinarStore** - Manages webinar data and registrations

### API Service
Mock API service (`apiService.js`) simulates backend operations including:
- Webinar CRUD operations
- User registration management
- Resource management
- Search functionality

## Styling

The application uses a custom CSS design system with:
- CSS Variables for theming
- Responsive Grid Layout
- Mobile-first approach
- Semantic HTML structure

## Future Enhancements

- Real backend API integration
- Email notifications
- Video streaming with WebRTC
- Certificate generation
- Advanced analytics dashboard
- Payment integration
- Social sharing features
- User profiles and preferences
- Review and rating system

## Contributing

Feel free to submit issues and enhancement requests!

## License

MIT License - feel free to use this project for your own purposes.

## Support

For issues or questions, please create an issue in the repository.
