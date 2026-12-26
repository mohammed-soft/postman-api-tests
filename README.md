# Postman API Tests – Tuwaiq Test

[![API Tests](https://github.com/mohammed-a-alzahrani/postman-api-tests/actions/workflows/newman.yml/badge.svg)](https://github.com/mohammed-a-alzahrani/postman-api-tests/actions/workflows/newman.yml)

My Postman collection from the Tuwaiq QA bootcamp, tested against [JSONPlaceholder](https://jsonplaceholder.typicode.com) (a free fake REST API) and run automatically with Newman on GitHub Actions.

## Structure
- `postman/collections/Tuwaiq Test/` – the Postman workspace requests (one YAML file per request, with its tests)
- `postman/Tuwaiq Test.postman_collection.json` – the same collection exported for Newman
- `.github/workflows/newman.yml` – runs the collection on every push

## Requests and tests

| # | Request | Method | Checks |
|---|---|---|---|
| 1 | GET USER | GET `/posts?id=1` | 200, only post id 1, all fields present, JSON content type |
| 2 | GET ALL USERS | GET `/posts?_sort=id&_order=desc` | 200, 100 posts, sorted by id descending |
| 3 | GET USER POSTS | GET `/posts?userId=1` | 200, 10 posts, all belong to userId 1 |
| 4 | ADD USER | POST `/posts` | 201, sent data saved, id returned |
| 5 | UPDATE USER | PUT `/posts/1` | 200, title updated, id unchanged |
| 6 | PATCH USER | PATCH `/posts/1` | 200, only the title changes |
| 7 | DELETE USER | DELETE `/posts/1` | 200, empty body |
| 8 | GET USER NOT FOUND | GET `/posts?id=9999` | 200, no post returned (negative case) |
| 9 | ADD PRODUCT | POST `/posts` | 201, name and price saved, id returned |

The response-time check (under 2000 ms) is written once at collection level and runs after every request.

**Total: 9 requests, 25 tests (24 request tests + 1 collection test), 33 checks per run.**

## Run locally
```bash
npm install -g newman newman-reporter-htmlextra
newman run "postman/Tuwaiq Test.postman_collection.json" --reporters cli,htmlextra
```
