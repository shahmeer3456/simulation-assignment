# CryptoView - Real-time Cryptocurrency Price Dashboard
## Network Failure Simulation Assignment

### 🎯 What I Built

A single-page cryptocurrency price dashboard that displays real-time prices for popular cryptocurrencies (Bitcoin, Ethereum, Cardano, and Solana). The application simulates **Option D - Network Failure** by injecting either timeout errors or HTTP 503 Service Unavailable responses when the failure toggle is enabled.

**Key Features:**
- Modern glassmorphism UI with animated starry background
- **Automatic price refresh every 8 seconds** with countdown timer
- Real-time cryptocurrency price cards with market data
- Deterministic failure injection via UI toggle
- Animated crash banner with contextual error messages
- Structured JSON logging to browser console
- Smooth animations and micro-interactions following 2025 design trends
- Visual refresh indicator with spinning animation

---

### 🚀 How to Run

1. **Save the HTML file** as `index.html`
2. **Open in a web browser** (Chrome, Firefox, Safari, or Edge recommended)
3. That's it! No build process, no dependencies, no server required.

**Alternative:** You can also run with a local server:
```bash
# Python 3
python -m http.server 8000

# Node.js (with http-server installed)
npx http-server

# Then open http://localhost:8000
```

---

### 🔧 How to Trigger the Failure

1. **Enable the Failure Toggle**
   - Locate the "Network Failure Simulation" toggle at the top of the page
   - Click the toggle switch to turn it ON (it will turn pink/red)
   - The status will change from "OFF" to "ON"

2. **Wait for Automatic Trigger**
   - The app automatically refreshes crypto prices every **8 seconds**
   - You'll see a countdown timer in the footer showing seconds until next refresh
   - A spinning indicator appears in the bottom-right corner
   - When the failure toggle is ON, the next automatic refresh will trigger the network failure

3. **Observe the Failure**
   - A red crash banner will animate from the top
   - The crypto cards will be replaced with an error state
   - Detailed logs will appear in the browser console (F12 → Console tab)
   - The auto-refresh continues, so you'll see the failure repeatedly every 8 seconds

**Failure Behavior:**
- When toggled ON, the app randomly simulates one of two network failures on each refresh:
  - **Timeout (50% chance)**: Request takes 8000ms, exceeding the 5000ms client timeout
  - **503 Error (50% chance)**: Server returns HTTP 503 Service Unavailable
- The simulation is **fully automated** - no manual button clicking required

---

### 📋 Expected Log Examples

#### Success Case (Failure Toggle OFF)
```json
{
  "timestamp": "2025-11-18T14:23:45.123Z",
  "correlationId": "req_k3j8h2n9s",
  "url": "https://api.cryptoview.io/v1/prices",
  "method": "GET",
  "latencyMs": 824,
  "statusOrReason": "200",
  "statusCode": 200,
  "message": "SUCCESS"
}
```

#### Timeout Failure (Failure Toggle ON)
```json
{
  "timestamp": "2025-11-18T14:25:12.456Z",
  "correlationId": "req_m9p2q7r4t",
  "url": "https://api.cryptoview.io/v1/prices",
  "method": "GET",
  "latencyMs": 8143,
  "statusOrReason": "TIMEOUT",
  "errorCode": "NET_TIMEOUT",
  "clientTimeout": 5000,
  "message": "Request exceeded client timeout threshold"
}
```

#### 503 Service Unavailable Failure (Failure Toggle ON)
```json
{
  "timestamp": "2025-11-18T14:27:33.789Z",
  "correlationId": "req_x1v5w8y2z",
  "url": "https://api.cryptoview.io/v1/prices",
  "method": "GET",
  "latencyMs": 2031,
  "statusOrReason": "503",
  "errorCode": "NET_503",
  "message": "Service Unavailable - Upstream server temporarily overloaded"
}
```

---

### 🎨 Failure Type Chosen

**Option D — Network Failure (simulated)**

**Implementation Details:**
- **App Type:** Cryptocurrency price dashboard
- **Happy Path:** Displays 4 crypto cards with prices, changes, volume, and market cap
- **Failure Injection:** When toggle is ON, randomly injects either:
  1. **Timeout**: Simulates 8000ms delay (exceeds 5000ms timeout)
  2. **503 Error**: Simulates service unavailable response
- **Crash Banner:** Animated error notification with specific failure message
- **Structured Logs:** JSON format with timestamp, correlation ID, URL, method, latency, status/reason, error code

---

### 📊 Log Fields Specification

All logs include:
- `timestamp`: ISO 8601 format timestamp
- `correlationId`: Unique request identifier (format: `req_[random]`)
- `url`: API endpoint being called
- `method`: HTTP method (GET)
- `latencyMs`: Request duration in milliseconds
- `statusOrReason`: HTTP status code or error reason
- `errorCode`: Specific error identifier (NET_TIMEOUT, NET_503)
- `message`: Human-readable error description

Additional fields for timeout:
- `clientTimeout`: Maximum allowed request time (5000ms)

---

### 🎨 Design Features (2025 Standards)

- **Glassmorphism UI**: Frosted glass effect with backdrop blur
- **Gradient Accents**: Modern purple/pink gradient scheme
- **Automated Refresh System**: 8-second intervals with countdown timer
- **Real-time Indicators**: Spinning refresh indicator in bottom-right corner
- **Micro-animations**: 
  - Card hover effects with lift animation
  - Twinkling star background
  - Smooth toggle transitions
  - Shake animation on error banner
  - Shimmer loading skeleton
  - Continuous spinner animation
- **Responsive Grid**: Auto-fit layout for all screen sizes
- **Typography**: Clean, modern font hierarchy
- **Color Psychology**: Purple for trust (crypto), red for errors
- **Accessibility**: High contrast, readable fonts, clear interactive states

---

### 🔍 Testing Checklist

- [x] Happy path works without toggle enabled
- [x] Failure toggle deterministically injects faults
- [x] Crash banner appears with correct messages
- [x] Structured logs printed to console
- [x] Both failure types (timeout & 503) work correctly
- [x] UI is responsive and animated
- [x] README includes all required information

---

### 🛠️ Technical Stack

- **Pure HTML5/CSS3/JavaScript** (no frameworks)
- **No external dependencies**
- **Modern CSS features**: Grid, Flexbox, Custom Properties, Backdrop Filter
- **ES6+ JavaScript**: Async/await, Template Literals, Arrow Functions

---

### 📝 Notes

- The correlation ID is generated for each request to enable distributed tracing simulation
- Logs are always printed regardless of success/failure for observability
- **Prices automatically refresh every 8 seconds** - no manual intervention needed
- The countdown timer shows seconds until the next automatic refresh
- The starry background creates a premium feel appropriate for a crypto dashboard
- All animations use CSS for performance (GPU-accelerated)
- The failure type (timeout vs 503) is randomized to simulate real-world unpredictability
- When failure mode is ON, you'll see errors continuously every 8 seconds

---

### 👨‍💻 Author

Created as part of the "Simulate Real-World Failures in a Tiny Web App" assignment.

**Failure Type:** Option D - Network Failure  
**Date:** November 2025
