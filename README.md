<div align="center">

# ARUPDARK.ONLINE - Number Information

### Phone Number Lookup (OSINT) Web Application

![Python](https://img.shields.io/badge/Python-3.6%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.0-000000?style=for-the-badge&logo=flask&logoColor=white)
![Requests](https://img.shields.io/badge/Requests-API-2CA5E0?style=for-the-badge&logo=python&logoColor=white)
![Version](https://img.shields.io/badge/Version-1.0-FF9933?style=for-the-badge&logo=github&logoColor=white)

![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-138808.svg)
![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Termux%2FLinux-00B0FF.svg)

</div>

---

## Overview

A phone number lookup (OSINT) web application built with **Python Flask**. It provides a clean, mobile-friendly web interface for querying phone number information through an external API, complete with a secure server-side proxy that keeps your API credentials out of the browser.

## Features

| Feature | Description |
|---------|-------------|
| Responsive UI | Mobile-first design that works on any device |
| Server Proxy | Hides your API key from the client browser |
| Number Lookup | Returns name, address, circle, Aadhaar, email and more |
| Raw JSON View | Inspect the complete API response |
| Disclaimer Popup | Shown on first visit |
| Configurable Port | Override the default port with `PORT` |

---

## Requirements

| Dependency | Version |
|------------|---------|
| Python | 3.6 or higher |
| Flask | latest |
| Requests | latest |

---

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

---

## Configuration

Set your API credentials before starting the server:

```bash
export USER_API_URL="https://your-api-endpoint.com"
export USER_API_KEY="your-api-key"

# Optionally change the port (default: 5000)
export PORT=5000

python3 number_osint.py
```

> **Important:** The API endpoint and key are **not** bundled with the project. Obtain them from your own API provider and configure them before using the lookup feature.

---

## Usage

1. Start the server with your API credentials configured.
2. Open `http://127.0.0.1:5000` in your browser.
3. Enter a **10-digit mobile number** and click **GET INFORMATION**.

---

## API Endpoint

### `POST /api/lookup`

Proxy endpoint used by the frontend.

**Request body:**

```json
{
  "number": "9876543210"
}
```

**Success response:**

```json
{
  "status": "success",
  "result": [
    {
      "num": "9876543210",
      "name": "John Doe",
      "fname": "James Doe",
      "aadhar": "XXXX-XXXX-XXXX",
      "address": "Delhi, India",
      "circle": "Delhi",
      "alt": "9876543211",
      "email": "johndoe@example.com"
    }
  ]
}
```

**Error response:**

```json
{
  "status": "error",
  "message": "Error description"
}
```

---

## Project Structure

```
.
├── number_osint.py   # Flask app: server, API proxy, and embedded frontend
└── README.md         # This file
```

---

## Disclaimer

This tool is for **educational and security awareness** purposes only. All data is obtained from **publicly available sources**. Use responsibly and ethically. You are responsible for complying with all applicable laws in your jurisdiction.

---

<div align="center">

**Made with** [Python](https://www.python.org/) and [Flask](https://flask.palletsprojects.com/)

</div>
