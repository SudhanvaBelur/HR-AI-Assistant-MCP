# 🤖 HR AI Assistant — MCP Server

An AI-powered **HR Management System** built as a [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server. Connect it to Claude Desktop and manage employees, leaves, IT tickets, and meetings entirely through natural language.

---

## ✨ Features

| Domain | Capabilities |
|---|---|
| 👤 **Employees** | Add employees, look up details, list direct reportees |
| 🏖️ **Leave** | Check leave balance, apply for leave, view leave history |
| 🎫 **Tickets** | Raise IT/equipment tickets, update status, list tickets |
| 📅 **Meetings** | Schedule, view, and cancel meetings |
| 📧 **Email** | Send emails via Gmail SMTP |
| 🚀 **Onboarding** | One-prompt full employee onboarding workflow |

---

## 🚀 Quick Start — Install from GitHub (Recommended)

No cloning needed. Uses [`uvx`](https://docs.astral.sh/uv/) to install directly from this repo.

### Prerequisites
- Python 3.13+
- [`uv`](https://docs.astral.sh/uv/getting-started/installation/) installed

### Claude Desktop Config

Add this to your `claude_desktop_config.json`:

**Windows:** `%APPDATA%\Claude\claude_desktop_config.json`  
**macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "hr-assist": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/SudhanvaBelur/HR-AI-Assistant-MCP.git",
        "hr-assist"
      ],
      "env": {
        "CB_EMAIL": "your-gmail@gmail.com",
        "CB_EMAIL_PWD": "your-gmail-app-password"
      }
    }
  }
}
```

> `uvx` will automatically download and cache the package on first run — no manual setup required.

Restart Claude Desktop after saving the config.

---

## 🛠️ Local Setup (Development)

### 1. Clone the repository

```bash
git clone https://github.com/SudhanvaBelur/HR-AI-Assistant-MCP.git
cd HR-AI-Assistant-MCP
```

### 2. Create virtual environment and install dependencies

```bash
uv venv
uv pip install -e .
```

### 3. Set up environment variables

Create a `.env` file in the project root:

```dotenv
CB_EMAIL=your-gmail@gmail.com
CB_EMAIL_PWD=your-gmail-app-password
```

> Use a [Gmail App Password](https://myaccount.google.com/apppasswords), not your regular Gmail password.  
> Enable **2-Factor Authentication** on your Google account first, then generate an App Password under *Security → App Passwords*.

### 4. Configure Claude Desktop (Local)

```json
{
  "mcpServers": {
    "hr-assist": {
      "command": "C:\\path\\to\\HR-AI-Assistant-MCP\\.venv\\Scripts\\python.exe",
      "args": [
        "C:\\path\\to\\HR-AI-Assistant-MCP\\server.py"
      ]
    }
  }
}
```

> **Windows tip:** If your path contains spaces, always use the full absolute path. The `mcp install` CLI may fail on Windows paths with spaces — use the manual config above instead.

---

## 📁 Project Structure

```
HR-AI-Assistant-MCP/
├── server.py            # MCP server — all tools, prompts & entry point
├── utils.py             # Demo seed data
├── email_sender.py      # Gmail SMTP utility
├── pyproject.toml       # Project config & build system
├── .env                 # Local credentials (do NOT commit)
└── HRMS/
    ├── __init__.py
    ├── employee_manager.py
    ├── leave_manager.py
    ├── meeting_manager.py
    ├── ticket_manager.py
    └── schemas.py
```

---

## 🔧 Available MCP Tools

### 👤 Employee Management

| Tool | Parameters | Description |
|---|---|---|
| `add_employee` | `emp_name`, `manager_id`, `email` | Add a new employee to HRMS |
| `get_employee_details` | `name` | Look up an employee by name |
| `direct_reportees` | `manager_id` | List all direct reports of a manager |

### 🏖️ Leave Management

| Tool | Parameters | Description |
|---|---|---|
| `get_employee_leave_balance` | `emp_id` | Check remaining leave days |
| `apply_leave` | `emp_id`, `leave_dates` | Apply for leave on specific dates |
| `get_leave_history` | `emp_id` | View an employee's past leave records |

### 🎫 Ticket Management

| Tool | Parameters | Description |
|---|---|---|
| `create_ticket` | `emp_id`, `item`, `reason` | Raise an IT/equipment request ticket |
| `update_ticket_status` | `ticket_id`, `status` | Update ticket status |
| `list_tickets` | `employee_id`, `status`*, `ticket_id`* | View tickets with optional filters |

### 📅 Meeting Management

| Tool | Parameters | Description |
|---|---|---|
| `schedule_meeting` | `employee_id`, `meeting_datetime`, `topic` | Schedule a meeting |
| `get_meetings` | `employee_id` | List all meetings for an employee |
| `cancel_meeting` | `employee_id`, `meeting_datetime`, `topic` | Cancel a scheduled meeting |

### 📧 Email

| Tool | Parameters | Description |
|---|---|---|
| `send_email` | `to_emails`, `subject`, `body`, `html`* | Send an email via Gmail SMTP |

*\* optional parameter*

---

## 💬 MCP Prompts

### `onboard_new_employee`

A single prompt that triggers a **complete onboarding workflow**:

1. ✅ Adds the employee to HRMS
2. 📧 Sends a welcome email to the new employee
3. 📧 Notifies the manager
4. 🎫 Raises tickets for Laptop, ID Card, and equipment
5. 📅 Schedules an introductory meeting with the manager

**Example — say this to Claude:**
> *"Use the onboard_new_employee prompt for John Doe, manager is Sarah Johnson"*

---

## 🌱 Seeded Demo Data

The server comes pre-loaded with demo employees for testing:

| ID | Name | Role |
|---|---|---|
| E001 | Sarah Johnson | Leadership |
| E002 | Michael Chen | Leadership |
| E003 | David Wilson | Engineering (reports to Sarah) |
| E004 | Tony Sharma | Engineering (reports to David) |
| E005 | James Rodriguez | Engineering (reports to David) |
| E006 | Emily Kim | Product (reports to Michael) |
| E007 | Carlos Mendez | Product (reports to Emily) |
| E008 | Lisa Wong | Product (reports to Emily) |

---

## 🔑 Environment Variables

| Variable | Description |
|---|---|
| `CB_EMAIL` | Gmail address used as the sender |
| `CB_EMAIL_PWD` | Gmail [App Password](https://myaccount.google.com/apppasswords) |

---

## 🐛 Troubleshooting

| Issue | Solution |
|---|---|
| `Failed to canonicalize script path` | Use the full absolute path in the config — spaces in folder names break the `mcp install` CLI on Windows |
| `Email service connection error` | Your corporate network is likely blocking outbound SMTP (port 587). Try from a home/hotspot network, or use an API-based email provider instead |
| `ModuleNotFoundError: email is not a package` | A local file named `email.py` shadows Python's built-in. Rename it (e.g. `email_sender.py`) |
| `Unable to parse claude_desktop_config.json` | File has a UTF-8 BOM or invalid JSON. Resave as UTF-8 without BOM |
| `Server disconnects immediately` | Check the MCP logs in Claude Desktop — usually a missing dependency or import error in `server.py` |

---

## 📄 License

MIT
