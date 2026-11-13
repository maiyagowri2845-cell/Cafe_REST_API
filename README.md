# ☕ Cafe WiFi API

A Flask-based REST API that allows users to discover cafes based on their location and access information about their amenities, Wi-Fi availability, seating capacity, and coffee prices.

The application uses **Flask** for backend development, **Flask-SQLAlchemy** for database operations, and **SQLite** for data storage.

## 🚀 Features

- **Get Random Cafe:** Retrieve a randomly selected cafe from the database.
- **Get All Cafes:** Fetch all available cafes, sorted alphabetically by name.
- **Search Cafes:** Find cafes based on their location.
- **Add New Cafe:** Add cafe details to the database.
- **Update Coffee Price:** Modify the coffee price of an existing cafe.
- **Delete Cafe:** Remove a cafe from the database using an API key for authorization.

## 🛠️ Technologies Used

- Python
- Flask
- Flask-SQLAlchemy
- SQLAlchemy ORM
- SQLite
- REST API
- JSON

## 📁 Project Structure

```text
Cafe-WiFi-API/
│
├── app.py
├── cafes.db
├── requirements.txt
├── README.md
├── .gitignore
│
├── templates/
│   └── index.html
│
└── static/
```

*Note: The SQLite database is created locally when the application runs. It is excluded from version control.*

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/maiyagowri2845-cell/Cafe_REST_API.git
cd Cafe-WiFi-API
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python app.py
```

The application will run locally at:

```text
http://127.0.0.1:5000/
```

## 🔗 API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Display the home page |
| GET | `/random` | Retrieve a random cafe |
| GET | `/all` | Retrieve all cafes |
| GET | `/search?loc=LOCATION` | Search cafes by location |
| POST | `/add` | Add a new cafe |
| PATCH | `/update_price/<cafe_id>?new_price=PRICE` | Update coffee price |
| DELETE | `/report_closed/<cafe_id>?api_key=API_KEY` | Delete a cafe |

## 📌 Example API Responses

### Get a Random Cafe

**Request:**

```http
GET /random
```

**Response:**

```json
{
  "cafe": {
    "id": 1,
    "name": "Example Cafe",
    "location": "Bangalore",
    "has_wifi": true,
    "has_sockets": true
  }
}
```

### Search Cafes by Location

**Request:**

```http
GET /search?loc=Bangalore
```

Returns cafes matching the specified location.

### Add a New Cafe

**Request:**

```http
POST /add
```

Accepts cafe information through form data.

### Update Coffee Price

**Request:**

```http
PATCH /update_price/1?new_price=150
```

Updates the coffee price for the cafe with ID 1.

### Delete a Cafe

**Request:**

```http
DELETE /report_closed/1?api_key=YOUR_API_KEY
```

Requires a valid API key to authorize deletion.

## 🔐 API Authorization

The delete endpoint uses an API key to restrict unauthorized deletion requests.

For demonstration purposes, the API key is currently hardcoded in the application. For production applications, sensitive credentials should be stored securely using environment variables.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Building RESTful APIs using Flask.
- Implementing CRUD operations.
- Working with HTTP methods such as GET, POST, PATCH, and DELETE.
- Integrating SQLite databases using SQLAlchemy ORM.
- Handling HTTP request parameters and JSON responses.
- Implementing basic API key authentication.

## 👩‍💻 Author

**Shree Gowri R Maiya**

