# EventHub – Event Management API

A RESTful backend API built using Django and Django REST Framework to manage events and seat reservations.

## Features

- Create, view, update and delete events.
- Create and manage event reservations.
- Track available seats automatically.
- Cancel reservations and restore available seats.
- Prevent reservations exceeding available capacity.
- Filter events by status and venue.
- Filter reservations by event ID.
- Custom middleware for HTTP request logging.

## Tech Stack

- Python
- Django
- Django REST Framework
- SQLite
- Postman

## Project Setup

### 1. Clone the repository

```bash
git clone https://github.com/pandey-virat/EventHub.git
cd EventHub
```

### 2. Create and activate virtual environment

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply migrations

```bash
python manage.py migrate
```

### 5. Start development server

```bash
python manage.py runserver
```

API base URL: `http://127.0.0.1:8000/api/`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/events/` | List all events |
| POST | `/api/events/` | Create an event |
| GET | `/api/events/{id}/` | Retrieve an event |
| PUT/PATCH | `/api/events/{id}/` | Update an event |
| DELETE | `/api/events/{id}/` | Delete an event |
| GET | `/api/reservations/` | List reservations |
| POST | `/api/reservations/` | Create a reservation |
| POST | `/api/reservations/{id}/cancel/` | Cancel a reservation |

## Filtering

- Events by status: `/api/events/?status=upcoming`
- Events by venue: `/api/events/?venue=Jaipur`
- Reservations by event: `/api/reservations/?event_id=1`

## Reservation Logic

When a reservation is created, the requested number of seats is deducted from the event's available seats.

If the requested number exceeds available capacity, the API rejects the reservation.

When a reservation is cancelled, its seats are restored to the event's available capacity.

## Middleware

A custom `RequestLoggingMiddleware` records the HTTP method, request path, response status code and processing time for each request.

## Testing

The project includes an automated Postman collection covering event creation, retrieval, filtering, reservation creation, seat deduction, overbooking rejection, cancellation and seat restoration.

All 18 automated Postman assertions passed during testing.

## Database

SQLite is used as the default development database.

## License

This project was developed as part of an educational backend development assignment.

## Design Decision

I chose to update the available seats inside the reservation serializer's `create()` method. This way, whenever a reservation is created, the event's available seats are automatically reduced in the same place.

I kept the logic simple for this assignment. In a real-world application, I would use database transactions to handle multiple users booking seats at the same time.