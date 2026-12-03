# How to Install and Use LogLens

These instructions are for everyone. They should work the same way on every machine, so read through them and do what they say.

## Requirements

- **Python 3.10** or higher
- A terminal
- No external pip installations are required

## Installation

### 1. Download or clone this repo
To download the repo: 
1. Open the LogLens GitHub repo
2. Click on the green **Code** button and select **Download ZIP**
3. Extract the ZIP file

Alternatively if you have git intalled, you can clone the repo with:
```bash
git clone REPO_URL
```
The URL can be found by clicking **Code**.
### 2. Navigate to the project directory
Open your terminal and navigate to the directory that contains LogLens.

For example, if you extracted LogLens in your downloads folder you would
```base
cd downloads/LogLens
```
Alternatively, you can find the exact path by locating the `loglens.py` file within your file manager, right clicking it, selecting properties and copying the location shown.

Your directory should contain the following:
```text
LogLens/
├── data/
│   └── sample_logs.csv
├── docs/
│   └── INSTALL.md
├── README.md
└── loglens.py
```

To confirm you are in the correct directory you can run,
```bash
ls
```
and you should something similar to the above.

### 3. Confirm you have the required version of Python
To check the version of python you have,
Run the command below:
```bash
python --version
```
or one of these commands, depending on your OS.
```bash
python3 --vesion
```
```bash
py --version
```
Make sure the version is at least Python 3.10

## Verify Installation

To confirm you have installed the program correctly, 
1. Navigate to the project directory
2. Run the follow commands and verify the outputs

**Test Command 1:**
```bash
python loglens.py --file data/sample_logs.csv
```
**Expected Output:**
```text
Records matching ALL: 6
```
**Test Command 2:**
```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```
**Expected Output:**
```text
Records matching ERROR: 2
```
You may have to use `python3` or `py` depending on your OS. 
## Troubleshooting

**File not Found:** Make sure you are in the repository root and the path to the CSV file is correct.

**Cannot read file:** Make sure the program has permission to read the given CSV file.

**CSV must contain timestamp, level, and message columns:** The headers must be exactly `timestamp`, `level`, and `message`. Other headings will not work.

**Other Issues:** 
- Ensure you have Python 3.10 or newer
- Make sure the --level arguments are all uppercase, `INFO`, `WARN`, `ERROR`.
