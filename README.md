This is a Vue.js single-page application built for Module 1 – Frontend Web Development (Exercise 03).
The app dynamically displays property listings around Cape Town and allows users to:

Search for properties

Sort by price

Bookmark/favourite listings

View “Not Available” indicators

The project uses Vue 3 + Vite with a simple, student-friendly Options API structure.

📌 Project Overview

The Property Mini-Listings app includes:

A header that displays the total number of properties and how many were bookmarked

A search bar to filter by title or location

A price sorting dropdown (Low → High / High → Low)

A grid of property cards showing:

Title

Location

Type

Price

Image

Availability

A Bookmark button for each listing

A Not Available badge on unavailable properties

🧩 Features

✔ Search properties by title or location
✔ Sort by price (ascending or descending)
✔ Bookmark counter
✔ Reusable components
✔ Dynamic rendering with props and events
✔ “Not Available” visual badge
✔ Responsive grid layout
✔ Clean component structure

📁 Project Structure
src/
│── App.vue
│── main.js
│
├── components/
│     ├── SearchBar.vue
│     ├── PropertyList.vue
│     └── PropertyCard.vue
│
└── assets/
      └── style.css

🚀 How to Run the Project Locally
1️⃣ Install dependencies
npm install

2️⃣ Start the development server
npm run dev

3️⃣ Open in browser

Go to the link shown in the terminal, usually:

http://localhost:5173/

📸 Screenshot

(Place your screenshot in src/assets/ and update the path below.)

![App Screenshot](Cape-town-properties.png)

🛠️ Technologies Used

Vue 3

Vite

JavaScript

HTML & CSS

Options API

Component-based architecture


📝 Author

Bukho Kawu
