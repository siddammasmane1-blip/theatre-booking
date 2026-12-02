
## Database table: `TheatreBookings`
| Column | Type | Constraint |
|---|---|---|
| BookingID | INT | PRIMARY KEY, AUTO_INCREMENT |
| CustomerName | VARCHAR(100) | NOT NULL |
| MovieName | VARCHAR(100) | NOT NULL |
| ShowDate | DATE | NOT NULL |
| ShowTime | VARCHAR(20) | NOT NULL |
| SeatsBooked | INT | NOT NULL |
| UnitPrice | DECIMAL(10,2) | NOT NULL (extra column so edits can recalculate the total) |
| TotalAmount | DECIMAL(10,2) | NOT NULL (= SeatsBooked x UnitPrice) |

## REST API
| Operation | Method | Path | Input | Output | Status |
|---|---|---|---|---|---|
| BookingAdd | POST | `/api/v1/theatre-bookings` | Body: TheatreBookingDTO | TheatreBookingDTO | 201 |
| BookingDisplay | GET | `/api/v1/theatre-bookings` | none | List<TheatreBookingDTO> | 200 |
| BookingGetById | GET | `/api/v1/theatre-bookings/{id}` | Path: id | TheatreBookingDTO | 200 / 404 |
| BookingUpdate | PUT | `/api/v1/theatre-bookings/{id}` | Path: id, Body: DTO | TheatreBookingDTO | 200 / 404 |
| BookingCancel | DELETE | `/api/v1/theatre-bookings/{id}` | Path: id | Void | 204 / 404 |
| Rep: Date | GET | `/api/v1/theatre-bookings/reports/date` | `?showDate=2026-12-05` | List<TheatreBookingDTO> | 200 |
| Rep: Movie | GET | `/api/v1/theatre-bookings/reports/movie` | `?movieName=Interstellar` | List<TheatreBookingDTO> | 200 |
| Rep: Customer | GET | `/api/v1/theatre-bookings/reports/customer` | `?customerName=Ananya Rao` | List<TheatreBookingDTO> | 200 |

Movie and customer reports ignore case (`findByMovieNameIgnoreCase`, `findByCustomerNameIgnoreCase`).

### Sample request
```json
POST /api/v1/theatre-bookings
{
  "customerName": "Ananya Rao",
  "movieName": "Interstellar",
  "showDate": "2026-12-05",
  "showTime": "19:30",
  "seatsBooked": 4,
  "unitPrice": 250.00
}
```
### Sample response (201)
```json
{
  "bookingId": 1,
  "customerName": "Ananya Rao",
  "movieName": "Interstellar",
  "showDate": "2026-12-05",
  "showTime": "19:30",
  "seatsBooked": 4,
  "unitPrice": 250.00,
  "totalAmount": 1000.00
}
```
### Sample error (400)
```json
{
  "timestamp": "2026-12-02T10:15:30",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed. Please correct the highlighted fields.",
  "fieldErrors": { "seatsBooked": "Seats booked must be greater than 0" }
}
```

## Validation rules
- Seats booked must be greater than 0 (max 500).
- Show time must be 24-hour (`19:30`) or 12-hour (`07:30 PM`).
- Customer name, movie name, show date and unit price are required; unit price > 0.
- Rules are checked in the browser form and again in the DTO and service.

## Submission checklist (screenshots)
- [ ] Bookings table with data
- [ ] New booking form with ticket preview
- [ ] Each report: show date, movie, customer
- [ ] Cancel confirmation
- [ ] MySQL `SELECT * FROM TheatreBookings;`
- [ ] Postman / browser output of each endpoint
