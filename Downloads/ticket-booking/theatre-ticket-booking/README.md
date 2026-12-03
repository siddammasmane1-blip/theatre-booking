
<img width="1354" height="629" alt="report" src="https://github.com/user-attachments/assets/7ad67aec-3191-4bef-ad7c-fb77129eeedd" />
<img width="1348" height="590" alt="delete" src="https://github.com/user-attachments/assets/41c5be68-cea6-4a3a-9154-8adabd95d1a6" />
<img width="1350" height="578" alt="update" src="https://github.com/user-attachments/assets/346b261f-14a3-461a-9f3a-1ba2ad5e1c2a" />
<img width="1358" height="585" alt="add" src="https://github.com/user-attachments/assets/822e1273-ab28-4e6f-a432-e6a5c235570d" />
<img width="1336" height="636" alt="home page" src="https://github.com/user-attachments/assets/355b240c-b60a-4ca7-a9ac-cadd7f905783" />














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
### live demo
**live Website:**[Theater-Booking-Managment-System]
(https://theatre-booking-production-a0f628d1.up.railway.app/)

