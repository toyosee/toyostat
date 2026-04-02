# 🔍 TOYOSEE - toyofilestat Smart File System Intelligence Tool

**Version 3.0 | Production Ready | Portable Binary**

> *"Know your files, control your space"*

---

## 🎯 WHAT IS TOYOSEE - toyofilestat?

It is a **standalone, portable, intelligent file system analyzer** that lives on a USB drive or any other location. No installation. No dependencies. Just pure performance.

**One <2.5MB executable. 50+ features. Zero bloat.**

Unlike slow Windows Explorer or complex GUI tools, TOYOSEE runs entirely in your command line with a stunning green-on-black hacker-style interface. It's built for speed, portability, and real-world use.

---

## ⚡ THE 50+ FEATURES YOU GET

### 📊 Core Scanning Intelligence
- Single-pass directory scanning (2x faster than traditional tools)
- Concurrent multi-core processing (uses ALL your CPU cores)
- Real-time progress bar with clean terminal handling
- Auto-detects optimal worker count for your hardware
- Memory-efficient streaming (no RAM overload on huge folders)

### 📈 File Analysis
- Total file count (millions of files supported)
- Total folder/directory count
- Accurate total size calculation (bytes to TB)
- File type breakdown with visual percentage bars
- Top 10 largest files instantly identified
- Scan time tracking

### 🔄 Duplicate Detection
- Finds duplicate files by name + size
- Shows all locations of duplicate files
- Handles thousands of duplicates efficiently
- Groups duplicates for easy cleanup decisions

### 📅 Time-Based Search
- Find files modified in last X days
- Customizable date range (1, 7, 30, 365 days)
- Shows modification timestamps
- Perfect for finding recent work or old files

### 💾 Size-Based Search
- Find files larger than specified size
- Custom size threshold (any MB value)
- Shows exact file sizes in human-readable format
- Identify space-hogging files instantly

### 🔍 Extension Search
- Find all files with specific extension
- Case-insensitive search (.PDF = .pdf)
- Works with any extension (.go, .jpg, .mp4, .tmp)
- Shows sizes and modification dates

### 📤 Export Capabilities
- **CSV Export** - Open in Excel, Google Sheets, or any spreadsheet
- **JSON Export** - Perfect for scripting and automation
- Timestamped filenames (never overwrite previous exports)
- Structured data ready for analysis

### 🎨 User Experience
- Green-on-black hacker-style terminal UI
- Clean ASCII art banner
- Color-coded sections (cyan, green, yellow, bright)
- Box-drawing characters for professional look
- Progress bar that doesn't break scrollback
- Clear, readable output formatting

### 🎮 Interactive Mode
- Yes/No prompts for all features
- No command-line flags needed for basic use
- Intelligent defaults (7 days, 100MB, etc.)
- Press ENTER to exit (window stays open)

### 🖥️ Command-Line Flags (Power Users)
| Flag | Description |
|------|-------------|
| `-path` | Target directory to analyze |
| `-workers` | Number of concurrent workers (0 = auto) |
| `-verbose` | Show every file as it's scanned |
| `-json` | Output results in JSON format |
| `-no-progress` | Disable progress bar (max speed) |
| `-interactive` | Toggle interactive mode on/off |

---

## 🚀 WHY TOYOSEE IS DIFFERENT

### Portability
| Feature | Traditional Software | TOYOSEE |
|---------|---------------------|---------|
| Installation Required | Yes | **NO** |
| Admin Rights Needed | Often | **NO** |
| Registry Entries | Yes | **NO** |
| Run from USB | No | **YES** |
| Copy to Any Computer | Complicated | **ONE FILE** |
| Leaves Traces | Yes | **NO** |

### Performance
| Folder Size | Windows Explorer | TOYOSEE |
|-------------|------------------|---------|
| 1,000 files | 2-3 seconds | **<1 second** |
| 10,000 files | 20-30 seconds | **2-3 seconds** |
| 100,000 files | 3-5 minutes | **15-20 seconds** |
| 1,000,000 files | 30+ minutes | **3-5 minutes** |

### Intelligence
- **Not just a counter** - Analyzes, categorizes, and reports
- **Not just a viewer** - Finds duplicates, recent files, large files
- **Not just a scanner** - Exports to CSV/JSON for further analysis
- **Not just a tool** - Complete file system intelligence solution

---

## 💿 HOW TO USE

### Quick Start (No Technical Skills Needed)

1. **Download** `toyofilestat.exe` from Releases
2. **Copy** the EXE to any folder you want to analyze
3. **Double-click** the EXE
4. **Watch** as it scans and shows results
5. **Answer** yes/no questions for deeper analysis
6. **Press ENTER** to exit when done

### Power User Examples

# Scan specific directory
toyofilestat.exe -path=C:\Users\YourName\Documents

# Ultra-fast scan (no progress bar)
toyofilestat.exe -path=D:\LargeFolder -no-progress

# JSON output for scripting
toyofilestat.exe -path=C:\Logs -json > report.json

# Verbose mode (see every file)
toyofilestat.exe -verbose

# Skip interactive questions
toyofilestat.exe -interactive=false

# Use 16 workers on SSD
toyofilestat.exe -workers=16

## What happens when you run it?
1. Hacker-style banner displays
2. Progress bar shows scanning status
3. Results appear with file statistics
4. Interactive questions ask what else to do:
   - Export to CSV?
   - Find duplicate files?
   - Show recent files?
   - Show large files?
   - Search by extension?
5. Press ENTER to exit

## Developer
Elijah Abolaji O.
tyabolaji@gmail.com
github.com/toyosee
+2348069213941
