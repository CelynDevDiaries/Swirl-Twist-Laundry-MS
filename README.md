<img width="1907" height="911" alt="image" src="https://github.com/user-attachments/assets/8cbeac3c-3a31-47bf-b16e-e082731226e0" /># Swirl & Twist Laundry Shop

Swirl & Twist is a Laravel-based multi-role web app (Admin, Staff, Customer) to manage laundry bookings, payments, equipment, and customer operations with a modern responsive UI.

## Setup Instructions
- Requirements: PHP 8.1+, Composer, Node 18+, MySQL (or compatible)
- Clone and install
  - composer install
  - npm install
- Environment
  - Copy .env.example to .env and configure DB, APP_URL
  - php artisan key:generate
- Database
  - php artisan migrate --seed (optional seeding if provided)
- Run
  - php artisan serve (backend)
  - npm run dev (Vite dev) or npm run build (production)
- Caches (if needed)
  - php artisan config:clear && php artisan cache:clear && php artisan view:clear
    

## Features (with CRUD mapping)
- Bookings (Customer)
  - Create: booking.create/store
  - Read/List: booking.index, show
  - Update: booking.edit/update
  - Delete/Cancel: booking.cancel (custom) or destroy if implemented
- Payments / Billings (Customer/Admin/Staff)
  - billing.* and payment.* resource routes handle create/read/update; admin/staff approval routes manage workflow
- Admin Management
  - Services: service.* (CRUD)
  - Equipments: equipment.* (CRUD)
  - Users: user.* (CRUD)
  - Booking approvals: confirmBooking.* (+ extra routes for rejected/cancelled, tracking)
  - Payment approvals: adminPaymentApproval.* (and completed list)
- Staff Operations
  - Assigned bookings: assignedBooking.* (+ trackBookings)
  - Equipment Monitoring: equipmentMonitoring.*

## Code Structure
- Backend: app/Http/Controllers, app/Models, routes/web.php, database/migrations|seeders
- Frontend: resources/views (Blade), resources/css & resources/js (Vite), resources/img
- Public web root: public/

## Screenshots / Examples

## Homepage

<img width="1892" height="912" alt="Screenshot 2026-04-25 121455" src="https://github.com/user-attachments/assets/e4a2f5a9-d53f-418b-b59b-e9189a76c8e0" />
<img width="1884" height="908" alt="Screenshot 2026-04-25 121606" src="https://github.com/user-attachments/assets/37f7177e-206f-4449-b12c-77f45169795b" />
<img width="1881" height="911" alt="Screenshot 2026-04-25 121624" src="https://github.com/user-attachments/assets/e207874b-9fd4-4611-8f1c-96a662117ffc" />

## Contact

<img width="1886" height="910" alt="Screenshot 2026-04-25 122651" src="https://github.com/user-attachments/assets/ecc5c8ba-181d-488f-86ec-e475ca20a13f" />

## Login / SignUp

<img width="1919" height="917" alt="Screenshot 2026-04-25 123101" src="https://github.com/user-attachments/assets/c0e30e7e-4b1f-4b5b-9396-5067f2d82029" />
<img width="1907" height="911" alt="image" src="https://github.com/user-attachments/assets/facf2f85-a903-470a-964d-b6f17fda7bbd" />

Dashboard
<img width="1895" height="919" alt="Screenshot 2026-04-25 123128" src="https://github.com/user-attachments/assets/6953f902-81da-4316-9a81-c2bef7d26c72" />
<img width="1888" height="911" alt="Screenshot 2026-04-25 123203" src="https://github.com/user-attachments/assets/020392a4-8c2e-4c34-adb6-ab8acbbdb458" />
<img width="1895" height="908" alt="Screenshot 2026-04-25 123236" src="https://github.com/user-attachments/assets/3f92a6a6-3d93-4acd-895c-9be62b9ab01e" />

---

<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

You may also try the [Laravel Bootcamp](https://bootcamp.laravel.com), where you will be guided through building a modern Laravel application from scratch.

If you don't feel like reading, [Laracasts](https://laracasts.com) can help. Laracasts contains over 2000 video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

## Laravel Sponsors

We would like to extend our thanks to the following sponsors for funding Laravel development. If you are interested in becoming a sponsor, please visit the Laravel [Patreon page](https://patreon.com/taylorotwell).

### Premium Partners

- **[Vehikl](https://vehikl.com/)**
- **[Tighten Co.](https://tighten.co)**
- **[Kirschbaum Development Group](https://kirschbaumdevelopment.com)**
- **[64 Robots](https://64robots.com)**
- **[Cubet Techno Labs](https://cubettech.com)**
- **[Cyber-Duck](https://cyber-duck.co.uk)**
- **[Many](https://www.many.co.uk)**
- **[Webdock, Fast VPS Hosting](https://www.webdock.io/en)**
- **[DevSquad](https://devsquad.com)**
- **[Curotec](https://www.curotec.com/services/technologies/laravel/)**
- **[OP.GG](https://op.gg)**
- **[WebReinvent](https://webreinvent.com/?utm_source=laravel&utm_medium=github&utm_campaign=patreon-sponsors)**
- **[Lendio](https://lendio.com)**

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
