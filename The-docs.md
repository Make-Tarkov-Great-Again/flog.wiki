

# FLog - Go Logging Library Documentation

## Installation
```go
import "github.com/Make-Tarkov-Great-Again/flog/v4/flog"
```

## Quick Start
```go
config := flog.Config{
    LogFolder:    "/path/to/desired/logfolder.log",
    LogConsole:   true,
    FormatPrefix: "%",
}
flog.Init(config)

//OR If you dont care about customizing it too much
//flog.Init(flog.Default())

flog.Info("Starting application...")
flog.Error("An error occurred:", err)
```

## Features
- Multiple log levels (Error, Warn, Info, Debug, Success)
- Color-coded console output
- Concurrent file logging with buffered writes
- Automatic log rotation
- Silent logging
- Caller information tracking
- Formatted logging
- Performance optimization with sync.Pool

## Configuration

### Config Structure
```go
type Config struct {
    LogFolder     string  // Base folder for log files
    Colors        Colors  // Console color configuration
    LogConsole    bool    // Enable/disable console logging
    LogFilePrefix string  // Prefix for log files
    FormatPrefix  string  // Format specifiers prefix (default: "!")
}
```

### Colors Configuration
Default colors:
- Error: Red (#EA0101)
- Warning: Orange (#EAAD01)
- Info: Blue (#0056EA)
- Success: Green (#01EB6E)

Custom colors can be set via:
```go
type Color string

type Colors struct {
    LogError   Color
    LogWarn    Color
    LogInfo    Color
    LogSuccess Color
    LogDebug   Color
}

//...
	config.Colors.LogError.Set(flog.AnsiRGB(flog.RGB{R: 255, G: 0, B: 0,}))

```

## Logging Functions

### Standard Logging
```go
flog.Info("Regular info message")
flog.Error("Error occurred:", err)
flog.Warn("Warning message")
flog.Debug("Debug information")
```

### Formatted Logging
```go
flog.InfoF("User !1 logged in from !2", username, ip)
flog.ErrorF("Failed to process item !1: !2", itemID, err)
```

### Silent Logging
```go
flog.SInfo("Background task completed")
```

## File Structure
Logs are organized in folders by log level:
```
logs/
  ├── error/
  ├── warn/
  ├── info/
  └── debug/
```

## Log Format
Each log entry includes:
- Timestamp [HH:MM:SS.mmm]
- Caller information (function name and line number)
- Message

Example:
```
[INFO] [15:04:05.123] [main.processTask → 42]: Processing started for user John
```

## Performance Features
1. Buffered writing with bufio.Writer (32KB buffer size).
2. Memory optimization with sync.Pool and caller information caching.

## Cleanup
Call `Cleanup()` before program termination to flush logs and close files:
```go
logger.Cleanup()
```

## Measurement Module
For performance tracking:
```go
defer measurment.Un(measurment.Trace("functionName"))
```
Output:
```
START: functionName
END: functionName ElapsedTime: [duration]
```
## Core Functions

### Init
```go
func Init(config Config)
```
Initializes the logger with the provided configuration.

### Cleanup
```go
func (l *Logger) Cleanup()
```
Flushes logs and closes file handles.

### Internal Functions
- `getCallerInfo(skip int)`: Retrieves caller information.
- `periodicFlush()`: Flushes logs periodically.
- `initLogFiles()`: Sets up log files.
- `initFolders()`: Creates log directories.

## Measurement Functions

### Trace
```go
func Trace(s string) (string, time.Time)
```

### Un
```go
func Un(s string, startTime time.Time)
```

## Best Practices
1. Initialize the logger at program start.
2. Use appropriate log levels.
3. Call `Cleanup()` before exit.
4. Use silent logging for background tasks.

## Error Handling
Returns errors for:
- Folder creation failures.
- File opening issues.
- Write failures.

