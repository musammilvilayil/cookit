# Cookit 2.0

AI-powered recipe discovery, kitchen management and meal-planning platform.

## Stack
React + Vite + TypeScript | Express + Node.js | MongoDB + Mongoose | Gemini API

## Local setup
1. Install Node.js 20+ and MongoDB Community Server, and start the local MongoDB service.
2. Copy server/.env.example to server/.env and configure JWT and Gemini values. MongoDB defaults to `mongodb://127.0.0.1:27017/cookit`; set `MONGODB_URI` in `server/.env` only if you need a different local address or database.
3. Run npm install from the repository root.
4. Run npm run dev.

Frontend: http://localhost:5173  
API health: http://localhost:5000/api/v1/health

## Scripts
- npm run dev — run client and server
- npm run build — build both workspaces
- npm run lint — type-check both workspaces

AI-generated recipes and nutrition values are estimates. Verify ingredients, allergens and food-safety information. Keep all secrets on the server.
