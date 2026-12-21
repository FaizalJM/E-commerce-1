# 🛍️ ShopFlow — E-Commerce Web Application

\<p align="center">
&#x20; A modern and responsive e-commerce application built with Vanilla JavaScript, featuring dynamic product data, interactive shopping cart, search, filtering and sorting.
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?logo=html5\&logoColor=white)" alt="HTML5">
&#x20; \<img src="[https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?logo=css3\&logoColor=white)" alt="CSS3">
&#x20; \<img src="[https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript\&logoColor=black)" alt="JavaScript">
&#x20; \<img src="[https://img.shields.io/badge/API-FakeStoreAPI-orange](https://img.shields.io/badge/API-FakeStoreAPI-orange)" alt="FakeStoreAPI">
&#x20; \<img src="[https://img.shields.io/badge/Status-Frontend%20Version-blue](https://img.shields.io/badge/Status-Frontend%20Version-blue)" alt="Project Status">
\</p>

---

## 🌐 Live Demo

\<p align="center">
&#x20; \<a href="[https://faizaljm.github.io/E-commerce-1/](https://faizaljm.github.io/E-commerce-1/)">
&#x20;   \<strong>Explore ShopFlow →\</strong>
&#x20; \</a>
\</p>

## 📖 About the Project

**ShopFlow** is a modern e-commerce web application developed to practise real-world front-end development concepts using HTML, CSS and Vanilla JavaScript.

The application allows users to explore products retrieved from an external API, search for specific items, filter products by category, sort prices and manage a dynamic shopping cart.

The project was built with a modular JavaScript architecture, separating API communication, cart management and application logic into independent modules.

This is the current front-end version of the project. Future development will focus on backend integration, database management and server-side functionality to evolve ShopFlow into a complete full-stack e-commerce application.


## 📸 Preview

<p align="center">
  <img src="screenshots/shopflow-preview.png" alt="ShopFlow E-Commerce Application Preview" width="850">
</p>

## ✨ Features

### Product Discovery

- Dynamic product listing retrieved from FakeStoreAPI.
- Product search by name.
- Automatic category filtering.
- Price sorting from low to high and high to low.
- Product details modal with image, description and rating.

### Shopping Cart

- Add products to the shopping cart.
- Increase or decrease product quantities.
- Remove products from the cart.
- Automatic line total and order total calculations.
- Dynamic cart counter.
- Sliding cart drawer.

### User Experience

- Persistent shopping cart using Local Storage.
- Skeleton loading while products are being fetched.
- Error handling when API requests fail.
- Responsive interface for desktop and mobile.
- SVG icons and modern interface design.
- Smooth transitions and animations.

## 🛠️ Tech Stack

| Technology         | Purpose                                          |
| ------------------ | ------------------------------------------------ |
| HTML5              | Application structure                            |
| CSS3               | Responsive styling, Grid, Flexbox and animations |
| JavaScript ES6+    | Application logic and interactivity              |
| JavaScript Modules | Code organization using import and export        |
| Fetch API          | Retrieving external product data                 |
| FakeStoreAPI       | Product information                              |
| Local Storage      | Persistent shopping cart                         |
| Git & GitHub       | Version control and project hosting              |

## ⚙️ How It Works

ShopFlow uses separate JavaScript modules to organize its functionality.

| Module      | Responsibility                                              |
| ----------- | ----------------------------------------------------------- |
| `api.js`    | Fetches product information from the external API           |
| `cart.js`   | Handles cart operations and Local Storage                   |
| `script.js` | Controls application logic, rendering and user interactions |

### Application Workflow

1. The application requests product information from FakeStoreAPI.
2. Retrieved products are displayed dynamically in the product grid.
3. Users can search, filter and sort the available products.
4. Selecting a product opens a modal with additional information.
5. Adding a product updates the shopping cart.
6. Cart operations update quantities and calculate totals.
7. Cart information is saved in Local Storage and restored after page reload.

### Data Management

The shopping cart stores only the product ID and quantity:

```javascript
{ id, amount }
```

Product information is retrieved from the main product array using `.find()`, avoiding unnecessary duplication of product data.

Other JavaScript array methods are used throughout the application:

- `.filter()` — search and category filtering.
- `.sort()` — price sorting.
- `.find()` — retrieving product information.
- `.reduce()` — calculating order totals.
- `.map()` — transforming product data.
- `.splice()` — removing items from arrays.

### Event Handling

ShopFlow uses **event delegation** to handle interactions with dynamically generated product cards and cart elements.

Instead of attaching separate event listeners to every button, events are handled through parent containers using `event.target.closest()` and `data-id` attributes.

## 🧩 Development Challenges & Solutions

Building ShopFlow involved debugging real issues and making architectural decisions.

| Challenge                                                  | Solution                                                                   |
| ---------------------------------------------------------- | -------------------------------------------------------------------------- |
| Product names displayed as `undefined`                     | Updated the property reference from `name` to the API's `title` field      |
| Product data was unavailable when rendering started        | Used `async/await` to wait for the API response                            |
| Dynamically generated buttons did not respond              | Implemented event delegation                                               |
| Clicks on SVG icons did not trigger the expected action    | Used `event.target.closest()` to identify the parent button                |
| JavaScript variables were inaccessible outside their block | Corrected variable scope and block structure                               |
| Missing HTML elements caused `addEventListener` errors     | Added the required elements and checked selectors                          |
| Cart event listeners were being registered repeatedly      | Separated cart event handling from product event handling                  |
| Saved cart data could not be restored correctly            | Updated the existing cart array instead of reassigning an imported binding |
| Product images had inconsistent dimensions                 | Used fixed image containers and `object-fit: contain`                      |
| Loading spinner did not occupy the full grid               | Used `grid-column: 1 / -1` and later introduced skeleton loading           |
| Logo path failed on another development environment        | Replaced the root-relative path with a relative path                       |
| Placeholder image service stopped working                  | Replaced the placeholder source and later used real API images             |

## 📈 Development Journey

ShopFlow evolved through several development stages:

1. **Initial Interface:** Created a static product grid with sample products.
2. **Product Interactions:** Implemented search, category filtering and price sorting.
3. **Shopping Cart:** Added product management and total calculations.
4. **Data Integration:** Replaced static product data with FakeStoreAPI.
5. **Modular Architecture:** Separated application functionality into JavaScript modules.
6. **Cart Improvements:** Implemented quantity controls, item removal and a sliding drawer.
7. **Product Details:** Added a modal displaying additional product information.
8. **Interface Refinement:** Improved the header, icons, loading experience and responsive layout.

## 🚀 Getting Started

### Prerequisites

- A modern web browser.
- Visual Studio Code or another code editor.
- A local development server.

### 1. Clone the Repository

```bash
git clone https://github.com/FaizalJM/E-commerce-1.git
```

### 2. Navigate to the Project

```bash
cd E-commerce-1
```

### 3. Run the Application

This project uses JavaScript ES modules, so it should be opened through a local development server rather than directly through the `file://` protocol.

Using Visual Studio Code:

1. Open the project folder.
2. Install the Live Server extension if necessary.
3. Open `index.html`.
4. Select **Go Live**.

No additional dependencies or API keys are required.

## 📁 Project Structure

```text
E-commerce-1/
│
├── screenshots/
│   └── shopflow-preview.png
│
├── index.html
├── style.css
├── script.js
├── api.js
├── cart.js
├── product.js
├── logo.png
└── README.md
```

## 📚 What I Learned

Through this project, I strengthened my understanding of:

- JavaScript ES modules and code organization.
- REST API integration using Fetch.
- Asynchronous programming with `async/await`.
- DOM manipulation and dynamic rendering.
- Event delegation and event handling.
- Managing application state with arrays and objects.
- JavaScript array methods in practical scenarios.
- Persistent data using Local Storage.
- Debugging errors through browser developer tools.
- Building responsive interfaces with CSS Grid and Flexbox.
- Separating application responsibilities into modules.

## ⚠️ Current Limitations

- The checkout button is visual only; no real purchases are processed.
- Product information comes from a public demonstration API.
- There is no user authentication or account management.
- There is no backend or database integration yet.
- Product data is not managed through an administration system.
- All products are loaded at once without pagination.
- Prices are displayed as returned by the API, without currency conversion.

## 🔮 Future Development — Full Stack Integration

The next development stage is to evolve ShopFlow into a full-stack e-commerce application.

Planned improvements include:

- [ ] Build a backend using Node.js and Express.
- [ ] Create a REST API for product and cart management.
- [ ] Integrate a database for persistent product and order data.
- [ ] Implement user registration and authentication.
- [ ] Add product management for administrators.
- [ ] Implement a server-side checkout and order management system.
- [ ] Add order history and customer accounts.
- [ ] Improve validation, security and error handling.

## 👨‍💻 Author

**Faizal Jamal**

Aspiring Full Stack Developer | Learning by Building.

- GitHub: [@FaizalJM](https://github.com/FaizalJM)

---

\<p align="center">   \<strong>Building practical projects, solving real problems and growing as a developer.\</strong> \</p>

\<p align="center">   ⭐ ShopFlow — From Front-end to Full Stack. \</p>
