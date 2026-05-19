# GymPulse OOP — Refactored Edition
### PHP OOP · MVC Architecture · MySQL

---

## 🏗 Architecture Overview

```
gym_oop/
├── database.sql                    ← Same DB schema as before
├── app/
│   ├── Core/
│   │   ├── bootstrap.php           ← Entry point for all pages
│   │   ├── config.php              ← DB constants + SITE_URL
│   │   ├── Database.php            ← PDO Singleton class
│   │   ├── Session.php             ← Session manager class
│   │   └── Autoloader.php          ← PSR-4 class autoloader
│   │
│   ├── Models/                     ← Database layer (extend Model)
│   │   ├── Model.php               ← Base model (query/queryOne/insert/execute)
│   │   ├── UserModel.php
│   │   ├── ActivityModel.php
│   │   ├── ScheduleModel.php
│   │   ├── BookingModel.php
│   │   └── CalorieModel.php
│   │
│   ├── Controllers/                ← Business logic layer
│   │   ├── Controller.php          ← Base controller (render/redirect/json)
│   │   ├── AuthController.php      ← login / register / logout
│   │   ├── DashboardController.php ← user + admin dashboards
│   │   ├── ActivityController.php  ← browse, CRUD, JSON API
│   │   ├── ScheduleController.php  ← timetable, admin slots
│   │   ├── BookingController.php   ← book, cancel, JSON API
│   │   ├── CalorieController.php   ← tracker, food DB, JSON API
│   │   └── AdminUserController.php ← user management
│   │
│   └── Views/
│       ├── layouts/
│       │   ├── header.php          ← User navbar
│       │   ├── footer.php          ← User footer
│       │   ├── admin_header.php    ← Admin navbar + sidebar
│       │   └── admin_footer.php    ← Admin footer
│       ├── user/
│       │   ├── login.php
│       │   ├── register.php
│       │   ├── dashboard.php
│       │   ├── activities.php
│       │   ├── schedule.php
│       │   ├── tracker.php
│       │   └── bookings.php
│       └── admin/
│           ├── dashboard.php
│           ├── activities.php
│           ├── schedules.php
│           ├── users.php
│           ├── bookings.php
│           ├── nutrition.php
│           └── partials/
│               └── activity_form.php
│
└── public/                         ← Web root (point Apache/Nginx here)
    ├── index.php                   ← Landing page
    ├── login.php     → AuthController::showLogin / login
    ├── register.php  → AuthController::showRegister / register
    ├── logout.php    → AuthController::logout
    ├── dashboard.php → DashboardController::userDashboard
    ├── activities.php→ ActivityController::index
    ├── schedule.php  → ScheduleController::index
    ├── tracker.php   → CalorieController::tracker
    ├── bookings.php  → BookingController::index
    ├── css/style.css
    ├── js/app.js
    ├── admin/
    │   ├── dashboard.php  → DashboardController::adminDashboard
    │   ├── activities.php → ActivityController::adminPage + store/update/destroy
    │   ├── schedules.php  → ScheduleController::adminIndex + store/destroy
    │   ├── users.php      → AdminUserController::index + destroy
    │   ├── bookings.php   → BookingController::adminPage
    │   └── nutrition.php  → CalorieController::adminIndex + addFood/deleteFood
    └── api/
        ├── activities.php → ActivityController::apiList / apiGet
        ├── schedules.php  → ScheduleController::apiList
        ├── bookings.php   → BookingController::apiBook / apiCancel / apiMine / apiAll
        └── calories.php   → CalorieController::apiLog / apiSummary / apiFoods / apiAdd / apiDelete
```

---

## 🚀 Setup

### 1. Place files
Copy `gym_oop/` into your web root. Point your vhost document root at `gym_oop/public/`.

With XAMPP (quick setup):
```
xampp/htdocs/gym_oop/
```
Then access via `http://localhost/gym_oop/public/`

### 2. Database
```sql
SOURCE /path/to/gym_oop/database.sql;
```

### 3. Configure
Edit `app/Core/config.php`:
```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'gympulse');
define('DB_USER', 'root');
define('DB_PASS', '');
define('SITE_URL', 'http://localhost/gym_oop/public');
```

### 4. Admin password
Generate a real bcrypt hash and update the DB:
```php
echo password_hash('Admin@123', PASSWORD_BCRYPT);
```
```sql
UPDATE users SET password='<hash>' WHERE email='admin@gympulse.com';
```

---

## 🔑 OOP Design Patterns Used

| Pattern | Where |
|---|---|
| **Singleton** | `Database` — one shared PDO connection |
| **MVC** | Models / Controllers / Views separated |
| **Template Method** | `Model` base class with shared query helpers |
| **Inheritance** | All models extend `Model`; all controllers extend `Controller` |
| **PSR-4 Autoloading** | `Autoloader` maps `App\*` namespaces to files |
| **Static Factory** | `Session::start()`, `Session::isLoggedIn()` |

---

## 🔐 Admin Access
- URL: `http://localhost/gym_oop/public/admin/dashboard.php`
- Login at: `http://localhost/gym_oop/public/login.php`
- Email: `admin@gympulse.com` | Password: `Admin@123` (after updating hash)
# gym_oop
