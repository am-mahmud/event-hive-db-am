-- 1. USERS TABLE

create table if not exists users (
  id serial primary key,
  name varchar(100) not null,
  email varchar(100) unique not null,
  password varchar(150) not null,
  role varchar(15) not null default 'attendee' check (role in ('attendee', 'organizer')),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);


-- 2. EVENTS TABLE

create table if not exists events (
  id serial primary key,
  title varchar(100) not null,
  description text not null,
  category varchar(50) not null,
  date timestamptz not null,
  location varchar(100) not null,
  total_seats integer not null check (total_seats > 0),
  available_seats integer not null check (available_seats >= 0 and available_seats <= total_seats),
  price numeric(10,2) not null check (price >= 0),
  organizer_id integer not null references users(id),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);


-- 3. BOOKINGS TABLE

create table if not exists bookings (
  id serial primary key,
  event_id integer not null references events(id) on delete cascade,
  attendee_id integer not null references users(id),
  tickets_booked integer not null check (tickets_booked > 0),
  total_price numeric(10,2) not null check (total_price >= 0),
  status varchar(15) not null default 'confirmed' check (status in ('confirmed', 'cancelled')),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

-- 4. Auto refresh Function and Triggering

create or replace function set_updated_at()
returns trigger as $$
begin
  new.updated_at = now();
  return new;
end;
$$ language plpgsql;

drop trigger if exists users_set_updated_at on users;
create trigger users_set_updated_at
before update on users
for each row execute function set_updated_at();

drop trigger if exists events_set_updated_at on events;
create trigger events_set_updated_at
before update on events
for each row execute function set_updated_at();

drop trigger if exists bookings_set_updated_at on bookings;
create trigger bookings_set_updated_at
before update on bookings
for each row execute function set_updated_at();