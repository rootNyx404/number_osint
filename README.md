# ARUPDARK.ONLINE - Number Information

A phone number lookup (OSINT) web application built with Python Flask. It provides a clean mobile-friendly web interface for querying phone number information through an external API.

## Features

- Mobile-friendly responsive web UI
- Number lookup through a Flask proxy endpoint (hides your API key from the browser)
- Displays: phone number, full name, father's name, Aadhaar number, address, network circle, alternate number, email
- Raw JSON viewer for full API response
- Disclaimer popup on first visit
- Optional PORT configuration via environment variable

## Requirements

- Python 3.6+
- Flask
- Requests

## Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Install dependencies
pip install flask requests

# Run the server
python3 number_osint.py
```

## Configuration

The application reads API credentials from environment variables:

```bash
export USER_API_URL="https://your-api-endpoint.com"
export USER_API_KEY="your-api-key"

# Optionally change the port (default: 5000)
export PORT=5000

python3 number_osint.py
```

> Note: The API endpoint and key are not bundled with the project. You need to obtain them from your own API provider and set them before using the lookup feature.

## Usage

1. Start the server with your API credentials configured.
2. Open `http://127.0.0.1:5000` in your browser.
3. Enter a 10-digit mobile number and click **GET INFORMATION**.

## API Endpoint

### POST `/api/lookup`

Proxy endpoint used by the frontend.

Request body:

```json
{
  "number": "9876543210"
}
```

Success response:

```json
{
  "status": "success",
  "result": [
    {
      "num": "9876543210",
      "name": "...",
      "fname": "...",
      "aadhar": "...",
      "address": "...",
      "circle": "...",
      "alt": "...",
      "email": "..."
    }
  ]
}
```

Error response:

```json
{
  "status": "error",
  "message": "Error description"
}
```

## Project Structure

```
number_osint.py   # Flask app: server, API proxy, and embedded HTML/CSS/JS frontend
```

## Disclaimer

This tool is for educational and security awareness purposes only. All data is obtained from publicly available sources. Use responsibly and ethically. You are responsible for complying with all applicable laws in your jurisdiction.
