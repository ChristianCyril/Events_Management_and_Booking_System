# CamerEvents

CamerEvents is a full-stack event discovery and management platform for creating, browsing, booking, and managing events.

Visitors can browse upcoming events and view event details on an interactive map. Registered users can reserve tickets, view their booking history, cancel confirmed bookings, and change their password. Administrators can create and edit events, manage posters and locations, view attendees, track bookings, and review past event performance.

> This project uses a simulated payment flow for demonstrations. It does not process real card payments.

## Screenshots

### Public Homepage

![alt text](screenshots/image.png)

### Event Details and Interactive Map

![alt text](screenshots/image1.png)

### Booking and Payment Simulation

![alt text](screenshots/image2.png)

### User Booking History

![alt text](screenshots/image3.png)

### Administrator Dashboard

![alt text](screenshots/image4.png)

### Event Creation and Editing

![alt text](screenshots/image6.png)

### Attendee and Event History Views

![alt text](screenshots/image5.png)

## Project Overview

CamerEvents consists of a React frontend and an Express/MongoDB backend.

### Public Features

- Browse upcoming events
- Search events by title, description, or location
- View event posters and complete event details
- View event locations on an interactive Leaflet map
- Register and log in
- Check available seats and ticket limits

### User Features

- Reserve event tickets
- Complete a simulated card-payment flow
- View confirmed and cancelled bookings
- Cancel confirmed bookings
- View booking quantities and amounts paid
- Change account password

### Administrator Features

- Role-protected administrator dashboard
- Create events with posters and locations
- Edit event information
- Delete events with confirmation for events that have bookings
- View event capacity and booked seats
- View confirmed attendees
- Review past event statistics
- Track confirmed bookings, cancellations, and revenue
- Change account password


## Technology Stack

### Frontend

- React 19
- Vite
- CSS

### Backend

- Node.js
- Express 5
- MongoDB and Mongoose
- Cloudinary



## Environment Variables

Create `Backend/.env` with the required server configuration:

```env
PORT=3500
DATABASE_URI=mongodb_connection_string
ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Use long, randomly generated values for both JWT secrets. Do not commit this file to version control.

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd CamerEvents
```

### 2. Install backend dependencies

```bash
cd Backend
npm install
```

### 3. Install frontend dependencies

```bash
cd ../client
npm install
```

## Running the Project

### Start MongoDB

Use a local MongoDB instance or a hosted MongoDB database configured through `DATABASE_URI`.

### Start the backend

```bash
cd Backend
npm run dev
```

The backend normally runs at:

```text
http://localhost:3500
```

### Start the frontend

Open another terminal:

```bash
cd client
npm run dev
```

Vite will provide the local frontend URL, normally:

```text
http://localhost:5173
```

## Frontend Scripts

```bash
npm run dev      # Start the Vite development server
npm run build    # Create a production build
npm run lint     # Run ESLint
npm run preview  # Preview the production build
```

## Backend Scripts

```bash
npm run dev     # Start the backend with Nodemon
npm start       # Start the backend
```

For production deployments, the start command should preferably run `node server.js` instead of Nodemon.

## API Overview

| Area | Main endpoints |
|---|---|
| Registration | `POST /register` |
| Authentication | `POST /login` |
| Session refresh | `GET /refresh` |
| Logout | `GET /logout` |
| Public events | `GET /event`, `GET /event/:id` |
| Administrator events | `/admin/event` |
| User bookings | `/bookings` |
| Administrator bookings | `/admin/bookings/:eventId` |
| Password change | `PATCH /change-password` |

Protected endpoints require a Bearer access token. Administrator routes also require the `admin` role.

## Data Models

### User

Stores first name, last name, normalized email, hashed password, role, and refresh token state.

### Event

Stores title, description, date, time, location, price, capacity, remaining seats, per-user ticket limit, image details, and creator.

### Booking

Stores the user, event, quantity, amount paid, price at booking time, and confirmed/cancelled status.

## Security and Sessions

- Passwords are hashed with bcrypt.
- Access tokens are used for API authorization.
- Refresh tokens are stored in HTTP-only cookies.
- Protected routes validate JWT access tokens.
- Administrator routes validate the administrator role.
- Event and booking operations include ownership checks.

