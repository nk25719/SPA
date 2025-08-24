spare-parts-finder/
├── backend/
│   ├── server.js              # Express API server (search, image handling)
│   ├── ingest.js              # Script to embed and load CSV rows into DB
│   ├── schema.sql             # Database schema (parts table + pgvector)
│   ├── package.json           # Node backend dependencies
│   ├── .env                   # Environment variables (OPENAI_API_KEY, DATABASE_URL)
│   └── README.md              # Backend setup instructions
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   └── SearchPage.jsx # React component with form + results list
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   │   └── index.html
│   ├── package.json           # Frontend dependencies (React, Vite, etc.)
│   └── vite.config.js
│
├── data/
│   └── SP_sample1.csv         # Your uploaded sample parts CSV
│
├── docker/
│   ├── Dockerfile.backend     # (optional) containerize backend
│   ├── Dockerfile.frontend    # (optional) containerize frontend
│   └── docker-compose.yml     # spin up API + UI + Postgres
│
└── README.md                  # Project-level overview
