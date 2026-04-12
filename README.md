
# 🍿 Movie Search, Stream & Live Polling App

A lightweight, web application that allows users to search for movies, stream them instantly, and host live real-time voting sessions with friends using a QR code. 

Built with Vanilla HTML/JS on the frontend and **Cloudflare Workers + KV** on the backend.

## ✨ Features

* **Search & Discover:** Live autocomplete search using the TMDB API.
* **Instant Streaming:** Integrated VidKing player with auto-play and theme color settings.
* **Live Room Polling:** Generates a unique QR code. Friends scan it to join a live voting room on their phones.
* **Mobile Voter UI:** When accessed via mobile scan, the app transforms into a clean, voting-only interface.
* **Dual Watchlists:**
  * **Room Poll:** Temporary lists for your current watch party.
  * **Global Master List:** A permanent, shared library. Easily copy movies from the Master List to the active Room Poll.
* **Real-time Syncing:** Bypasses browser caching to update votes and list additions dynamically across all devices.

## 🔗 URL Parameters Explained

The app uses simple URL parameters to manage rooms and device interfaces:

* `?room=YOUR_ROOM_ID`
  Determines which database instance you are connected to. If you visit the site without a room ID, it automatically generates a random 6-character room code and becomes the **Host**.
* `?vote=true`
  Triggers **Mobile Voter Mode**. It hides the search bar, video player, and host controls, rendering a streamlined mobile interface specifically for casting votes. *(Automatically added when scanning the QR code).*



## 🛠️ Setup & Installation (FROM SOURCE)

### 1. Cloudflare Backend (Database)
1. Go to your [Cloudflare Dashboard](https://dash.cloudflare.com/) and navigate to **Workers & Pages**.
2. Create a **KV Namespace** named `MOVIE_POLLS`.
3. Create a new **Worker**, paste the contents of `worker.js`, and deploy.
4. Go to the Worker's Settings > Variables > KV Namespace Bindings, and bind the variable `MOVIE_POLLS` to the KV namespace you just created.

### 2. Frontend App
1. Open `index.html`.
2. Locate the backend setup section near the bottom of the file:
   ```javascript
   const WORKER_URL = "https://your-worker-name.your-subdomain.workers.dev"; 
   const API_KEY = "YOUR_TMDB_API_KEY"; // Replace if you want to use your own TMDB key
   ```
3. Update `WORKER_URL` with the URL of your newly deployed Cloudflare Worker.
4. Host the `index.html` file anywhere (e.g., GitHub Pages, Vercel, Netlify).

## 📱 How to Use

1. **Host a Session:** Open the hosted URL on a desktop or TV. You are automatically assigned a room.
2. **Add Movies:** Search and add movies to the **Room Poll**. 
3. **Invite Friends:** Click the "Lists" button to open the sidebar and display the QR code.
4. **Vote:** Friends scan the QR code to open the Mobile UI and cast their votes. Total votes and the current leader update dynamically on all screens.
5. **Watch:** Click "Play Now" on the winning movie to launch the fullscreen streaming player.
