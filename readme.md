# Student Project Instructions (Weather.gov Version)

### **Phase 1: The "Two-Step" API Strategy**
Unlike other APIs, Weather.gov requires two steps to get a forecast. You must explain this logic to your code:
* **Step A (Points):** Send Latitude/Longitude to `https://api.weather.gov/points/{lat},{lon}`.
* **Step B (Forecast):** The API will respond with a "Forecast URL" inside the JSON data. You then fetch *that* specific URL to get the actual weather data.

> **Note:** For this project, you can use a hardcoded list of coordinates for major cities (e.g., NYC: 40.7128, -74.0060) or use the US Census Geocoder to find coordinates.

---

### **Phase 2: Project Setup**
1.  **File Structure:** Create a folder containing three files:
    * `index.html`
    * `style.css`
    * `script.js`
2.  **Link Bootstrap:** * Add the **Bootstrap CSS CDN** link in the `<head>` of your HTML.
    * Add the **Bootstrap JS Bundle** (Script tag) before the closing `</body>` tag.

---

### **Phase 3: Bootstrap Layout**
* **Navbar:** Include a navigation bar with your Travel Agency name and links.
* **Grid System:** Create a 2-column layout using Bootstrap’s grid (`row` and `col`). 
    * **Left Side:** Travel destination description and imagery.
    * **Right Side:** The Weather Card.
* **Components:** Use a **Bootstrap Card** to display the temperature, wind speed, and/or a short forecast description.

---

### **Phase 4: JavaScript Requirements**
* **User-Agent Header:** Weather.gov requires a `User-Agent` header in your fetch request. 
    * *Example:* `headers: { 'User-Agent': 'MyTravelApp/1.0' }`
* **Async/Await:** Use one function to fetch the metadata (Step A) and another to fetch the actual forecast (Step B).

---
---

# Updated Specification Outline (Grading Form)

### **1. Structure & Bootstrap (Max 20 pts)**
* **[ ] Responsive Layout:** Site uses `container`, `row`, and `col` to look good on all devices (5 pts).
* **[ ] Bootstrap Components:** Effectively uses a `card` for weather and a `navbar` (10 pts).
* **[ ] Styling:** Site has a clear "Travel Agency" theme with images, colors, and professional fonts (5 pts).

### **2. Weather.gov API Logic (Max 30 pts)**
* **[ ] Header Implementation:** Includes a custom `User-Agent` in the fetch headers as required by NWS (5 pts).
* **[ ] The Two-Step Fetch:** Successfully navigates the "Points" endpoint to find and fetch the "Forecast" URL (10 pts).
* **[ ] Dynamic Display:** Correctly extracts and displays the `temperature`, `shortForecast`, and `icon` from the JSON (10 pts).
* **[ ] Unit Conversion:** Ensures temperature is displayed correctly (NWS usually defaults to Fahrenheit) (5 pts).

### **3. Code Quality (Max 20 pts)**
* **[ ] Error Handling:** Site displays a message if the API fails or if coordinates are invalid (10 pts).
* **[ ] Organization:** JavaScript is modular with separate functions for fetching data vs. updating the UI (5 pts).
* **[ ] Comments:** Clearly explains why two API calls are needed for one result (5 pts).

**Total Score: ____ / 70**