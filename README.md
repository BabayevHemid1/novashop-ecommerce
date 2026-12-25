# NovaShop E-Commerce App

Full stack storefront built with Node.js, Express, and EJS. The GitHub repository name is historical; the current implementation is not Django.

## Features
- Product catalog and product details
- Cart and checkout
- User registration, login, and dashboard
- Blog and contact form
- REST API for products, blog, auth tokens, and orders

## Stack
- Node.js
- Express
- EJS
- JWT
- bcryptjs
- In-memory demo data

## How to run
```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Main routes
- `/` home
- `/shop` catalog
- `/cart` cart
- `/accounts/login` login
- `/accounts/register` register
- `/api/products` product API
- `/api/token` JWT login

## Notes
- Demo data is stored in memory and resets when the server restarts.
- Copy `.env.example` to `.env` and set `SECRET_KEY` before any shared deployment.

## Author
Hamid Babayev  
Full Stack Developer & Data Analyst  
GitHub: [BabayevHemid1](https://github.com/BabayevHemid1)
