# Gator - RSS Feed Aggregator CLI

Gator is a tool built in Go.

## Prerequisites
* Go
* PostgreSQL

## Installation

```bash
go install github.com/oanhvi-art/gator@latest
```

## Configuration Setup

```json
{
  "db_url": "postgres://postgres@localhost:5439/gator?sslmode=disable",
  "current_user_name": "unknown"
}
```

## Available Commands
* Register: `gator register <username>`
* Login: `gator login <username>`
* Add Feed: `gator addfeed <name> <url>`
* Aggregation: `gator agg <duration>`
* Browse: `gator browse [limit]`
