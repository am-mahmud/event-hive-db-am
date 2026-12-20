-- Query 1: Booking history 

SELECT
  bookings.id AS booking_id,
  users.name AS attendee_name,
  events.id AS event_id,
  events.title AS event_title,
  bookings.tickets_booked,
  bookings.total_price,
  bookings.status
FROM bookings
INNER JOIN users ON bookings.attendee_id = users.id
INNER JOIN events ON bookings.event_id = events.id
ORDER BY bookings.id ASC;


-- Query 2: 
SELECT
  events.id AS event_id,
  events.title,
  events.category
FROM events
WHERE NOT EXISTS (
  SELECT 1
  FROM bookings
  WHERE bookings.event_id = events.id
)
ORDER BY events.id ASC;