
# NC Messenger

NC Messenger is a simple terminal-based 1-to-1 chat application built with Python and `nc` (netcat). It uses a curses-based UI for a better chat experience.

## Getting Started

Follow these steps to set up and use NC Messenger:

### Prerequisites

- Python 3.6 or later (with the `curses` module, included by default on macOS/Linux)
- `nc` (netcat) installed and available in your PATH
	- On macOS, `nc` is usually pre-installed
	- On Linux, install with your package manager (e.g., `sudo apt install netcat`)
 - Git

### Installation

Clone the repository:

```bash
git clone https://github.com/De1836/nc-messenger.git
cd nc-messenger
```

Ensure the main script is executable:

```bash
chmod +x ncmessage
```

### Usage

Run the messenger with:

```bash
./ncmessage
```

You will be prompted for:
- Your username
- Whether you want to host (server) or join (client)
- Port number (default: 9999)
- If joining, the server's IP address

**Commands in chat:**
- `/quit` — Exit the chat
- `/clear` — Clear the chat window

You can also exit at any time with `Ctrl + C`.

**Note:** Both users must run the application and connect using the same port. One user should host, and the other should join using the host's IP address.
