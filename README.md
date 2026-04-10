# Custom Activity

A Salesforce Marketing Cloud (SFMC) Journey Builder Custom Activity.

### Installation

First, install all dependencies:
```
npm i
```

### Environment Configuration

Copy `.env-example` to `.env` and fill in the required values:
```
cp .env-example .env
```

#### Required Variables

| Variable | Description |
|---|---|
| `JWT` | JSON Web Token secret used for JWT verification in Journey Builder custom activity callbacks |

#### SFMC Variables (for direct SFMC API access)

These variables are required if the SFMC client (`utils/sfmc-client.js`) is enabled:

| Variable | Description |
|---|---|
| `SFMC_CLIENT_ID` | SFMC API client ID |
| `SFMC_CLIENT_SECRET` | SFMC API client secret |
| `SFMC_SUBDOMAIN` | SFMC tenant-specific subdomain (e.g., `mcXXXXXXXXXX`) |
| `SFMC_ACCOUNT_ID` | SFMC account/MID identifier |
| `DATA_EXTENSION_EXTERNAL_KEY` | External key of the SFMC Data Extension for storing data |

#### Optional Variables

| Variable | Default | Description |
|---|---|---|
| `STACK` | `s11` | SFMC stack identifier, used for Content Security Policy (CSP) frame-ancestors |
| `PORT` | `8081` | Port the application listens on |

> **Note:** The SFMC client in `utils/sfmc-client.js` is currently commented out. If direct SFMC API access is needed (e.g., saving data to Data Extensions), uncomment the code in that file and ensure the SFMC environment variables above are set.

### Running the Application

Development mode (with auto-reload):
```
npm run dev
```

Production mode:
```
npm start
```
