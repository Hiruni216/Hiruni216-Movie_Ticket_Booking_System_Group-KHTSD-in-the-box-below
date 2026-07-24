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
├── view_showtime/           # View Showtimes feature
├── view_seat_map/           # View Seat Map feature
├── book_seats/              # Book a Seat feature
├── cancel_booking/          # Cancel a Booking feature
├── Search_booking/          # Search Booking feature
└── view_revenue/            # View Revenue Report feature
```

The system currently seeds itself with 3 movies (Avatar, The Odyssey, Moana), each with 2 showtimes, 5 seat rows, and 10 seats per row. All data is held in memory and reset each time the program starts.

## Building

The project has no build system checked in yet; compile all sources together with any C compiler (e.g. GCC), pointing include paths at each module folder:

```bash
gcc -I. -ISearch_booking -Ibook_seats -Icancel_booking -Iview_revenue -Iview_seat_map -Iview_showtime 
    main/main.c booking.c pricing.c 
    Search_booking/search_booking.c book_seats/book_seats.c cancel_booking/cancel_booking.c 
    view_revenue/view_revenue.c view_seat_map/view_seat_map.c view_showtime/view_showtime.c 
    -o ticket_booking
```

> Note: `main.c` includes `search_bookings.h`, while the header file is named `search_booking.h` — rename or add an include path alias if your compiler/filesystem is case- or name-sensitive about this.

## Running

```bash
./ticket_booking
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




