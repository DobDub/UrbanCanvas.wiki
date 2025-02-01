Here's comprehensive API documentation for your mural endpoints using **OpenAPI 3.0** format and a user-friendly Markdown version:

---

### **Markdown Documentation** 📖

# Urban Murals API Documentation

**Base URL**: `http://localhost:3000/api/murals`

## Endpoints

### 1. Get All Murals
- **URL**: `/`
- **Method**: `GET`
- **Description**: Returns all murals in the database
- **Response**: 
  ```json
  [
    {
      "id": 1,
      "name": "City Mural",
      "artist": "Jane Doe",
      "year": "2023",
      "organization": "Arts Council",
      "area": "Downtown",
      "address": "123 Main St",
      "latitude": "40.7128",
      "longitude": "-74.0060",
      "image": "url.jpg"
    }
  ]
  ```

### 2. Search by Artist
- **URL**: `/artist/:artist`
- **Method**: `GET`
- **Parameters**:
  - `artist` (URL path): Full or partial artist name
- **Example**: 
  ```http
  GET /artist/yannick
  ```
- **Response**: Array of matching murals

### 3. Filter by Year
- **URL**: `/year/:year`
- **Method**: `GET`
- **Parameters**:
  - `year` (URL path): 4-digit year or partial match
- **Example**:
  ```http
  GET /year/2023
  ```

### 4. Filter by Organization
- **URL**: `/organization/:org`
- **Method**: `GET`
- **Parameters**:
  - `org` (URL path): Full or partial organization name
- **Example**:
  ```http
  GET /organization/arts%20council
  ```

### 5. Filter by Area
- **URL**: `/area/:area`
- **Method**: `GET`
- **Parameters**:
  - `area` (URL path): Full or partial area name
- **Example**:
  ```http
  GET /area/downtown
  ```

---

## Example Requests

### cURL
```bash
# Get all murals
curl http://localhost:3000/api/murals

# Search for artist
curl http://localhost:3000/api/murals/artist/yannick
```

### JavaScript
```javascript
// Get murals from 2023
fetch('http://localhost:3000/api/murals/year/2023')
  .then(response => response.json())
  .then(data => console.log(data));
```

---

## Error Handling
**500 Error** (Server Error):
```json
{
  "error": "Database connection failed"
}
```

**404 Not Found**:
```json
{
  "error": "Cannot GET /api/invalid-endpoint"
}
```

---

## Response Fields
| Field | Type | Description |
|-------|------|-------------|
| id | integer | Unique identifier |
| name | string | Mural name |
| artist | string | Artist name |
| year | string | Creation year |
| organization | string | Responsible organization |
| area | string | Geographic area |
| address | string | Physical location |
| latitude | string | GPS latitude |
| longitude | string | GPS longitude |
| image | string | URL to mural image |

---

## Notes
1. **Partial Matching**: All text filters use case-insensitive regex
2. **Empty Results**: Returns empty array `[]` if no matches found
3. **URL Encoding**: Use encoded spaces (`%20`) for multi-word parameters
4. **Rate Limit**: No current rate limiting (add if needed)

---

### **OpenAPI 3.0 Specification** 🔗
```yaml
openapi: 3.0.0
info:
  title: Urban Murals API
  version: 1.0.0
servers:
  - url: http://localhost:3000/api/murals
paths:
  /:
    get:
      summary: Get all murals
      responses:
        '200':
          description: Success
  /artist/{artist}:
    get:
      summary: Search by artist
      parameters:
        - name: artist
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Success
  # Add similar entries for other endpoints
```

---

To test the API directly in your browser:
1. Visit `http://localhost:3000/api/murals` for raw JSON
2. Visit `http://localhost:3000` for the HTML view

Would you like me to create a Postman collection or Swagger UI setup for this API? 🛠️