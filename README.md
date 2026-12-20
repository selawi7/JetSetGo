# JetSetGo

Plan trips with a React client, an Express API and MongoDB. Run both services locally so the browser can request recommendations and save user data.

## Run locally

Use Node.js 22 LTS with npm, Git and a running MongoDB instance. You also need an OpenAI API key for the recommendations service.

### 1. Install both sets of packages

```bash
git clone https://github.com/selawi7/JetSetGo.git
cd JetSetGo
npm ci --prefix server
npm ci --prefix client
```

### 2. Configure the API

Create a local `.env` file in the repository root, alongside `client/` and `server/`. Replace the placeholders with your own development values. Never commit this file.

```dotenv
NODE_ENV=development
PORT=5002
MONGODB_URI=mongodb://127.0.0.1:27017/jetsetgo
JWT_SECRET=replace_with_a_random_secret
OPENAI_API_KEY=replace_with_your_key
UNSPLASH_ACCESS_KEY=replace_for_destination_photos
```

### 3. Start the API

From the repository root, run the entry point directly so dotenv reads the root file.

```bash
node server/src/server.js
```

Wait for the server to report port 5002. If it retries the database connection, check that MongoDB is running and the URI includes a database name.

### 4. Start the web app

Open a second terminal in the same repository root.

```bash
npm start --prefix client
```

Open [localhost:3000](http://localhost:3000). The client defaults to `http://localhost:5002/api`. If you change ports, set `REACT_APP_API_BASE_URL` in `client/.env.local` and restart the client.

For optional integrations, check `client/src/config.js`. Values prefixed with `REACT_APP_` are visible in the browser. Keep private API credentials on the server.
