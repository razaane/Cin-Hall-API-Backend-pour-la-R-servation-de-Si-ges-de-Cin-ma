<div align="center">

# 🎬 CinéHall API (v1)

**Cinema seat reservation REST API: films, screenings, seats, payments & e-tickets**

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=fff) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=fff) ![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=fff) ![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=fff) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=000)

[👩‍💻 Author](https://github.com/razaane)

</div>

---

## 📌 About

First version of CinéHall, an online cinema booking platform: see the available films and screenings, choose your seats, pay online and receive an electronic ticket with a QR code.

> 🎓 Built during my training at **YouCode (UM6P) · Full Stack Web Development**.

## ✨ Features

- 🔐 JWT authentication
- 🎞️ Films, genres and screenings
- 💺 Seat selection & reservation
- 💳 Stripe payment
- 🎟️ QR-code e-ticket + PDF
- 📚 Swagger documentation

## 🛠️ Tech Stack

`Laravel` · `PHP` · `JWT` · `Stripe` · `Swagger`

## 🚀 Getting Started

```bash
git clone https://github.com/razaane/Cin-Hall-API-Backend-pour-la-R-servation-de-Si-ges-de-Cin-ma.git
cd Cin-Hall-API-Backend-pour-la-R-servation-de-Si-ges-de-Cin-ma
composer install
cp .env.example .env
php artisan key:generate
# configure DB_* variables in .env, then:
php artisan migrate --seed
php artisan serve   # http://127.0.0.1:8000
```

> ➡️ The improved version lives here: [CinéHall API v2](https://github.com/razaane/Cin-Hall-V2-API-Backend-pour-la-R-servation-de-Si-ges-de-Cin-ma).


## 📁 Project Structure

```text
Cin-Hall-API-Backend-pour-la-R-servation-de-Si-ges-de-Cin-ma/
├── app/
│   ├── Http/
│   ├── Jobs/
│   ├── Models/
│   ├── OpenApi/
│   ├── Providers/
│   └── Swagger/
├── database/
│   ├── factories/
│   ├── migrations/
│   ├── seeders/
│   └── .gitignore
├── resources/
│   └── views/
├── routes/
│   ├── api.php
│   ├── console.php
│   └── web.php
└── sql.sql
```

## 👩‍💻 Author

**Razane Wakhidi** · MERN Stack & Full Stack Developer · Safi, Morocco 🇲🇦

[![GitHub](https://img.shields.io/badge/GitHub-razaane-181717?style=flat-square&logo=github)](https://github.com/razaane)
[![Email](https://img.shields.io/badge/Email-wakhidirazane%40gmail.com-7C3AED?style=flat-square&logo=gmail&logoColor=white)](mailto:wakhidirazane@gmail.com)

> 💼 Open to work: MERN / Full Stack roles, internships & freelance.
