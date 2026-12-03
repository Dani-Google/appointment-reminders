# Features

The app is a Next.js project written in TypeScript, so the booking portal, the dashboard and the API deploy together as one application.

## Booking portal

A customer chooses a service, a day and a time slot in the business timezone, enters a mobile number with a country code, and then watches the confirmation text move through queued, sent and delivered. The page keeps the confirmation on screen after a refresh, and it previews the exact texts the customer will receive while they fill in the form.

Customers choose when the reminder is sent, from options such as 1 day, 2 hours or 1 hour before. Options that would already be in the past are disabled, and the page shows the exact time the reminder will go out.

Phone numbers from any country work. The app shows each number in its usual grouping with the country name next to it, for example `+44 7700 900123` for the United Kingdom, and it knows the dialling codes of 78 countries.

## Replies

Replies are handled automatically. `C` confirms the booking, `R` asks for a new time, and anything else gets a text explaining the options. `STOP` and the other compliance keywords stay with Sent.

## Admin dashboard

The dashboard sits behind a sign-in page with a password. It counts bookings that asked to reschedule and bookings that have not replied as the appointment gets close, and it highlights them.

A dialog moves a booking to a new slot, cancels the old reminder, schedules a new one and tells the customer. Cancelling a booking stops its reminder and sends the customer a cancellation text. Every confirmation and reminder shows its status and the channel that carried it. Customers get a generated avatar so a long list is easy to scan.

## Setup

Two scripts create the templates and register the webhook, so the first run needs few manual steps.
