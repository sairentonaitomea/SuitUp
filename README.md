# SuitUp - Suit Rental System

ASP.NET Core MVC + EF Core (Code-First) + SQL Server (`SuitUpDB`) + ASP.NET Core Identity + Bootstrap 5 + NUnit.

The interface uses the SuitUp theme: Bootstrap 5 for the responsive grid, forms and navbar, re-skinned with a sage /
paper palette, Playfair Display headings and DM Sans body text (loaded from Google Fonts).

## Features
- Register / log in / log out (Identity, roles: Admin and Client)
- Suit catalog with search, suit details and (admin) add / edit / delete with image upload
- Booking form with a date-blocking calendar (booked dates plus a 1-day buffer are crossed out)
- Optional services (resizing, accessories, custom fee), down payment, live total and remaining balance
- My rentals (client) and reservations dashboard with search, confirm, edit and delete (admin)
- Balance re-evaluation (admin) and in-app notifications with an unread badge

## Run
```
cd SuitUp
dotnet run
```
The database is created/migrated and seeded automatically on first run.

Seeded admin: `admin@suitup.com` / `Admin@12345` (change after first login).

## Test
```
dotnet test
```

## Roles
Guest (browse catalog) - Client (book, notifications) - Admin (inventory, confirm/edit/delete, balances, dashboard).

## Git workflow
Work is committed on `feature/*` branches and merged into `main` with `--no-ff`.
