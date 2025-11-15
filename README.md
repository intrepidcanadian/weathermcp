# Weather MCP Server

A Model Context Protocol (MCP) server that provides weather alerts and forecasts from the National Weather Service (NWS) API.

## Features

- **get-alerts: Get weather alerts for a US state**
- **get-forecast: Get weather forecast for a location (latitude/longitude)**

## Local Development

```bash
npm install
npm run build
npm start
```

The server will run on `http://localhost:3000/mcp`

## Deployment to Heroku

1. Install Heroku CLI: `brew install heroku/brew/heroku`
2. Login: `heroku login`
3. Create Heroku app: `heroku create your-app-name`
4. Deploy: `git push heroku main`

After deployment, update `server.json` with your Heroku app URL.

## Configuration

Update `server.json` with:
- Your GitHub username and repository name
- Your Heroku app URL

## License

ISC

