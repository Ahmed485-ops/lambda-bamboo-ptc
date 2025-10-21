# Unit Tests - Lambda Bamboo-PTC

Date: October 21, 2025
Developer: Ahmed

## Statistics

Active tests: 40
Passing tests: 40 (100%)
Planned tests: 23
Total planned: 63
Test files: 4

## Breakdown by file

test_current_locations.py - 13 tests
- Structure validation, asset_id/circuit_id filters

test_current_measures.py - 8 tests
- Time series, measurement history

test_current_activations.py - 10 tests
- Send/retrieve activations, filter by status

test_handler.py - 9 tests
- HTTP routing, error handling (404, 400)

Total: 40 tests

## What is tested

### Structure validation
- Pydantic models return correct structures
- All required fields are present
- Correct data types

### Functional filters
- Filter by asset_id (returns only the requested asset)
- Filter by circuit_id (returns only the requested circuit)
- Combined filters (asset + circuit)
- Filter by activation status (active, completed)

### Error handling
- Invalid ID → ValueError with "not found" message
- Invalid JSON → HTTP 400 code
- Unknown path → HTTP 404 code

### Lambda handler routing
- GET /locations calls get_all_locations()
- GET /locations/{id} calls get_location_by_id()
- GET /locations/{id}/measures calls get_measures_by_location()
- POST /activations calls send_activation()
- GET /activations calls get_all_activations()

## Planned tests (23)

Advanced hierarchy (3 tests)
- Asset-level activations
- Circuit-level activations
- Mixed activations (location + asset + circuit)

Advanced filters (5 tests)
- Filter by "completed" status
- Multiple filters (multiple statuses)
- Filter by asset_id and circuit_id for activations

Data validation (6 tests)
- ISO format timestamps
- Chronological timestamps
- Valid quality values
- Value variations in time series

Serialization (3 tests)
- JSON-serializable models
- Pydantic serialization by handler

Parameters (6 tests)
- Time parameters (from, to, frequency)
- Default parameters
- Circuit names

## Planning

Today: Essential tests - 40 tests ✓
Tomorrow: Validation + Advanced filters - +12 tests
Day after: Hierarchy + Serialization - +11 tests

Total planned: 63 tests

## Commands

Run all tests:
```bash
docker-compose exec dev pytest tests/ -v
```

Run a specific file:
```bash
docker-compose exec dev pytest tests/test_current_locations.py -v
```

View coverage:
```bash
docker-compose exec dev pytest tests/ --cov=src --cov-report=term-missing
```

## Result

```
============================== 40 passed in 0.20s ===============================
```

100% success

## Methodology

Pattern used: AAA (Arrange-Act-Assert)
- Arrange: Prepare the data
- Act: Call the function
- Assert: Verify the result

Technologies:
- pytest (testing framework)
- unittest.mock (mocking to isolate components)
- Pydantic (model validation)

## Notes

- Tests use mocked data (no real HTTP calls)
- All tests are independent and can be run in any order
- Commented tests are function headers (not complete code)
- AAA pattern applied to all tests for consistency
