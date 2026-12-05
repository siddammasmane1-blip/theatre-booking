<img width="892" height="305" alt="3" src="https://github.com/user-attachments/assets/ea24c51a-1835-4667-bf2a-44880c9a8e1f" />
<img width="1357" height="658" alt="2" src="https://github.com/user-attachments/assets/7ec67de0-f0c8-4a0c-b22a-e39afd7773a6" />
<img width="1357" height="658" alt="2" src="https://github.com/user-attachments/assets/89b380ae-b83d-4ffc-856f-f8a419cbb95e" />
<img width="1348" height="658" alt="1" src="https://github.com/user-attachments/assets/77576937-385a-4989-94ce-b24d9ffc2ffb" />
<img width="1348" height="658" alt="1" src="https://github.com/user-attachments/assets/03d5bec7-fb54-47fb-bd5e-7033d7288783" />
<img width="1239" height="595" alt="4" src="https://github.com/user-attachments/assets/2044b5b7-65a0-4ac5-b2fd-2ec0125ca8da" />
<img width="1239" height="595" alt="4" src="https://github.com/user-attachments/assets/f8d3a460-4e25-4a03-b8a4-dde80aa64e12" />
<img width="1348" height="658" alt="1" src="https://github.com/user-attachments/assets/3a1ff657-5ddd-4bb2-be85-5afc6f42c130" />
<img width="1239" height="595" alt="4" src="https://github.com/user-attachments/assets/596ec004-4120-4265-83d2-d6584bb6ae7e" />
<img width="892" height="305" alt="3" src="https://github.com/user-attachments/assets/33c9b790-bf0e-4596-b864-a345784be0eb" />
<img width="1239" height="595" alt="4" src="https://github.com/user-attachments/assets/cc1e507b-5c31-4bcc-aa56-4b9a9f0a2d4a" />
<img width="892" height="305" alt="3" src="https://github.com/user-attachments/assets/1f234067-e413-4875-b722-df069678ea39" />
<img width="892" height="305" alt="3" src="https://github.com/user-attachments/assets/cd4cb90e-3554-4785-9d5f-316107fdaaa0" />
<img width="1357" height="658" alt="2" src="https://github.com/user-attachments/assets/e09d7cc9-2782-48d2-a504-c4710ed6ca20" />
<img width="1357" height="658" alt="2" src="https://github.com/user-attachments/assets/fc7c4b29-76f2-4faf-8dda-2ac2e30705d5" />
<img width="1348" height="658" alt="1" src="https://github.com/user-attachments/assets/f9c1dcb7-9960-4804-98d2-fe8f090bdcb3" />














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

