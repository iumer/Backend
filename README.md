# Product Manager: Node.js REST API

> 📦 **Archived learning project (2020).** Kept for reference and no longer maintained.

An Express + MongoDB REST API for managing products. It's the server for the React app in **[iumer/Frontend](https://github.com/iumer/Frontend)**.

![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Status](https://img.shields.io/badge/status-archived-lightgrey)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## API

Base path: `/apis/product`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/getallproducts` | List all products |
| `GET` | `/getproduct/:id` | Get one product |
| `POST` | `/addnewproduct` | Create a product |
| `PUT` | `/updateproduct/:id` | Update a product |
| `DELETE` | `/deleteproduct/:id` | Delete a product |

A product has `productName`, `companyName`, `type`, `description` and `price`.

## Getting started

Requirements: Node.js and a MongoDB database (local or Atlas).

```bash
git clone https://github.com/iumer/Backend.git
cd Backend
npm install
cp .env.example .env          # then set MONGODB_URI
export $(cat .env | xargs)
npm start                     # http://localhost:3000
```

## Project structure

```
├── index.js            # App entry: database connection and server start
├── startup/
│   ├── routers.js      # Middleware and route registration
│   └── prod.js         # helmet + compression
├── routes/
│   └── productsapi.js  # Product CRUD endpoints
└── models/
    └── products.js     # Mongoose Product model
```

## License

[MIT](LICENSE) © 2020 iUmer Farooq
