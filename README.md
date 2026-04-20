Entertainment Gallery - Guilty Pleasure Edition
This project is my submission for Work Requirement 3. 

As I feel like I am musically born to late, I chose "Guilty Pleasure Songs" as the theme, featuring 80s classics and retro hits. The app is built with React and React Bootstrap.

How to run the app
Clone the repository from GitHub.

Run npm install in your terminal to install dependencies.

Run npm start to launch the app in your browser.

Technical Implementation
Shared State and Custom Hook
Instead of hardcoding the song data into the UI, I created a custom hook called useSongs.js.

Custom Hook: This hook manages the song data and logic separately from the visual components.

Shared State: I used useState inside the hook to store the array of songs. This state is then shared with App.js, which maps through the data to render the cards.

Responsive Layout
The app follows the required grid behavior using React Bootstrap's Container, Row, and Col components:

Mobile (sm): 1 card per row.

Tablet (md): 2 cards per row.

Desktop (lg): 3 cards per row.

Components
All cards are built using a reusable SongCard.js component. It receives data (title, artist, description, and image) through structured props, making the code clean and easy to maintain.

Styling
I added a custom "Jukebox" theme in App.css. It features dark backgrounds, neon borders, and Google Fonts (Monoton and Bungee) to give it a retro 80s look. All images are set to a portrait orientation (300x450px) as specified in the assignment.

