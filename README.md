# ArtScape 🎨 🔨
**A Premium Online Art Auction Platform**

ArtScape is a comprehensive full-stack digital marketplace designed to connect artists, collectors, and art enthusiasts. The platform facilitates a secure and dynamic bidding environment, enabling artists to showcase their creativity and buyers to participate in real-time auctions.


---
## 📸 Project Preview
![ArtScape Universe Dashboard Preview](https://github.com/user-attachments/assets/4708ae0b-73b9-4ecd-814f-4326d569f6f5)


## ✨ Key Features

### 🛒 Marketplace & Auctions
- **Dynamic Bidding System**: Real-time bid tracking and automated auction completion.
- **Advanced Discovery**: Filter artworks by categories (Sculpture, Digital, etc.) or custom tags.
- **Search & Filter**: Instant search functionality for artworks and artists.

### 👤 User Management
- **Role-Based Access**: Specialized interfaces for **Admins**, **Artists**, and **Buyers**.
- **Secure Profiles**: Artist portfolios and buyer purchase histories.
- **Authentication**: Secure login and registration powered by Laravel Sanctum.

### 📊 Admin & Analytics
- **Artist Dashboard**: Track sales history, analytics, and manage active listings.
- **Admin Control**: Moderate content, manage users, and oversee all platform transactions.

### 📱 Responsive Experience
- **Fully Mobile Responsive**: Optimized for all devices with a toggleable sidebar and adaptive table layouts.
- **Data Persistence**: Uses `localStorage` to ensure a seamless session experience.

---

## 🛠️ Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React.js, Vite, Tailwind CSS, Lucide Icons |
| **Backend** | Laravel (PHP 8.1+), RESTful API |
| **Database** | MySQL / MariaDB |
| **Auth** | Laravel Sanctum |
| **Build Tools** | pnpm (Frontend), Composer (Backend) |

---

## 🏗️ Architecture (MVC)
- **Backend**: Laravel handles the business logic, database migrations, and API endpoints.
- **Frontend**: React manages the UI state, real-time filtering, and dynamic components.
- **Database**: Relational schema involving Users, Artists, Artworks, Auctions, Bids, and Payments.

---

## ⚙️ Installation & Setup

### 1. Backend Setup (Laravel)
```bash
# Navigate to backend folder
cd artscape-backend

# Install PHP dependencies
composer install

# Environment setup
cp .env.example .env
php artisan key:generate

# Database migration & seeding
php artisan migrate --seed

# Start server
php artisan serve


Frontend Setup (React)
# Navigate to frontend folder
cd artscape-frontend

# Install dependencies
pnpm install

# Start development server
pnpm dev

Feature,Guest,Buyer,Artist,Admin
Browse Artworks,✅,✅,✅,✅
Place Bids,❌,✅,❌,✅
Upload Artwork,❌,❌,✅,✅
Moderate System,❌,❌,❌,✅


