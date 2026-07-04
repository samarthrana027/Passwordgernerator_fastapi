# Password Generator API 🔐

A secure, production-ready password generator built with **FastAPI**. Generate cryptographically strong passwords with customizable options and real-time entropy calculation.

## Features ✨

- 🔒 **Cryptographically Secure**: Uses Python's `secrets` module for true randomness
- ⚙️ **Highly Customizable**: Control character sets, length, and quantity
- 📊 **Entropy Calculation**: Real-time entropy and password strength assessment
- 🛡️ **Ambiguous Character Filtering**: Option to exclude confusing characters (O, 0, l, 1, I)
- 🔄 **Bulk Generation**: Generate up to 20 passwords in a single request
- 📚 **Interactive Docs**: Auto-generated Swagger UI and ReDoc documentation
- 🌐 **CORS Enabled**: Ready for cross-origin requests
- 💪 **Input Validation**: Comprehensive validation with Pydantic models

## Requirements 📋

- Python 3.10+
- FastAPI
- Uvicorn

## Installation 🚀

1. **Clone the repository:**
   ```bash
   git clone https://github.com/samarthrana027/Passwordgernerator_fastapi.git
   cd Passwordgernerator_fastapi
   ```

2. **Install dependencies:**
   ```bash
   pip install fastapi uvicorn pydantic
   ```

3. **Run the server:**
   ```bash
   uvicorn passwordgernerator_fastapi:app --reload
   ```

   The API will be available at `http://localhost:8000`

## API Endpoints 📡

### 1. Generate Passwords

**POST** `/generate`

Generate one or more cryptographically secure passwords.

**Request Body:**
```json
{
  "length": 16,
  "use_uppercase": true,
  "use_lowercase": true,
  "use_digits": true,
  "use_symbols": true,
  "exclude_ambiguous": false,
  "quantity": 1
}
```

**Parameters:**
- `length` (int): Password length between 4–128 (default: 16)
- `use_uppercase` (bool): Include uppercase letters A-Z (default: true)
- `use_lowercase` (bool): Include lowercase letters a-z (default: true)
- `use_digits` (bool): Include digits 0-9 (default: true)
- `use_symbols` (bool): Include special characters (default: true)
- `exclude_ambiguous` (bool): Exclude ambiguous chars (O, 0, l, 1, I) (default: false)
- `quantity` (int): Number of passwords to generate, 1–20 (default: 1)

**Response:**
```json
{
  "passwords": ["aB3$xYzQwE!pL@mN"],
  "length": 16,
  "strength": "Strong",
  "entropy_bits": 94.23,
  "charset_size": 94
}
```

### 2. Health Check

**GET** `/health`

Verify the API is running.

**Response:**
```json
{
  "status": "ok",
  "service": "Password Generator API"
}
```

## Usage Examples 💡

### Example 1: Generate a Single Strong Password

```bash
curl -X POST "http://localhost:8000/generate" \
  -H "Content-Type: application/json" \
  -d '{"length": 20, "quantity": 1}'
```

### Example 2: Generate Multiple Passwords Without Symbols

```bash
curl -X POST "http://localhost:8000/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "length": 12,
    "use_symbols": false,
    "quantity": 5
  }'
```

### Example 3: Generate Passwords Without Ambiguous Characters

```bash
curl -X POST "http://localhost:8000/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "length": 24,
    "exclude_ambiguous": true,
    "quantity": 3
  }'
```

### Example 4: Python Client

```python
import httpx

async def generate_password():
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "http://localhost:8000/generate",
            json={
                "length": 16,
                "use_uppercase": True,
                "use_lowercase": True,
                "use_digits": True,
                "use_symbols": True,
                "quantity": 1
            }
        )
        return response.json()
```

## Password Strength Levels 💪

The API calculates password strength based on entropy bits:

| Entropy (bits) | Strength |
|---|---|
| < 28 | Very Weak |
| 28 - 35 | Weak |
| 36 - 59 | Moderate |
| 60 - 127 | Strong |
| ≥ 128 | Very Strong |

## Interactive Documentation 📖

Once the server is running, access the interactive API documentation:

- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

## Security Best Practices 🔐

1. **Cryptographic Security**: Uses `secrets` module for true randomness, not `random`
2. **HTTPS in Production**: Always deploy with HTTPS/TLS
3. **Rate Limiting**: Consider implementing rate limiting in production
4. **Input Validation**: All inputs are validated using Pydantic
5. **No Logging**: Passwords are never logged or stored

## Error Handling ⚠️

The API returns appropriate HTTP status codes:

- `200 OK`: Successful password generation
- `422 Unprocessable Entity`: Invalid request (e.g., no character sets selected)
- `500 Internal Server Error`: Server error

## Project Structure 📁

```
Passwordgernerator_fastapi/
├── passwordgernerator_fastapi.py  # Main FastAPI application
├── README.md                       # This file
└── requirements.txt               # Python dependencies (optional)
```

## Development 🛠️

### Install Development Dependencies

```bash
pip install fastapi uvicorn pydantic pytest httpx
```

### Run Tests

```bash
pytest tests/
```

### Code Style

The code follows PEP 8 conventions with clear documentation and type hints.

## Deployment 🚀

### Using Gunicorn + Uvicorn

```bash
pip install gunicorn
gunicorn passwordgernerator_fastapi:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

### Using Docker

```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY passwordgernerator_fastapi.py .
CMD ["uvicorn", "passwordgernerator_fastapi:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Contributing 🤝

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License 📄

This project is open source and available under the MIT License.

## Author 👨‍💻

**Samarth Rana**
- GitHub: [@samarthrana027](https://github.com/samarthrana027)

## Support 💬

If you encounter any issues or have questions, please:

1. Check the [Interactive Docs](http://localhost:8000/docs)
2. Review the code comments
3. Open an issue on [GitHub](https://github.com/samarthrana027/Passwordgernerator_fastapi/issues)

## Changelog 📝

### v1.0.0
- Initial release
- Password generation with customizable options
- Entropy calculation and strength assessment
- Health check endpoint
- CORS middleware enabled
- Comprehensive API documentation

---

**Happy Password Generating!** 🎉
