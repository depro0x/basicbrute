# HTTP Basic Auth Brute Force Tool

A multi-threaded Python script for testing HTTP Basic Authentication with various filtering and matching options.

## Features

- **Multi-threaded**: Configurable number of threads (default: 50)
- **Flexible input**: Support for single username/password or files
- **Advanced filtering**: Filter results by status code, response text, or response length
- **Precise matching**: Match specific status codes, response text, or response length
- **Progress tracking**: Real-time progress updates
- **Color-coded output**: Easy-to-read results with colorama

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install requests colorama
```

## Usage

### Basic Syntax

```bash
python3 http_basic_auth_bruteforce.py -t <URL> -u <USERNAME> -p <PASSWORD> [OPTIONS]
```

### Arguments

**Required:**
- `-t`, `--target`: Target URL
- `-u`, `--username`: Username or file of usernames (prefix with @)
- `-p`, `--password`: Password or file of passwords (prefix with @)

**Optional - Matching:**
- `-mc`, `--match-code`: Match HTTP status code
- `-ms`, `--match-string`: Match response text
- `-ml`, `--match-length`: Match response length

**Optional - Filtering:**
- `-fc`, `--filter-code`: Filter out HTTP status code
- `-fs`, `--filter-string`: Filter out response text
- `-fl`, `--filter-length`: Filter out response length

**Optional - Performance:**
- `-thread`, `--threads`: Number of threads (default: 50, max: 200)

### Examples

**1. Single username with password file:**
```bash
python3 http_basic_auth_bruteforce.py -t http://example.com -u admin -p @passwords.txt
```

**2. Username file and password file:**
```bash
python3 http_basic_auth_bruteforce.py -t http://example.com -u @usernames.txt -p @passwords.txt
```

**3. With status code match (only show 200 responses):**
```bash
python3 http_basic_auth_bruteforce.py -t http://example.com -u @usernames.txt -p @passwords.txt -mc 200
```

**4. With response text match:**
```bash
python3 http_basic_auth_bruteforce.py -t http://example.com -u admin -p @passwords.txt -ms "Welcome"
```

**5. Filter out 401 responses:**
```bash
python3 http_basic_auth_bruteforce.py -t http://example.com -u @usernames.txt -p @passwords.txt -fc 401
```

**6. Filter out specific response text:**
```bash
python3 http_basic_auth_bruteforce.py -t http://example.com -u @usernames.txt -p @passwords.txt -fs "Unauthorized"
```

**7. Custom thread count:**
```bash
python3 http_basic_auth_bruteforce.py -t http://example.com -u @usernames.txt -p @passwords.txt -thread 100
```

**8. Combine multiple filters:**
```bash
python3 http_basic_auth_bruteforce.py -t http://example.com -u @usernames.txt -p @passwords.txt -mc 200 -ms "Dashboard" -fc 401
```

## File Format

When using files for usernames or passwords, use one entry per line:

**usernames.txt:**
```
admin
administrator
root
user
```

**passwords.txt:**
```
password
123456
admin
root
```

## Output

The tool provides:
- Real-time progress updates every 100 attempts
- Immediate notification when valid credentials are found
- Final summary with all valid credentials
- Color-coded output (green for success, red for errors, yellow for warnings)

## Notes

- Prefix filenames with `@` to indicate a file input (e.g., `@passwords.txt`)
- Without specific match criteria, the tool considers status codes 200, 301, 302, 303, 307, 308 as successful
- The tool respects timeouts and handles connection errors gracefully
- Use responsibly and only on systems you have permission to test

## Disclaimer

This tool is for educational and authorized security testing purposes only. Unauthorized access to computer systems is illegal. Always obtain proper authorization before testing any system.
