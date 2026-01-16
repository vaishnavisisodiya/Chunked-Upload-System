🚀 Chunked File Upload (ZIP Analyzer)

A full-stack web application designed to upload very large files (8GB+) efficiently using chunked uploads, resumable uploads, and memory-safe streaming, with ZIP file inspection support.

📌 Project Objective

Uploading very large files often fails due to network interruptions, browser limitations, or server memory issues.
This project solves those problems by splitting files into smaller chunks and uploading them safely and reliably.

🛠 Tech Stack
Layer	Technology
Frontend	React.js
Backend	Node.js (Express)
Database	MySQL
Containerization	Docker
ZIP Analysis	yauzl
Hashing	SHA-256
✨ Key Features
🔹 Chunked Upload

Files are split into 5MB chunks using Blob.slice().

Only 3 chunks upload concurrently to keep the browser stable.

Supports out-of-order chunk delivery.

🔹 Resume Upload Support

File is identified using a unique hash.

Backend checks MySQL for uploaded chunks.

Upload continues from the last uploaded position after refresh or network failure.

🔹 Backend Efficiency

Uses streaming I/O (no full file in memory).

Writes chunks directly using byte offsets.

Verifies final file using SHA-256 checksum.

🔹 ZIP File Analyzer

Uses yauzl to preview ZIP contents.

Lists top-level files without extracting the ZIP.

🔹 Reliability Handling
Case	Solution
Duplicate finalize	MySQL GET_LOCK
Network failure	Exponential Backoff Retry
Chunk order	Offset-based write
Data integrity	SHA-256 validation
🐳 Run Using Docker (Recommended)
docker-compose up --build


Open in browser:

http://localhost:3000

⚙ Manual Setup
Database

Create database:

CREATE DATABASE chunked_uploads;


Run queries mentioned in server.js comments.

Backend
cd backend
npm install
node server.js

Frontend
cd frontend
npm install
npm start

📊 Project Flow

User selects file

File splits into chunks

Frontend sends hash

Backend checks existing chunks

Only missing chunks upload

Backend merges using offsets

ZIP contents previewed

⚖ Technical Trade-offs

Current hash uses file metadata for speed.

In production, partial content hashing would improve security.

UI auto-resumes but manual pause button can be added later.

🔮 Future Improvements

Manual pause/resume button

Progress analytics

Cloud storage integration

Authentication system

Upload history dashboard