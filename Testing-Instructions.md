# Testing Your Spring Boot Application

Since you're already connected to the database, let's focus on testing the REST API endpoints. Below are curl commands for testing your Spring Boot application's product management functionality.

## 1. Test Application Health

First, verify the application is running:

```bash
curl http://localhost:8080/api/products
```

This should return an empty array `[]` initially since no products have been added yet.

## 2. Create Products

Let's add some products to the database:

```bash
# Create a laptop product
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Gaming Laptop",
    "description": "High-performance gaming laptop with RGB keyboard",
    "price": 1299.99
  }'

# Create a smartphone product
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Smartphone Pro",
    "description": "Latest smartphone with advanced camera system",
    "price": 899.99
  }'

# Create a headphones product
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Wireless Headphones",
    "description": "Noise-cancelling wireless headphones",
    "price": 199.99
  }'
```

Each request should return the created product with an assigned ID and timestamps.

## 3. Retrieve All Products

Verify all products were created:

```bash
curl http://localhost:8080/api/products
```

This should return a JSON array containing all three products.

## 4. Retrieve a Specific Product

Get a product by its ID (replace `1` with the actual ID from previous responses):

```bash
curl http://localhost:8080/api/products/1
```

This should return the product with ID 1.

## 5. Search Products by Name

Search for products containing "phone" in their name:

```bash
curl "http://localhost:8080/api/products/search?name=phone"
```

This should return products with "phone" in their name (case-insensitive).

## 6. Filter Products by Price

Find products cheaper than £500:

```bash
curl "http://localhost:8080/api/products/price-less-than?price=500"
```

This should return the headphones product (and any other products under £500).

## 7. Update a Product

Update an existing product (replace `1` with an actual product ID):

```bash
curl -X PUT http://localhost:8080/api/products/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Gaming Laptop Pro",
    "description": "Updated high-performance gaming laptop with RGB keyboard and improved cooling",
    "price": 1499.99
  }'
```

This should return the updated product.

## 8. Delete a Product

Delete a product (replace `3` with an actual product ID):

```bash
curl -X DELETE http://localhost:8080/api/products/3
```

This should return a 204 No Content response.

## 9. Verify Deletion

Confirm the product was deleted:

```bash
curl http://localhost:8080/api/products
```

The deleted product should no longer appear in the list.

## 10. Test Error Handling

Try to retrieve a non-existent product:

```bash
curl http://localhost:8080/api/products/999
```

This should return a 404 Not Found response.

## Comprehensive Test Script

Here's a bash script you can use to run all tests in sequence:

```bash
#!/bin/bash

BASE_URL="http://localhost:8080/api"
echo "Testing Spring Boot Application with PostgreSQL..."

# Test 1: Retrieve all products (should be empty initially)
echo -e "\n1. Retrieving all products (initial)"
curl -s $BASE_URL/products | json_pp

# Test 2: Create products
echo -e "\n2. Creating products"
echo "Creating Gaming Laptop:"
PROD1=$(curl -s -X POST $BASE_URL/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Gaming Laptop",
    "description": "High-performance gaming laptop with RGB keyboard",
    "price": 1299.99
  }')
echo $PROD1 | json_pp
PROD1_ID=$(echo $PROD1 | grep -o '"id":[^,}]*' | grep -o '[0-9]\+')

echo "Creating Smartphone Pro:"
PROD2=$(curl -s -X POST $BASE_URL/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Smartphone Pro",
    "description": "Latest smartphone with advanced camera system",
    "price": 899.99
  }')
echo $PROD2 | json_pp
PROD2_ID=$(echo $PROD2 | grep -o '"id":[^,}]*' | grep -o '[0-9]\+')

echo "Creating Wireless Headphones:"
PROD3=$(curl -s -X POST $BASE_URL/products \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Wireless Headphones",
    "description": "Noise-cancelling wireless headphones",
    "price": 199.99
  }')
echo $PROD3 | json_pp
PROD3_ID=$(echo $PROD3 | grep -o '"id":[^,}]*' | grep -o '[0-9]\+')

# Test 3: Retrieve all products again
echo -e "\n3. Retrieving all products (after creation)"
curl -s $BASE_URL/products | json_pp

# Test 4: Retrieve a specific product
echo -e "\n4. Retrieving product with ID $PROD1_ID"
curl -s $BASE_URL/products/$PROD1_ID | json_pp

# Test 5: Search products by name
echo -e "\n5. Searching products with 'phone' in name"
curl -s "$BASE_URL/products/search?name=phone" | json_pp

# Test 6: Filter products by price
echo -e "\n6. Finding products cheaper than £500"
curl -s "$BASE_URL/products/price-less-than?price=500" | json_pp

# Test 7: Update a product
echo -e "\n7. Updating product with ID $PROD1_ID"
curl -s -X PUT $BASE_URL/products/$PROD1_ID \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Gaming Laptop Pro",
    "description": "Updated high-performance gaming laptop with RGB keyboard and improved cooling",
    "price": 1499.99
  }' | json_pp

# Test 8: Delete a product
echo -e "\n8. Deleting product with ID $PROD3_ID"
curl -s -X DELETE -w "%{http_code}" $BASE_URL/products/$PROD3_ID
echo ""

# Test 9: Verify deletion
echo -e "\n9. Verifying deletion (retrieving all products)"
curl -s $BASE_URL/products | json_pp

# Test 10: Test error handling
echo -e "\n10. Testing error handling (retrieving non-existent product)"
curl -s -w "%{http_code}" $BASE_URL/products/999
echo -e "\n"

echo "Testing completed!"
```

Save this as `test-api.sh`, make it executable with `chmod +x test-api.sh`, and run it.

## Verifying Database Changes

While testing the API, you can also verify the changes in the database using your database client:

1. View all products:
   ```sql
   SELECT * FROM products;
   ```

2. Verify product creation:
   ```sql
   SELECT COUNT(*) FROM products;
   ```

3. Check automatic timestamp generation:
   ```sql
   SELECT id, name, created_at, updated_at FROM products;
   ```

4. Verify product updates:
   ```sql
   SELECT * FROM products WHERE name LIKE '%Pro%';
   ```

## What to Look For

During testing, watch for:

1. **Status codes**: 
   - 200 OK for successful GET/PUT requests
   - 201 Created for successful POST requests
   - 204 No Content for successful DELETE requests
   - 404 Not Found for non-existent resources

2. **Response data**:
   - JSON format is correct
   - All fields are properly populated
   - Timestamps are automatically generated

3. **Data persistence**:
   - Changes made through the API are reflected in the database
   - Updates and deletes work correctly

If all these tests pass, your Spring Boot application is correctly configured and working properly with PostgreSQL.