# Movie\_Ticket\_Booking\_System\_Group-KHTSD

# Movie Ticket Booking System

A console-based (CLI) movie ticket booking system written in C. It lets a user browse movie showtimes, view a live seat map, book and cancel seats, search existing bookings, and view a revenue report — all backed by in-memory data structures for the duration of a single run.

## Features

* **View Showtimes** — list available movies and their showtime slots.
* **View Seat Map** — display a grid of seats (rows A–E, seats 1–10) showing which are booked/free for a chosen movie and showtime.
* **Book a Seat** — reserve a seat for a customer, with pricing based on seat row, customer category, and group discount.
* **Cancel a Booking** — free up a previously booked seat.
* **Search Booking** — look up an existing booking (e.g. by customer name).
* **View Revenue Report** — show total tickets sold and total revenue per movie/showtime.

## Pricing Model

Ticket price is determined by seat row and discounted by customer category / group size:

|Row(s)|Tier|Base Price|
|-|-|-:|
|A, B|Regular|500.00|
|C, D|Premium|750.00|
|E|VIP|1000.00|

Discounts (stack additively):

|Category|Discount|
|-|-:|
|Student|10%|
|Senior|20%|
|Group booking|+10%|

## Project Structure

```
.
├── main/
│   └── main.c              # Entry point — menu loop
├── booking.h / booking.c    # Core data types (Movie, Showtime, Seat) \\\\\\\& shared helpers
├── pricing.h / pricing.c    # Ticket price calculation
├── view\\\\\\\_showtime/           # View Showtimes feature
├── view\\\\\\\_seat\\\\\\\_map/           # View Seat Map feature
├── book\\\\\\\_seats/              # Book a Seat feature
├── cancel\\\\\\\_booking/          # Cancel a Booking feature
├── Search\\\\\\\_booking/          # Search Booking feature
└── view\\\\\\\_revenue/            # View Revenue Report feature
```

The system currently seeds itself with 3 movies (Avatar, The Odyssey, Moana), each with 2 showtimes, 5 seat rows, and 10 seats per row. All data is held in memory and reset each time the program starts.

## Building

The project has no build system checked in yet; compile all sources together with any C compiler (e.g. GCC), pointing include paths at each module folder:

```bash
gcc -I. -ISearch\\\\\\\_booking -Ibook\\\\\\\_seats -Icancel\\\\\\\_booking -Iview\\\\\\\_revenue -Iview\\\\\\\_seat\\\\\\\_map -Iview\\\\\\\_showtime \\\\\\\\
    main/main.c booking.c pricing.c \\\\\\\\
    Search\\\\\\\_booking/search\\\\\\\_booking.c book\\\\\\\_seats/book\\\\\\\_seats.c cancel\\\\\\\_booking/cancel\\\\\\\_booking.c \\\\\\\\
    view\\\\\\\_revenue/view\\\\\\\_revenue.c view\\\\\\\_seat\\\\\\\_map/view\\\\\\\_seat\\\\\\\_map.c view\\\\\\\_showtime/view\\\\\\\_showtime.c \\\\\\\\
    -o ticket\\\\\\\_booking
```

> Note: `main.c` includes `search\\\\\\\_bookings.h`, while the header file is named `search\\\\\\\_booking.h` — rename or add an include path alias if your compiler/filesystem is case- or name-sensitive about this.

## Running

```bash
./ticket\\\\\\\_booking
```

You'll see a menu:

```
====================================
   MOVIE TICKET BOOKING SYSTEM
====================================
1. View Showtimes
2. View Seat Map
3. Book a Seat
4. Cancel a Booking
5. Search Booking
6. View Revenue Report
7. Exit
------------------------------------
```

Enter a number 1–7 to choose an action.
## Test
update README.




