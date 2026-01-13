# Warehouse Inventory API

A Postman collection for testing warehouse inventory management API endpoints. This collection includes automated tests for product retrieval, inventory validation, and order creation functionality.

## 📋 Overview

This API testing suite provides comprehensive coverage for warehouse inventory operations including:
- Product catalog management
- Inventory tracking
- Order/cart creation and validation
- Stock level verification

## 🚀 Quick Start

### Prerequisites
- [Postman](https://www.postman.com/downloads/) installed
- Access to the warehouse API endpoint

### Installation

1. **Import the Collection**
   - Open Postman
   - Click on **Import**
   - Select `Warehouse Inventory API.postman_collection.json`

2. **Import the Environment**
   - Click on **Environments** in the left sidebar
   - Click **Import**
   - Select `Warehouse-Dev.postman_environment.json`

3. **Configure Base URL**
   - Select the `Warehouse-Dev` environment
   - Set the `baseUrl` variable to your API endpoint (e.g., `https://dummyjson.com`)

## 📡 API Endpoints

### 1. Get All Products (Inventory)
**Endpoint:** `GET {{baseUrl}}/products`

Retrieves the complete product inventory list.

**Automated Tests:**
- ✅ Status code is 200
- ✅ Response time is under 1000ms
- ✅ Products array exists and contains data
- ✅ Each product has required fields (id, title, price, stock)
- ✅ Stock levels are non-negative
- ✅ Prices are greater than zero

---

### 2. Get Single Product (By ID)
**Endpoint:** `GET {{baseUrl}}/products/{id}`

Retrieves detailed information for a specific product.

**Example:** `GET {{baseUrl}}/products/1`

**Automated Tests:**
- ✅ Status code is 200
- ✅ Product has required fields (id, title, price, stock)
- ✅ Price and stock values are valid
- ✅ Correct product ID is returned
- ✅ Saves product data to environment variables for subsequent requests

**Environment Variables Set:**
- `productId` - Product identifier
- `productStock` - Current stock level
- `productPrice` - Product price

---

### 3. Create Order (Cart)
**Endpoint:** `POST {{baseUrl}}/carts/add`

Creates a new order/cart with specified products.

**Request Body:**
```json
{
  "userId": 1,
  "products": [
    {
      "id": {{productId}},
      "quantity": 1
    }
  ]
}
```

**Automated Tests:**
- ✅ Order created successfully (status 200 or 201)
- ✅ Order contains products array
- ✅ Totals are calculated (total, totalQuantity)
- ✅ Correct product ID is used
- ✅ Ordered quantity doesn't exceed available stock
- ✅ Saves order data to environment variables

**Environment Variables Set:**
- `orderQuantity` - Total quantity ordered
- `orderTotal` - Total order amount

## 🔧 Environment Variables

The `Warehouse-Dev` environment includes the following variables:

| Variable | Description | Set By |
|----------|-------------|--------|
| `baseUrl` | API base URL (must be configured manually) | User |
| `productId` | Current product ID being tested | Get Single Product |
| `productStock` | Available stock for current product | Get Single Product |
| `productPrice` | Price of current product | Get Single Product |
| `orderQuantity` | Quantity in created order | Create Order |
| `orderTotal` | Total amount of created order | Create Order |

## 🧪 Running Tests

### Run Individual Requests
1. Select the `Warehouse-Dev` environment
2. Choose a request from the collection
3. Click **Send**
4. View test results in the **Test Results** tab

### Run Entire Collection
1. Click the three dots (**...**) next to the collection name
2. Select **Run collection**
3. Configure run settings
4. Click **Run Warehouse Inventory API**
5. View detailed test results

### Command Line (Newman)
```bash
# Install Newman
npm install -g newman

# Run the collection
newman run "Warehouse Inventory API.postman_collection.json" \
  -e "Warehouse-Dev.postman_environment.json" \
  --env-var "baseUrl=https://dummyjson.com"
```

## 📊 Test Coverage

The collection includes **15+ automated tests** covering:

- **Performance Testing**
  - Response time validation
  
- **Data Validation**
  - Schema validation for products and orders
  - Required field presence
  - Data type verification
  
- **Business Logic**
  - Stock level constraints
  - Price validation
  - Order quantity limits
  - Inventory consistency

## 🔄 Workflow

The collection is designed to run sequentially:

1. **Get All Products** → Validates inventory list structure
2. **Get Single Product** → Retrieves specific product details and saves to environment
3. **Create Order** → Uses saved product data to create an order with validation

This workflow ensures that environment variables are properly populated for dependent requests.

## ⚙️ Configuration

### Setting the Base URL

Before running the collection, set your API base URL:

1. Click on **Environments** → `Warehouse-Dev`
2. Set the `baseUrl` variable to your API endpoint
3. Save the environment

**Example Base URLs:**
- Development: `https://api-dev.warehouse.com`
- Staging: `https://api-staging.warehouse.com`
- Production: `https://api.warehouse.com`
- Test API: `https://dummyjson.com` (for testing with sample data)

## 🐛 Troubleshooting

### Common Issues

**"baseUrl is not defined"**
- Ensure the `Warehouse-Dev` environment is selected
- Verify the `baseUrl` variable is set in the environment

**Tests Failing on "Stock Validation"**
- Check that the product has sufficient stock
- Verify the `productStock` variable is populated from previous requests

**401 Unauthorized**
- Add authentication headers if required by your API
- Check API key or token validity

## 📝 Notes

- The collection uses dynamic variables for seamless workflow execution
- Tests automatically validate business rules (stock limits, pricing)
- POST requests support both 200 and 201 status codes for flexibility
- All monetary values are validated to be positive
- Stock levels are validated to be non-negative

## 🤝 Contributing

When adding new endpoints:
1. Include comprehensive automated tests
2. Document all environment variables used
3. Update this README with endpoint details
4. Follow existing naming conventions

## 📄 License

This testing suite is provided as-is for warehouse inventory API validation purposes.

---

**Last Updated:** January 13, 2026  
**Postman Collection Version:** 2.1.0
