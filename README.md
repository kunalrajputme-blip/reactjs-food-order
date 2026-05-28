# React Food Ordering App

A modern React-based food ordering application that allows users to browse meals, add them to a shopping cart, and manage their orders with an intuitive user interface.

---

## Features

* Browse available meals with descriptions and prices
* Add and remove items from the shopping cart
* Manage cart items and quantities
* View total order amount in real time
* Responsive header with cart item count
* Global state management using React Context API
* Modal-based cart interface
* Scoped component styling using CSS Modules

---

## Project Structure

```plaintext
src/
├── components/
│   ├── Cart/                 # Cart display & item management
│   │   ├── Cart.js
│   │   ├── CartIcon.js
│   │   └── CartItem.js
│   │
│   ├── Layout/               # Header & navigation
│   │   ├── Header.js
│   │   └── HeaderCartButton.js
│   │
│   ├── Meals/                # Meal list & details
│   │   ├── AvailableMeals.js
│   │   ├── Meals.js
│   │   ├── MealsSummary.js
│   │   └── MealItem/
│   │       ├── MealItem.js
│   │       └── MealItemForm.js
│   │
│   └── UI/                   # Reusable UI components
│       ├── Card.js
│       ├── Input.js
│       └── Modal.js
│
├── store/                    # State management
│   ├── cart-context.js
│   └── CartProvider.js
│
├── assets/                   # Static images
├── App.js                    # Root component
├── index.js                  # Entry point
└── index.css                 # Global styles
```

---

## Available Meals (Dummy Data)

| Meal            | Price  | Description             |
| --------------- | ------ | ----------------------- |
| Sushi           | $22.99 | Finest fish and veggies |
| Schnitzel       | $16.50 | A German specialty      |
| Barbecue Burger | $12.99 | American, raw, meaty    |
| Green Bowl      | $18.99 | Healthy...and green     |

---

## Technologies Used

* React 17.0.1
* React DOM 17.0.1
* React Scripts 5.0.1
* JavaScript (ES6+)
* CSS Modules
* React Context API

---

## Getting Started

### Prerequisites

Make sure you have the following installed:

* Node.js (v12 or higher)
* npm or yarn

---

## Installation

1. Navigate to the project directory:

```bash
cd "starting code"
```

2. Install dependencies:

```bash
npm install
```

---

## Running the Application

### Development Mode

```bash
npm start
```

Runs the app in development mode.

Open:

```plaintext
http://localhost:3000
```

to view it in the browser.

---

### Production Build

```bash
npm run build
```

Builds the app for production in the `build` folder.

---

### Testing

```bash
npm test
```

Launches the test runner in interactive watch mode.

---

## Key Components

### App.js

Root component that manages cart visibility state and overall layout.

### CartProvider

Provides global cart state using React Context API.

### Header

Navigation bar with cart button and item count.

### Meals

Displays all available meals.

### Cart

Modal dialog showing cart items and total amount.

### Modal

Reusable overlay modal component.

---

## State Management

The application uses the React Context API for global cart state management.

### Cart Context Includes

* `items` → Array of cart items
* `totalAmount` → Total cart value
* `addItem()` → Add item to cart
* `removeItem()` → Remove item from cart

---

## License

This project was created as part of the React Complete Guide course for learning React fundamentals and best practices.

---

## Author

Created as a learning project to practice React concepts including:

* Components
* Props
* State Management
* Context API
* CSS Modules
* Reusable UI Design
