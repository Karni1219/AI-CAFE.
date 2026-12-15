# BTech Walo Ka Cafe — QR-Based Cafe Chatbot

A web-based cafe ordering demo built with **Python, Flask, SQLite, HTML, CSS, and JavaScript**. Customers can open the cafe assistant for their table, browse menu items, check today's specials and popular dishes, like dishes, and place orders through a chat interface. After an order is placed, the page displays an estimated preparation countdown.

> **Project note:** The chatbot currently uses rule-based intent matching and predefined responses in `chatbot.py`. It does not connect to an external generative-AI service or require an AI API key. The order timer is an estimated demo feature, not a live connection to kitchen equipment.

## Features

- **Table-based access:** The home page lists demo tables 1–8. Each table opens its own chat page.
- **Menu browsing:** View available dishes and their descriptions, categories, and prices.
- **Today's specials:** Ask the assistant which dishes are marked as specials.
- **Popular dishes:** Like menu items and view popularity information.
- **Ordering through chat:** Send a message to order a dish from the menu.
- **Order ETA countdown:** Shows the estimated time remaining for an order.
- **SQLite database:** Stores menu, likes, and order information locally.
- **Responsive web interface:** Separate landing page and chat page styled with CSS and JavaScript.
- **QR-code generation:** An optional script can generate a QR code for each table.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask |
| Database | SQLite |
| Frontend | HTML5, CSS3, JavaScript |
| QR generation | `qrcode`, Pillow |

## Project Structure

```text
CAFE-AI-Chat-Bot-main/
├── app.py                 # Flask application and API routes
├── chatbot.py             # Rule-based chatbot responses and order handling
├── db.py                  # SQLite setup and database operations
├── menu_seed.py           # Adds the initial sample menu to the database
├── generate_qr.py         # Generates table-wise QR codes
├── requirements.txt       # Python dependencies
├── README.md
├── templates/
│   ├── home.html          # Cafe landing page and table selection
│   └── chat.html          # Table-specific chatbot interface
└── static/
    ├── style.css          # Frontend styling
    └── script.js          # Chat interactions, menu cards, likes, and countdown
```

## Requirements

- Python 3.9 or newer recommended
- pip
- A modern web browser

## Installation and Setup

1. **Extract** the project ZIP file.
2. Open a terminal or command prompt inside the extracted `CAFE-AI-Chat-Bot-main` folder.
3. (Optional but recommended) Create and activate a virtual environment:

   **Windows:**
   ```bash
   python -m venv venv
   venv\\Scripts\\activate
   ```

   **macOS/Linux:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

4. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```

5. Start the Flask application:
   ```bash
   python app.py
   ```

6. Open this address in your browser:
   ```text
   http://127.0.0.1:5000
   ```

On startup, the application initializes the SQLite database and seeds the sample menu. The database file (`cafe.db`) is created locally when the database initialization runs.

## How to Use

1. Open the home page at `http://127.0.0.1:5000`.
2. Select one of the demo tables (Table 1–8).
3. Use the quick-action buttons or type a message in the chat box.
4. Browse menu results and use **Like** or **Order** on a dish card when available.
5. After placing an order, follow the estimated countdown shown in the order tracker.

### Example Chat Messages

- `menu dikhao`
- `aaj ka special kya hai`
- `sabse popular dish kaunsi hai`
- `confuse hu, kya lu?`
- `mujhe bun samosa order karna hai`
- `mera order kitni der me aayega`

## Generate Table QR Codes (Optional)

The project includes `generate_qr.py` for generating table-specific QR codes. To let a phone on the **same Wi-Fi network** open the app, first find the computer's local IP address and keep the Flask app running. Then run the script in another terminal, replacing the example IP with your computer's IP:

```bash
python generate_qr.py --host 192.168.1.XX --port 5000 --tables 8
```

The generated QR images are saved in the `qr_codes/` folder. Each QR code points to its corresponding table page. Ensure that the phone and computer are on the same network and that the computer's firewall allows the connection.

## Main Flask Routes

| Route | Method | Purpose |
|---|---|---|
| `/` | GET | Displays the landing page and demo table list |
| `/table/<table_no>` | GET | Opens the chatbot page for a table |
| `/api/chat` | POST | Sends a message to the chatbot and returns its response |
| `/api/menu` | GET | Returns menu data |
| `/api/like` | POST | Records a like for a menu item |
| `/api/orders/<table_no>` | GET | Returns active/recent order data for a table |

## Order ETA Logic

The backend estimates an order's preparation time using the dish's configured preparation time, the quantity ordered, and a queue buffer when other orders are being prepared. The frontend converts the expected completion time into a countdown. This is a software demonstration; it does not receive real-time updates from kitchen hardware or staff unless that functionality is added separately.

## Limitations

- Chatbot replies are rule-based; no external AI/LLM API is connected.
- Menu data is sample/demo data stored in SQLite.
- The countdown represents an estimated preparation time, not a guaranteed delivery time.
- The app is configured for local development and demonstration; production deployment would need additional security, validation, and configuration.

## Possible Future Enhancements

- Integrate an NLP model or an external AI API for more flexible conversations.
- Add an admin/kitchen dashboard to manage menu items and order status.
- Add customer authentication and stronger order validation.
- Integrate online payments or UPI payment flow.
- Add multilingual support and production deployment configuration.

## License

No license is specified in this project. Add a `LICENSE` file if you intend to publish or distribute it under a particular license.
