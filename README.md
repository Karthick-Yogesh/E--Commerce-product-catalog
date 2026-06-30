# E--Commerce-product-catalog
ecommerce-catalog/
│
├── index.html
├── assets/
│   ├── css/
│   │   ├── style.css
│   │   ├── variables.css
│   │   ├── components.css
│   │   └── responsive.css
│   │
│   ├── js/
│   │   ├── app.js
│   │   ├── router.js
│   │   ├── api.js
│   │   ├── storage.js
│   │   ├── ui.js
│   │   ├── cart.js
│   │   ├── products.js
│   │   └── utils.js
│   │
│   ├── images/
│   └── icons/
│
├── pages/
│   ├── home.js
│   ├── products.js
│   ├── product.js
│   ├── cart.js
│   ├── checkout.js
│   └── about.js
│
├── components/
│   ├── Navbar.js
│   ├── Footer.js
│   ├── ProductCard.js
│   ├── Loader.js
│   └── Modal.js
│
└── README.md
               User

                 │

                 ▼

        Client-Side Router

                 │

      ┌──────────┴──────────┐

      ▼                     ▼

 Home Page            Product Page

      │                     │

      ▼                     ▼

     API  <──────────────► JSON

      │

      ▼

 Local Storage

      │

      ▼

 Shopping Cart

client side routing
/

/products

/products/7

/cart

/about
 example 
const routes = {
    "/": homePage,
    "/products": productsPage,
    "/cart": cartPage,
    "/about": aboutPage
};

function router() {
    const path = location.pathname;
    routes[path]?.();
}

window.addEventListener("popstate", router);

router();

Using Fake API
GET /products

GET /products/3

GET /products/categories

GET /products/category/electronics

example 
async function getProducts(){

const response = await fetch(
"https://fakestoreapi.com/products"
);

return await response.json();

}

state management 
App State

{

products: [],

cart: [],

favorites: [],

theme: "dark",

search: "",

category: "electronics",

page:1

}

local storage
cart

theme

favorites

recentProducts