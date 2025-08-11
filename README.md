# BMW Automotive Infotainment System

A modern, Apple CarPlay-style infotainment system built with Node.js, Express.js, and vanilla JavaScript.

## Features

### 🚗 User Profile System
- **User 1**: Direct access to personalized infotainment options
- **User 2**: Password-protected access (password: `user2pass`)
- **User 3**: Guest access with limited features

### 🎨 Personalization
Each user has individual settings that are saved and restored:
- **Seat Arrangement**: Recline angle (0-180°) and height (low/medium/high)
- **Display Settings**: Brightness (0-100%) and color theme (auto/dark/light)
- **Personalization**: Language preference and favorite apps

### 📱 Apps & Features
- **Phone**: Keypad, contacts, call history
- **Music**: Player controls, playlist management
- **Maps**: Navigation, route planning
- **Messages**: Conversations, unread status
- **Weather**: Real-time weather updates
- **Calendar**: Event management
- **Settings**: User-specific preferences
- **BMW**: Car status monitoring
- **Podcasts & Audiobooks**: Media management

### 🌓 Theme System
- Dark mode (default)
- Light mode
- Auto theme based on system preference
- Smooth transitions between themes

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm

### Installation
1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

### Running the Application
1. Start the server:
   ```bash
   npm start
   ```
2. Open your browser and navigate to `http://localhost:3000`

### Development Mode
```bash
npm run dev
```

### Testing
```bash
npm test
```

## User Experience Flow

1. **Startup**: BMW logo animation (3 seconds)
2. **Profile Selection**: Choose from three user profiles
3. **Authentication**: User 2 requires password entry
4. **Dashboard**: Apple CarPlay-style interface with app grid
5. **App Navigation**: Tap any app icon to open it
6. **Settings**: Personalize your experience per profile
7. **Logout**: Return to profile selection

## API Endpoints

- `GET /api/status` - System status
- `GET /api/weather` - Weather information
- `GET /api/music/playlist` - Music playlist
- `GET /api/phone/contacts` - Phone contacts
- `GET /api/messages/conversations` - Message conversations
- `GET /api/settings` - User settings
- `POST /api/settings` - Update user settings

## Technical Details

### Frontend
- Vanilla JavaScript (ES6+)
- CSS Grid and Flexbox for responsive layouts
- CSS Variables for theme switching
- Local Storage for user preferences

### Backend
- Node.js with Express.js
- RESTful API design
- Static file serving
- Error handling middleware

### Testing
- Jest testing framework
- Supertest for API testing
- Comprehensive endpoint coverage

## Customization

### Adding New Users
Edit the `userProfiles` object in `public/client.js`:
```javascript
user4: {
    name: 'User 4',
    requiresPassword: true,
    password: 'user4pass',
    settings: {
        // ... user-specific settings
    }
}
```

### Adding New Apps
1. Add app icon to HTML dashboard
2. Create app page in HTML
3. Add initialization function in JavaScript
4. Update CSS for app-specific styling

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## License

MIT License - see LICENSE file for details.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

---

**Note**: This is a prototype system for demonstration purposes. Not intended for production use in actual vehicles.
