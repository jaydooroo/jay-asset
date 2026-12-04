# Jay Asset

A web app that shows how to split a portfolio each month under tactical asset-allocation strategies (PAA, DAA, VAA, CDM, GEM, GTAA, LAA and static allocations), in English and Korean.

**Live:** https://asset.jehyeonlee.net

## How it works

```
asset.jehyeonlee.net  (React, AWS Amplify Hosting)
        │
        ▼
Lambda Function URL ── one Lambda (AWS SAM), handler: backend/lambda_handler.py
        ├─ /api/* requests                            → Flask app (backend/app.py)
        ├─ market_data_ingest   weekdays 21:00 ET     ← EventBridge Scheduler
        └─ performance_refresh  1st of month 08:00 ET ← EventBridge Scheduler
        ▼
DynamoDB: daily prices · strategy performance · response cache
```

- **Daily price pipeline:** after each US market close, a scheduled job loads daily prices from Tiingo into DynamoDB and back-fills days it missed (`backend/market/ingest.py`).
- **Strategies:** each strategy reads prices only from DynamoDB and returns target weights and share counts for the amount the user enters (`backend/strategies/`).
- **Performance:** a monthly job backtests the strategies and stores the results, so the page shows them without recomputing (`backend/performance/`).
- **Caching:** API results are cached in DynamoDB. Keys combine the strategy, its normalized parameters, the day and a hash of the strategy code, so a deploy never serves stale plans (`backend/cache/`).
- **Infrastructure as code:** the Lambda, schedules and permissions are defined in `template.yaml` (AWS SAM). The DynamoDB tables are existing tables that the stack references by name only.

## Tech

React, MUI · Python, Flask · AWS Lambda, DynamoDB, EventBridge Scheduler, SAM, Amplify · Tiingo API · Docker (DynamoDB Local)

## Run locally

Backend (details in [backend/README.md](backend/README.md)):

```powershell
.\scripts\load-backend-env.ps1   # points the backend at the AWS tables
cd backend
python app.py                    # http://localhost:5000
```

To run against DynamoDB Local in Docker instead, see [docs/dynamodb-local.md](docs/dynamodb-local.md).

Frontend:

```powershell
npm install
npm start                        # http://localhost:3000
```

## Deploy

- Frontend: push to `main`, and AWS Amplify builds and deploys it.
- Backend: `.\scripts\deploy-backend.ps1` (AWS SAM).

Full procedure, one-time setup and troubleshooting are in [docs/deployment.md](docs/deployment.md) (Korean).

## API

| Method | Path | Returns |
|---|---|---|
| GET | `/api/strategies` | Available strategies and their parameters |
| POST | `/api/calculate` | Target allocation and share counts for a strategy and amount |
| GET | `/api/performance` | Stored backtest results |
| GET | `/api/health` | Health check |

To add a strategy, follow [backend/NEW_STRATEGY_CHECKLIST.md](backend/NEW_STRATEGY_CHECKLIST.md).
