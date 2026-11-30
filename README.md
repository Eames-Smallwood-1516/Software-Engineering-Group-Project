# Software Engineering 1 Group Project

The schedule:
    Requirements Gathering Week 7
    Functional Spec Week 8
    Prototype Week 9
    Design Doc Week 10


## Team Members
* Eric Orr
* Eames
* Joseph Burke
* Parker

## Interactive Prototype — Getting Started

### Running the App

#### From the repository root, start a local HTTP server (required so the browser can load ```seed_data.json```):

```
python -m http.server 8000 --bind 127.0.0.1 --directory prototype/dist
```

#### Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

* *URLs*: Only this single URL is needed; the app uses hash routing (`#catalog`, `#holds`, `#staff`).

* *Passwords* / Admin Access: None required. Click Staff workspace in the top navigation bar at any time to access staff/admin features.

### Navigating the Main Sections

Use the top navigation bar on any screen to switch between the three main areas:

* *Catalog* (`#catalog`): Browse the tool collection, filter by category, location, or availability, view tool details, and place holds on available items.

* *View a hold* (`#holds`): Look up an existing reservation using its hold reference code (e.g., `H-EXT001` or a code generated when placing a hold) to check pickup details or extend eligible holds by 24 hours.

* *Staff workspace* (`#staff`):

    * *Checkout*: Verify a patron, complete waiver signing if needed, and check out walk-in copies or ready holds.

    * *Returns*: Look up an active loan by tool barcode to calculate late fees, record condition, or mark items lost.

    * *Inventory*: Search, filter, edit, or add tool copies and review flagged audit items.

    * *Patrons*: Look up patron records to inspect loan/hold history, signed waivers, and borrowing restrictions.

    * *Demo clock* (Dashboard): Advance the simulated clock by 24 hours to test hold expirations, view the expiration outbox, or reset all demo data.

### Sample Test Data

* *Patron Card Numbers*: `1001` (Paul), `1002` (Saul — has active hold `H-TOP020`), `1006` (Cathy — has overdue loans), `1007` (Billy — under 18), `1009` (Greg — needs updated waiver, has active hold `H-EXT001`), `1010` (Brenda — restricted).

* *Tool Barcodes*: `T-104` (Available hedge trimmer), `T-205` (Available tile saw), `T-460` (Checked-out torque wrench).