# rss

The start of an RSS feed aggregator API in Go (module `github.com/AbiXnash/rss-aggregator`).

Right now `main.go` loads a `.env` file with [godotenv](https://github.com/joho/godotenv), reads `PORT`, and prints
it. It exits if `PORT` isn't set. There's no HTTP server or feed fetching yet. Dependencies are vendored in
`vendor/`.

## Run it

```bash
echo "PORT=8080" > .env
go run .
```
