# LockForge – Modern Password Generator PWA

LockForge is a sleek, minimal, and privacy‑friendly password generator that helps you create strong passwords in seconds.  
It runs entirely in your browser, stores nothing on any server, and now supports **Progressive Web App (PWA)** installation so you can use it like a native app on desktop and mobile.

---

## Features

- **Strong password generation**
  - Adjustable length (6–32 characters).
  - Toggle **uppercase**, **lowercase**, **numbers**, and **symbols**.
  - Instant visual output with copy‑friendly styling.

- **Saved passwords (local only)**
  - Save generated passwords into a local list.
  - Data is stored in `localStorage` only on your device.
  - Download all saved passwords to a `.txt` file.

- **Light / dark theme**
  - One‑click theme toggle button.
  - Theme preference is remembered across sessions.

- **PWA / installable app**
  - Installable on desktop and mobile browsers (Chrome, Edge, etc.).
  - Works offline after first load via a service worker cache.
  - Standalone app window with custom icon and theme color.

- **Modern UI**
  - Clean, responsive layout that works well on phones, tablets, and desktops.
  - Smooth transitions and card‑style panel for controls and results.

---

## Tech Stack

- **HTML5** – Static single‑page layout.
- **CSS3** – Custom design with CSS variables and responsive layout.
- **Vanilla JavaScript** – Password generation logic, theming, local storage, and service worker registration.
- **PWA Essentials**
  - `manifest.webmanifest` – App metadata, name, icons, colors, display mode.
  - `service-worker.js` – Asset caching and offline support.

---

## Project Structure

Key files in the main app folder:

- `index.html` – Main UI and structure of the app.
- `style.css` – All styling (light/dark theme, layout, responsiveness).
- `script.js` – Core logic (password generation, save/download, theme toggle, PWA registration).
- `manifest.webmanifest` – Web app manifest for PWA installs.
- `service-worker.js` – Service worker for caching and offline behavior.
- `icons/icon-192.svg` – App icon (192×192).
- `icons/icon-512.svg` – App icon (512×512).

---

## Running the App Locally

PWAs must be served over HTTP(S), not opened directly via `file://`.  
Use any simple static server from the **outer** project directory that contains the inner `lockforge.com-main` folder.

### Option 1: Using `npx serve` (Node.js)

1. Install Node.js if you don’t have it.
2. In a terminal, navigate to the folder that contains the `lockforge.com-main` app directory.
3. Run:

   ```bash
   npx serve .
   ```

4. Open the printed URL in your browser (e.g. `http://localhost:3000`) and then navigate into the `lockforge.com-main` path if needed.

### Option 2: Using any static server

You can also use:

- VS Code “Live Server” extension.
- Python’s simple HTTP server:

  ```bash
  python -m http.server 8000
  ```

Serve the folder that contains `index.html` (the inner `lockforge.com-main` directory) and open it in your browser.

---

## Installing as a PWA

Once the app is served over HTTP(S) and opened in a supported browser:

### Desktop (Chrome / Edge)

1. Open the LockForge page.
2. Look for an **“Install app”** / **“Install LockForge”** icon in the address bar, or open the browser menu.
3. Click **Install**.
4. LockForge will appear as a standalone window and in your OS’s app launcher.

### Android (Chrome / Edge)

1. Open the LockForge URL on your phone.
2. After a moment, you may see an **“Install app”** prompt or a banner.
3. If not, open the browser menu and tap **“Install app”** or **“Add to Home screen”**.
4. The app icon will be added to your home screen, and the app will open fullscreen.

### iOS (Safari – limited PWA support)

1. Open the LockForge URL in Safari.
2. Tap the **Share** button.
3. Choose **Add to Home Screen**.
4. Use the home screen icon to launch LockForge like an app.

---

## Offline Behavior

The service worker (`service-worker.js`) caches the core assets:

- HTML (`index.html`)
- CSS (`style.css`)
- JS (`script.js`)
- Manifest and icons

After the first successful load:

- The app continues to work offline for generating and saving passwords.
- Local saved passwords remain available via `localStorage`.

> Note: If you make code changes, browsers may keep an old cache until the service worker updates. To force a refresh, you can do a hard reload or clear the site data in the browser dev tools.

---

## Security Notes

- All password generation and storage happen **entirely in the browser**.
- No passwords are transmitted to any server.
- Saved passwords are stored in `localStorage` on the user’s device and are visible to anyone who has physical or browser access.

If you plan to use this in production or share it with others:

- Encourage users not to save highly sensitive passwords for long‑term storage in the browser.
- Consider clearing saved passwords after exporting or on shared/public machines.

---

## Customization

- **Styling**
  - Tweak colors, spacing, and layout in `style.css`.
  - Adjust light/dark theme values via CSS variables at the top of the file.

- **Password rules**
  - Edit character sets or add new options in `script.js`.
  - For example, you can add more symbol sets or restrict characters for specific systems.

- **Branding**
  - Update `manifest.webmanifest` with a different app name, description, and theme colors.
  - Replace `icons/icon-192.svg` and `icons/icon-512.svg` with your own artwork (keeping the same sizes).

---

## Roadmap Ideas

Potential future enhancements:

- Copy‑to‑clipboard button for generated passwords.
- Per‑entry delete / clear‑all for saved passwords.
- Password strength meter / entropy estimation.
- Optional passphrase generator (words instead of symbols).
- Multi‑language support.

---

## License

You’re free to modify and adapt this project for your own use.  
If you’d like, you can add a formal license (e.g. MIT) here to clarify how others may reuse it.

# lockforge.com