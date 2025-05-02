# Installation

Follow these steps to get **CheckInCheckOut** running locally:

1. **Clone the repository**  
   ```bash
   git clone https://github.com/Helieus/CheckInCheckOut.git
````

2. **Install dependencies**

   ```bash
   cd CheckInCheckOut
   npm install
   ```
3. **Configure environment**
   Create a `.env` file in the project root with:

   ```text
   MONGO_URI=<your-mongodb-connection-string>
   SESSION_SECRET=<your-secret-key>
   ```
4. **Run the server**

   ```bash
   node server.js
   ```
5. **Access the app**
   Open [http://localhost:3000](http://localhost:3000) in your browser.

*See the [FAQ](FAQ#Troubleshooting) page for common setup issues.*