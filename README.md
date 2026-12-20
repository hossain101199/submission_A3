# EventHive · Database Design and SQL Queries

EventHive is an event booking system. Organizers create events, and users book tickets for them. One booking can cover several tickets, and a cancelled booking gives its seats back but stays in the booking history.

This repository contains the database design (ERD) and four PostgreSQL report queries.

| File                               | Contents                                               |
| ---------------------------------- | ------------------------------------------------------ |
| [`queries.sql`](queries.sql)       | Four SQL queries, labeled `-- Query 1` to `-- Query 4` |
| [`erd.drawio.svg`](erd.drawio.svg) | ERD as an image                                        |
| [`erd.drawio`](erd.drawio)         | Diagrams source                                        |

## ERD

![EventHive ERD](erd.drawio.svg)

Diagrams source Drive: [erd.drawio](https://drive.google.com/file/d/1MeMCA43832ECACmwcVVg50Efto83w8FN/view?usp=sharing)

## Tables

**users** stores every account: `name`, a unique `email`, a hashed `password` and a `role` (`attendee` by default, or `organizer`).

**events** stores each event: title, description, category, date and time, location, seats and ticket price. `organizer_id` points to the user who runs it. Capacity must be positive, available seats stay between 0 and capacity, and the price cannot be negative.

**bookings** stores each booking: which user (`attendee_id`) booked which event (`event_id`), how many tickets, the total price and the status (`confirmed` or `cancelled`). The total is saved at booking time, so a later price change does not alter old bookings.

All three tables have an `id` primary key and `created_at` / `updated_at` timestamps.

## Relationships

| Relationship            | Type  | Foreign key                       | Meaning                                                                  |
| ----------------------- | ----- | --------------------------------- | ------------------------------------------------------------------------ |
| User organizes events   | 1 : N | `events.organizer_id → users.id`  | An organizer can run zero or more events. Each event has one organizer.  |
| User makes bookings     | 1 : N | `bookings.attendee_id → users.id` | A user can make zero or more bookings. Each booking belongs to one user. |
| Event receives bookings | 1 : N | `bookings.event_id → events.id`   | An event can have zero or more bookings. Each booking is for one event.  |

**Attendance is many-to-many (M : N).** A user can attend many events, and an event can have many attendees. The `bookings` table connects them through the last two relationships. The organizer relationship is separate.

## Queries

1. **Booking history:** every booking, including cancelled ones, with the attendee's name and the event title (`INNER JOIN`).
2. **Events with no booking history:** events that have never been booked (`NOT EXISTS`).
3. **Available tech events:** tech events with free seats starting on or after 1 February 2027, 09:00 Dhaka time (`WHERE`, `AND`, `ORDER BY`).
4. **Ticket sales and revenue:** events with more than two confirmed bookings, with tickets sold and revenue (`WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`).

## Viva Video

[Viva video on Google Drive](https://drive.google.com/file/d/1pfyNXc9B_jK6FSnoNgfbgzkVqcPy73Rp/view?usp=sharing): one video answering all four questions (primary keys, foreign keys, WHERE vs HAVING, INNER JOIN vs LEFT JOIN).
