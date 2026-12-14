# Smart Campus — Tailwind CSS Website

A responsive website based on the uploaded Smart Campus HTML demo.

## Included
- Responsive dashboard and mobile navigation
- Login and registration demo
- Campus location search
- Room search, status filter and availability updates
- Event listing and add-event form
- Campus resource cards
- Browser persistence using localStorage and sessionStorage
- Tailwind CSS utility classes (loaded from the official CDN)

## Run it
1. Extract `SmartCampusTailwind.zip`.
2. Open the `SmartCampusTailwind` folder.
3. Open `index.html` in Chrome, Edge or Firefox.
4. For a local development server, open a terminal in this folder and run:
   - `python -m http.server 8000`
   - Then visit `http://localhost:8000`

An internet connection is required for the Tailwind CDN script.

## Demo account
Choose **Create account**, enter an email address and a password with at least 6 characters, then sign in.

## Important limitations
- This is a front-end demonstration. Accounts and app data are stored in the current browser only; there is no hosted backend or shared database.
- The password digest is for demonstration only. Do not use this as production authentication. A real deployment needs a secure backend, salted password hashing, HTTPS, validation, authorization and account recovery.
- Campus destinations are sample entries. The website does not yet have real campus addresses, GPS, indoor positioning or turn-by-turn directions.
- Tailwind is loaded using its CDN for easy setup. For production deployment, install Tailwind as part of a Vite/build workflow.
