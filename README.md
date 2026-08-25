# SMTP Event Reminder

A small SMTP client that reads dated events from a text file, finds events occurring exactly six days from today, and sends a reminder email through a local SMTP server. It speaks the SMTP conversation directly over a TCP socket.

## Requirements

- .NET 8 SDK
- Plain-text SMTP server reachable at `127.0.0.1:25`
- An `events.txt` file containing one `day/month event` entry per line

## Setup and run

Set the sender and recipient addresses, then start the application.

PowerShell:

```powershell
$env:SMTP_SENDER = "reminder-sender@localhost"
$env:SMTP_RECIPIENT = "reminder-recipient@localhost"
dotnet restore
dotnet run
```

Bash:

```bash
export SMTP_SENDER=reminder-sender@localhost
export SMTP_RECIPIENT=reminder-recipient@localhost
dotnet restore
dotnet run
```

If no entry matches the date six days ahead, the program exits without opening an SMTP connection.

## Project structure

- `SMTPClientApp.cs` — event filtering and the raw SMTP client conversation.
- `events.txt` — required sample event dataset.
- `Practical6.csproj` — .NET 8 project configuration.

## Category

Computer Networks — Email and SMTP
