# Blood Donor Finder System

A single-page web application to search blood donors by blood group and city, add new donors, and toggle donor availability in real time.

## Features
- **Filter & Search:** Filter donors by blood group (`A+`, `A-`, `B+`, `B-`, `O+`, `O-`, `AB+`, `AB-`) and search by city with one-click reset.
- **Add New Donor:** Register new donors with name, blood group, city, and 10-digit phone number.
- **Availability Toggle:** Switch donor status between **Available** and **Unavailable** live in the table.

## Project Structure
- `index.html` — Application layout and donor table/form structure
- `style.css` — Responsive styling and availability status badges
- `donors.js` — Initial donor dataset
- `render.js` — Dynamic table rendering and status formatting
- `search.js` — Blood group filter, city search, and reset logic
- `actions.js` — Add donor and availability toggle handlers

## Team Members
- **Monika P.V.** (`4AL25CS083`) — UI & Integration (`monika-ui`)
- **Mithun** (`4AL25CS081`) — Table Rendering (`mithun-render`)
- **Mohit** (`4AL25CS082`) — Donor Data Module (`mohit-donors`)
- **Monitha** (`4AL25CS084`) — Donor Actions (`monitha-actions`)
- **Muhammad Ayaan** — Search & Filter (`ayaan-search`)
