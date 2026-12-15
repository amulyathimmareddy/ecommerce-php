# Amulya Store — Full-Stack E-Commerce Web Application

A complete, responsive e-commerce web application built from scratch using **PHP**, **MySQL**, **HTML**, and **CSS**. It includes customer authentication, dynamic product browsing, a persistent shopping cart, and a dedicated admin panel for inventory management.

🌐 **Live Demo:** [http://freehosting.dev](http://freehosting.dev)

---

## ✨ Features

### Customer Storefront
* **User Authentication:** Secure user registration, login, and session-based logout.
* **Product Catalog:** Dynamically fetches and displays products, descriptions, prices, and images from a MySQL database.
* **Shopping Cart:** Logged-in users can add products to their cart, view cart items, and manage selections.

### Admin Panel (`/admin`)
* **Admin Authentication:** Separate login and session protection for store administrators.
* **Admin Dashboard:** Centralized control panel to manage store inventory.
* **Product Management:** Add new products with image uploads (`multipart/form-data`), as well as view, edit, and delete existing products.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3
* **Backend:** PHP (PDO for secure database queries)
* **Database:** MySQL
* **Local Environment:** XAMPP (Apache + MySQL)
* **Live Hosting:** InfinityFree

---

## 📁 Project Structure

```text
ecommerce/
├── admin/                  # Admin authentication, dashboard & product management
│   ├── add_product.php
│   ├── dashboard.php
│   ├── login.php
│   ├── logout.php
│   └── manage_products.php
├── css/                    # Stylesheets for storefront and admin pages
├── images/                 # Product images and UI icons
├── includes/               # Reusable components & database connection
│   └── db.php
├── pages/                  # Customer pages (login, register, cart, logout)
├── ecommerce.sql           # Database schema and sample data
└── index.php               # Main storefront homepage
```

---

## 🚀 How to Run Locally (XAMPP)

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Move to XAMPP `htdocs`:**
   Place the project folder inside `C:\xampp\htdocs\ecommerce`.
3. **Start Apache & MySQL:**
   Open the **XAMPP Control Panel** and start both **Apache** and **MySQL**.
4. **Import the Database:**
   * Open `http://localhost/phpmyadmin` in your browser.
   * Create a new database named `ecommerce`.
   * Go to the **Import** tab and upload `ecommerce.sql` from the project root.
5. **Verify Database Configuration:**
   Ensure `includes/db.php` uses your local credentials:
   ```php
   \$host = "localhost";
   \$dbname = "ecommerce";
   \$username = "root";
   \$password = "";
   ```
6. **Launch the App:**
   Open `http://localhost/ecommerce` in your browser.

---


