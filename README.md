# EventHive Event and Ticket Booking Database

## Project Overview
EventHive is a PostgreSQL database project for an event and ticket booking platform.
It stores users, events and bookings, and answers practical questions such as which events have never been booked, which tech events still have seats, and how much each popular event has earned.

The project shows relational design (primary keys, foreign keys, constraints) together with the four core SQL query types: joins, existence checks, filtering and grouping.

---

## Design Considerations
- The database has three tables: users, events and bookings.
- A user can be an attendee or an organizer. An organizer runs events, and both roles can book tickets.
- One user can book the same event more than once, and one event can be booked by many users.
- Roles and booking statuses use CHECK constraints instead of ENUM types, so the allowed values are easy to change later.
- A booking keeps its total price as it was on the day of booking. A later change to an event's ticket price does not change old bookings.
- The number of available seats always stays between zero and the total seats of the event.
- Cancelling a booking keeps the record in the booking history
- Cancelled bookings are left out of sales and revenue reports.
- Event titles are not unique, because different events can share a title.
- Deleting an event also deletes its bookings (ON DELETE CASCADE).
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that fill in automatically. A trigger refreshes `updated_at` whenever a row is updated.
- The rule that an organizer cannot book their own event compares two tables, so a CHECK constraint cannot enforce it. It belongs in the application logic.

---

## Database Tables

### Users Table
Stores the people who use the platform.

Attributes:
- id (Primary Key, auto-generated)
- name (required)
- email (Unique, required)
- password (required, hashed)
- role (attendee or organizer, default attendee)
- created_at, updated_at

---

### Events Table
Stores the events run by organizers.

Attributes:
- id (Primary Key, auto-generated)
- title (required, not unique because different events can share a title)
- description (required)
- category (required)
- date (required, date and time with time zone)
- location (required)
- total_seats (greater than 0)
- available_seats (between 0 and total_seats)
- price (0 or more, two decimal places)
- organizer_id (Foreign Key referencing Users)
- created_at, updated_at

---

### Bookings Table
Stores every time a user books tickets for an event. It links users and events.

Attributes:
- id (Primary Key, auto-generated)
- event_id (Foreign Key referencing Events)
- attendee_id (Foreign Key referencing Users)
- tickets_booked (greater than 0)
- total_price (0 or more, fixed at booking time)
- status (confirmed or cancelled, default confirmed)
- created_at, updated_at

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events (organizes) | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User → Bookings (makes) | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings (receives) | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users ↔ Events (attends) | M:N | M:N | A user can attend many events and an event can have many attendees. The bookings table sits in the middle and holds the extra data such as tickets, price and status. The organizer relationship is separate. |

---

## ERD
[EventHive ERD](https://lucid.app/lucidchart/5c74c224-e649-47a3-8c05-4c12da773af9/edit?viewport_loc=-22%2C-1978%2C3072%2C1300%2C0_0&invitationId=inv_437f79ca-fffc-450a-aa04-2a28e610de13)


![alt text](image.png)

---

## Files

| File | What it has |
|---|---|
| `schema.sql` | Creates the three tables, with constraints and the `updated_at` triggers |
| `sample_data.sql` | Sample rows (5 users, 7 events, 15 bookings) for testing |
| `queries.sql` | The four SQL queries, in order, each labelled with a comment |

---

## queries.sql Explanation

All four queries are written in the queries.sql file, in order, and each one is labelled with a comment.

---

### Query 1: INNER JOIN
Requirement:
Show every booking with the attendee's name and the event's title, ordered by booking ID.

Explanation:
The bookings table is joined to users through attendee_id and to events through event_id, both with INNER JOIN.
Every booking has a valid user and a valid event because of the foreign keys, so no booking is lost.
Confirmed and cancelled bookings both appear, because there is no status filter, and ORDER BY booking ID gives the required order.

---

### Query 2: NOT EXISTS
Requirement:
Find events that have never received a booking.

Explanation:
For each event, the inner SELECT looks for any row in bookings that points to it.
NOT EXISTS keeps the event only when that search finds nothing.
An event whose only booking was cancelled still has booking history, so it is not listed.

---

### Query 3: WHERE
Requirement:
List tech events that still have a free seat and start on or after 2027-02-01 09:00 in Dhaka.

Explanation:
Three conditions are joined with AND: the category is tech, available_seats is above zero, and the date is on or after the fixed cutoff 2027-02-01 09:00:00+06 (the cutoff itself is included).
An event with no free seat is filtered out.
The result is sorted by start time, then by event ID.

---

### Query 4: GROUP BY and HAVING
Requirement:
Report events with more than two confirmed bookings, with the number of confirmed bookings, tickets sold and revenue.

Explanation:
WHERE removes cancelled bookings before the grouping happens, because WHERE filters rows.
GROUP BY event ID and title makes one group per event, which keeps two events with the same title separate.
HAVING then removes groups with two or fewer confirmed bookings, because HAVING filters groups after COUNT and SUM are calculated.
The result is sorted by revenue (highest first), then by event ID.

---

## Key Features
- Clean three-table design with proper keys and constraints
- Total price stored at booking time, so price changes do not affect old bookings
- Automatic `updated_at` refresh with triggers
- Use of INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT and SUM
- Queries tested in PostgreSQL against a small sample dataset

---

## Viva Video
https://drive.google.com/drive/folders/1rBdppI-FE9MNyjPo1QexYTJ7QPlJb40b?usp=sharing

---

## Conclusion
EventHive shows how an event booking platform can be modelled with three related tables and queried with joins, existence checks, filters and grouped reports.

## Author
Asif Mahmud 