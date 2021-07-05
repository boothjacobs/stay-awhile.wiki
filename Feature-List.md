# MVPs

## Ranch CRU
* Staff accounts have the ability to create (and edit) a Ranch page which is available for bookings
* Ranches cannot be deleted but may have an availability setting (to remove from search results, etc) in the future

### Staff Account vs Guest Account
* Staff account creation creates a new User plus a new Ranch

***

## Invoice CRUD -- Staff
* Staff accounts can create, edit, and delete Invoices, and view invoices with filters including payment status and associated Guest account.

## Invoice RU -- Guest
* Guest accounts can view invoices associated with them; the Guest action "pay invoice" makes a PUT call to the invoice to update its status.

***

## Booking CRUD -- Guest
* Guest accounts can browse ranches and create Bookings (at a ranch with a start date, end date, and cost).
* Booking views separate "past" and "future" bookings.

## Booking R -- Staff
* Staff accounts can view all bookings associated with their Ranch, and create an invoice for a new booking.

***

## Review CRUD -- Guest
* Guest accounts can create, edit, and delete reviews for Ranches where they have had Bookings.
* Reviews are viewable on the Ranch profile page, which is accessible without login.

***

# Future Features
* PayPal integration to pay invoices
* Google maps API to display Ranch location on Ranch pages
* Staff management on Staff side
* Activity matching between staff members and guests
* Automated correspondence (deposit reminders etc)