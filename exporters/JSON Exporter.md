# Structure
```
output/
├─ json/
│  ├─ test_results.json
│  ├─ test_results/
│  │  ├─ test case 1.xlsx
│  │  ├─ test case 2.xlsx
│  │  └─ ...
```

The json extractor will generate a `test_results.json` file and a `test_results` folder containing the details of the test cases results in xlsx format.

# test_results.json
The `test_results.json` file will contain the following properties:
- `test_case`: the name of the test case
- `status`: the status of the test case. Can be `success`, `failure` or `error`
- `error.type`: the type of the error if the test case failed or raised an error
- `error.message`: the error message if the test case failed or raised an error
- `source.start`: the start time of the source extraction
- `source.end`: the end time of the source extraction
- `source.duration`: the duration of the source extraction
- `expected.start`: the start time of the expected extraction
- `expected.end`: the end time of the expected extraction
- `expected.duration`: the duration of the expected extraction
- `compare.start`: the start time of the comparison
- `compare.end`: the end time of the comparison
- `compare.duration`: the duration of the comparison

# test_results folder
The `test_results` folder will contain one xlsx file per test case. Each file will contain a sheet with the gap between the source and the expected dataset

# Example
``` json
[
  {
    "name": "Test aggregated data",
    "state": "passed",
    "source": {
      "start": "2024-02-05T17:08:36Z",
      "end": "2024-02-05T17:08:36Z",
      "duration": 0.0032982
    },
    "expected": {
      "start": "2024-02-05T17:08:36Z",
      "end": "2024-02-05T17:08:36Z",
      "duration": 6.0933333333333335e-05
    },
    "compare": {
      "start": "2024-02-05T17:08:36Z",
      "end": "2024-02-05T17:08:36Z",
      "duration": 0.00046468333333333334
    }
  },
  {
    "name": "Test invalid data",
    "state": "failed",
    "source": {
      "start": "2024-02-05T17:08:36Z",
      "end": "2024-02-05T17:08:36Z",
      "duration": 0.00178865
    },
    "expected": {
      "start": "2024-02-05T17:08:36Z",
      "end": "2024-02-05T17:08:36Z",
      "duration": 1.49e-05
    },
    "compare": {
      "start": "2024-02-05T17:08:36Z",
      "end": "2024-02-05T17:08:36Z",
      "duration": 1.8333333333333333e-07
    },
    "error": {
      "type": "count",
      "message": "The count in source dataset (55) is different than the count in the expected dataset (0)"
    }
  }
]
```