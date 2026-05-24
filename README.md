Project Type:
Movie Ticket Booking Application

Tech Stack:

Frontend: React, Vite, JavaScript (JSX), React Router DOM, Tailwind CSS, Clerk (for authentication), react-hot-toast, react-player, lucide-react

Backend: Node.js, Express.js, MongoDB , Mongoose, Stripe (for payments), Nodemailer, Inngest (background job processing)


Architecture:
Full-stack JavaScript application with a separate frontend (client) and backend (server). The frontend is a React-based single-page application (SPA) built with Vite. The backend is a REST API built with Node.js and Express.js. The application uses a context API (AppContext.jsx) for state management on the client side. The backend likely uses Mongoose to interact with MongoDB. Authentication is handled by Clerk.

Key Features:
- Movie browsing and details
- Seat selection and booking
- User authentication and authorization (Clerk)
- Booking management (My Bookings)
- Admin dashboard for managing movies and shows
- Payment integration (Stripe)
- Email notifications (Nodemailer)
- Background job processing (Inngest)
- Favorite movies list


Implementation Steps:

1.  Database Setup (MongoDB Atlas):
    -   INSTRUCTION: Create a MongoDB Atlas account and set up a free-tier cluster.
    -   INSTRUCTION: Define Movie and Show models using Mongoose (if not already using). Keep only essential fields: title, description, imageUrl, showtimes (array of dates/times), availableSeats.

2.  Backend API (Node.js/Express):
    -   INSTRUCTION: Create a Node.js/Express API with the following endpoints:
        -   GET /movies: Returns a list of movies (title, imageUrl, id).
        -   GET /movies/:id: Returns details for a specific movie (title, description, imageUrl, showtimes).
        -   POST /bookings: Creates a new booking (movieId, showtime, seats).  Implement basic validation.
    -   INSTRUCTION: Implement basic error handling and logging.
    -   INSTRUCTION: Skip Stripe integration for the MVP.  Simulate successful payment.
    -   INSTRUCTION: Skip Nodemailer and Inngest integration for the MVP.

3.  Frontend (React/Vite):
    -   INSTRUCTION: Create a React app with the following pages:
        -   Home: Displays a list of movies fetched from the /movies endpoint.  Use MovieCard component.
        -   MovieDetails: Displays details for a selected movie fetched from the /movies/:id endpoint. Include showtime selection.
        -   SeatLayout:  A simplified seat layout for selecting seats.  Hardcode a basic layout.
        -   MyBookings: Displays a list of bookings for the current user.  Implement basic display.
    -   INSTRUCTION: Implement basic routing using React Router DOM.
    -   INSTRUCTION: Implement simple state management using useState and useContext hooks.  Avoid complex context logic initially.
    -   INSTRUCTION: Use Axios for making API requests.
    -   INSTRUCTION: Implement basic UI using Tailwind CSS.
    -   INSTRUCTION: Integrate Clerk for user authentication.  Focus on sign-in and sign-out functionality.

4.  Authentication (Clerk):
    -   INSTRUCTION: Set up Clerk authentication in both the frontend and backend.
    -   INSTRUCTION: Secure the /bookings endpoint by requiring authentication.

5.  Deployment (Vercel/Netlify):
    -   INSTRUCTION: Deploy the frontend to Vercel or Netlify.
    -   INSTRUCTION: Deploy the backend to a platform like Render or Heroku.

6.  Simplified Features:
    -   INSTRUCTION: Remove the admin dashboard and related functionality.
    -   INSTRUCTION: Remove the favorite movies feature.
    -   INSTRUCTION: Remove the trailers section.
    -   INSTRUCTION: Remove the date selection component.  Only allow booking for the current day.
    -   INSTRUCTION: Remove the loading component and implement basic loading indicators.

7.  Focus on Core Functionality:
    -   INSTRUCTION: Prioritize movie browsing, seat selection, booking, and user authentication.

8.  Testing:
    -   INSTRUCTION: Implement basic manual testing to ensure core functionality is working.
-   "Deploy the frontend to Vercel and the backend to Render."
