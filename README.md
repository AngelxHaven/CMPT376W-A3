# LogLens 

LogLens is a local command line tool that counts records in a CSV based on their log level. 

The input CSV is read and LogLens reports the number of records that match the specified log level. LogLens does not repair, rewrite or modify the provided file or any of your system files in any way.

## Features
- Count records in CSV log files
- Count all records
- Count records in a specified log level (`INFO`, `WARN`, `ERROR`)

## Requirements

- **Python 3.10** or higher
- A terminal
- No external pip installations are required

## Installation

Detailed installation instructions can be found in the [Installation Guide](docs/INSTALL.md)
### Quick Start:
1. Download and extract the LogLens repo.
2. Open a terminal and go to the root directory, this is where loglens.py is located.
3. Run the following command to see valid command-line options.
```bash
python loglens.py --help
```
You may need to use `py` or `python3` instead based on your OS.
## Usage

LogLens accepts two command-line arguments:
 - --file : This is a ***required*** argument that tells the program where the CSV you want read is.
 - --level : This is an ***optional*** argument that specifies which log level you want counted.
   - Accepted arguments are `INFO`, `WARN`, `ERROR`, all uppercase. 
   - Omitting this argument counts all records.

Here are some examples using the sample CSV provided.
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
Expected Output:
```text
Records matching ERROR: 2
```

## Input format

LogLens supports CSV files that contain these three column headers:
- timestamp
- level
- message

The column headers must match these names exactly. An example of a valid CSV file can be found at [data/sample_logs.csv](data/sample_logs.csv)

## Support

If you encounter any problems or issues, open an issue in the GitHub Repo and describe the problem and the steps to replicate it. If you are providing a screenshot of the issue, ensure there is no sensitive information in the screenshot before uploading. Do ***NOT*** attach any CSVs to your issue.
