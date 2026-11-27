LIVE:https://privacyshield-ai-puce.vercel.app/
# PrivacyShield AI

PrivacyShield AI is a web application that helps identify and remove sensitive information from text and files. It can detect information such as email addresses, phone numbers, Aadhaar numbers, PAN numbers, IP addresses, and credit card numbers.

The main purpose of this project is to make it easier to check documents for personal information before sharing them with others.

## Features

- Detect sensitive information in text.
- Identify different types of personal information.
- Highlight detected information.
- Remove or mask sensitive data.
- Support full masking, partial masking, and pseudonymization.
- Upload and process text and CSV files.
- Compare original text with sanitized text.
- Export the processed result.
- View detection results and statistics through the dashboard.
- Responsive user interface with dark and light themes.

## How it works

Users can paste text or upload a supported file into the application. The application scans the content and identifies possible sensitive information.

After scanning, users can review the detected items and select a sanitization method. The application then generates sanitized text that can be copied or downloaded.

The core detection and sanitization process runs locally in the browser.

## Technologies Used

- React
- TypeScript
- Vite
- Tailwind CSS
- Zustand
- Zod
- Framer Motion
- Lucide React
- Recharts
- PapaParse
- Supabase (optional)

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Ramesh-PR/PRAVICYSHIELD-AI-MAIN.git
```

### 2. Open the project folder

```bash
cd PRAVICYSHIELD-AI-MAIN
```

### 3. Install dependencies

```bash
npm install
```

If the frontend is inside a separate folder:

```bash
cd frontend
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open the local URL provided by Vite in your browser.

## Redaction Methods

### Full Masking

Replaces the detected information completely.

Example:

```text
Original: john@example.com
Result:   [REDACTED_EMAIL]
```

### Partial Masking

Hides part of the information while keeping some characters visible.

Example:

```text
Original: john@example.com
Result:   jo****@example.com
```

### Pseudonymization

Replaces information with an identifier.

Example:

```text
Original: John Smith
Result:   USER_01
```

## Supported Detection Types

- Email addresses
- Phone numbers
- Aadhaar numbers
- PAN numbers
- IPv4 addresses
- IPv6 addresses
- Credit card numbers

Detection is based on patterns and validation rules. It does not verify information against official databases.

## Privacy

Privacy is an important part of this project. The main text detection and sanitization features are designed to work locally in the browser without sending the original content to an external server.

Users should still avoid uploading sensitive documents to untrusted websites and should verify sanitized results before sharing them.

## Project Structure

```text
PRIVACYSHIELD-AI/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── store/
│   │   ├── utils/
│   │   └── types/
│   └── package.json
├── backend/
├── docs/
└── README.md
```

## Purpose

This project was developed to explore data privacy, sensitive information detection, and data sanitization using web technologies.

It provides a simple way to identify personal information and prepare text for safer sharing.

**Author**

**Ramesh**

GitHub: [Ramesh-PR](https://github.com/Ramesh-PR)

## License

This project is intended for learning and development purposes.

