FLY AIR - XAMPP PHP + MySQL VERSION

1. Install/start XAMPP.
2. Start Apache and MySQL.
4. Import database.sql.
5. Copy the whole FLY_AIR_XAMPP folder into:
   C:\xampp\htdocs\
   OR your XAMPP htdocs path.
6. Open:
   http://localhost/FLY_AIR_XAMPP/
7. Register a passenger first.
8. Open Flights -> Book.
9. Complete the booking.
10. Open Payment and enter the booking ID.

Database:
flyair

IMPORTANT:
- db.php assumes MySQL user root and an empty password, which is the normal default XAMPP setup.
- If your MySQL root account has a password, edit db.php.
- Passwords are stored with PHP password_hash(), not plain text.
- This is an academic/local XAMPP project. Do not store real card numbers or sensitive payment credentials.


Passenger list change:
- Removed the "View Passenger List" button from the passenger registration page.
- Removed the website passenger list page and its navigation links.

BOARDING PASS UPDATE
- Boarding pass now shows departure date, departure time, boarding time, flight ID, travel class, seat, gate number, travel time, and a locally generated Code 128-B barcode.
- Existing XAMPP databases are migrated automatically by db.php with departure_time, boarding_time, and gate_no columns.
- No external barcode library or internet connection is required.


CUSTOMIZATION UPDATE
- Top message changed to "Welcome to Project".
- Home page now uses a compact Passenger / Flights / Airport / Booking / Payment summary and no longer shows the three large management boxes.
- Flights page now supports partial text search for airline/route and includes an Add Flight form for custom routes.
- Airport page now includes an Add Airport form for country, city and airport name.
