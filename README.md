# SomgSwipe – Discover New Music Instantly

## Elevator Pitch
SongSwipe is is a Tinder-style web app where users swipe through songs from a public music API, save the ones they like, and see trending tracks update in real time.
---

## Key Features
- **Swipe Interface**: Swipe right to save a song, swipe left to skip.
- **Personal Playlist**: Your liked songs are saved to your profile.
- **Real-Time Trending**: Watch which tracks are trending live across users via WebSockets.
- **Third-Party Music API**: Songs and metadata (title, artist, album art) fetched from the iTunes Search API.
- **Authentication**: Register, login, and logout to personalize your experience.

---

## 🛠️ Technology Plan

### HTML
- Use semantic HTML to structure three main views: login/register, swipe deck, and saved playlist.
- Provide accessible buttons and labels so it works well on different devices
  
### CSS
- Responsive mobile-first design.
- Smooth swipe animations and card transitions.
- Color scheme inspired by modern music apps.

### React
- Componentized UI:
  - `LoginForm` (register/login)
  - `SwipeDeck` (the stack of song cards)
  - `Playlist` (list of saved songs)
  - `Trending` (real-time trending list)
- React Router to navigate between login, swipe deck, and playlist.

### Backend Service (Node/Express)
- **Endpoints**:
  - `POST /register` – Create new user
  - `POST /login` – Authenticate user
  - `GET /songs` – Fetch songs from third-party API and deliver to client
  - `POST /like` – Save a liked song for a user
  - `GET /playlist` – Retrieve user’s saved songs
- Calls out to iTunes Search API
- Secure token-based authentication

### Database
- Store:
  - User credentials (hashed passwords)
  - User’s liked songs (song ID, title, artist, album art URL)
- Hosted on AWS.

### WebSocket
- Push real-time trending data to all connected clients:
  - When a user swipes right, increment trending count for that song.
  - Broadcast updated trending list to all clients instantly.

---

## 🎨 Sketches / Wireframes

![SongSwipe Sketch](https://github.com/user-attachments/assets/794fc9fa-419a-4049-84c9-c5567dd52864)
![SongSwipe Sketch (1)](https://github.com/user-attachments/assets/bf5e79bd-b291-4829-8fd8-49b0f1ce565c)
![SongSwipe Sketch (2)](https://github.com/user-attachments/assets/6b5263c3-3a22-4977-81c6-d3270231683c)

---

## 📦 Project Structure (planned)
