# Weather App

A static weather dashboard built with HTML, CSS, and JavaScript. It includes a login page, a home dashboard, and separate feature pages for forecast, radar, alerts, air quality, comparison, favorites, and map views.

## Features

- Login and registration landing page
- Current weather search on the home page
- 7-day and hourly forecast views
- Radar and map pages
- Air quality and alert pages
- City comparison and favorites storage in `localStorage`

## Project Structure

- `index.html` - Login and registration entry page
- `pages/` - All feature pages
- `styles/` - All stylesheets
- `scripts/` - All page scripts
- `assets/` - Images and other static media

## How to Run

1. Open `index.html` in a browser.
2. Sign in or sign up to go to the home page.
3. Use the sidebar or page links to navigate between features.

## Notes

- The app uses the OpenWeatherMap API in the JavaScript files.
- Some pages rely on `localStorage` to share the selected city across views.
- If you open the project from a local folder, keep the `assets`, `pages`, `scripts`, and `styles` folders together at the root.
