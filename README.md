# JSONPlaceholder API Demo Collection

This project contains a simple [Postman](https://www.postman.com/) collection that demonstrates basic API testing against the [JSONPlaceholder](https://jsonplaceholder.typicode.com/) dummy API.

## Contents

- `JSONPlaceholder_Demo.postman_collection.json`: The exported Postman collection containing requests and test scripts.

## Requests Included

The collection covers basic CRUD (Create, Read, Update, Delete) operations on the `/posts` endpoint:

1.  **Get All Posts**: Fetches a list of posts and verifies the response format and status code.
2.  **Get Single Post**: Fetches a specific post (ID 1) and verifies its properties.
3.  **Create Post**: Sends a POST request to create a new post and verifies the response.
4.  **Update Post**: Sends a PUT request to update an existing post and verifies the changes.
5.  **Delete Post**: Sends a DELETE request to remove a post and verifies the successful status code.

## How to Use

1.  Open Postman.
2.  Click on **Import** in the top left corner.
3.  Select the `JSONPlaceholder_Demo.postman_collection.json` file from this repository.
4.  Once imported, you can run the requests individually or use the **Collection Runner** to run all tests sequentially.

## Test Scripts

Each request includes basic tests written in JavaScript (using Postman's `pm.test` API) to validate:
- HTTP Status Codes (e.g., 200 OK, 201 Created)
- Response structures (e.g., ensuring response is an array or object)
- Data validation (e.g., checking specific property values)
