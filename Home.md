# CheckInCheckOut Wiki

Welcome to the **CheckInCheckOut** project wiki!  
This wiki provides in-depth documentation to help you install, use, and contribute to the project.

- [Installation](Installation)  
- [Usage](Usage)  
- [Architecture](Architecture)  
- [Contributing](Contributing)  
- [FAQ](FAQ)  
- [Roadmap](Roadmap)

Feel free to click **Edit** on any page to suggest improvements—wikis support real-time collaborative editing.

---

# Installation.md
# Installation

Follow these steps to get CheckInCheckOut running locally:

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
   Create a `.env` file with:

   ```
   MONGO_URI=<your-mongodb-connection-string>
   SESSION_SECRET=<your-secret-key>
   ```
4. **Run the server**

   ```bash
   node server.js
   ```
5. **Access the app**
   Open [http://localhost:3000/](http://localhost:3000) in your browser.

*See the [[FAQ](https://chatgpt.com/c/FAQ#Troubleshooting)](FAQ#Troubleshooting) for common setup issues.*

---

# Usage.md

# Usage

## Default Accounts

* `alice` / `password1`
* `bob` / `password2`
* `charlie` / `password3`

## Features

* **Check In**: Click **Check In** to log your start time.
* **Check Out**: Click **Check Out** to log your end time.
* **History**: View your attendance log on the **History** page.

## Example Workflow

1. Log in with a default account.
2. Click **Check In**; observe the confirmation message.
3. Click **Check Out** when you finish; verify the timestamp in your history.

---

# Architecture.md

# Architecture

CheckInCheckOut uses an **MVC** pattern:

```
/models      – MongoDB schemas (User, AttendanceRecord)  
/views       – EJS templates for rendering HTML  
/controllers – Express route handlers for login and check-in/out  
/public      – Static assets (CSS, client-side JS)  
server.js    – App entry point: Express and middleware setup  
```

* **Database**: MongoDB via Mongoose
* **Sessions**: `express-session` with `connect-mongo`
* **Templating**: EJS
* **Styling**: Bootstrap

*See the `/controllers` directory for routing logic.*

---

# Contributing.md

# Contributing

We welcome your contributions! Please follow these steps:

1. **Fork** the repo.
2. **Clone** your fork and create a branch:

   ```bash
   git checkout -b feature/YourFeature
   ```
3. **Implement** your changes, adhering to existing code style.
4. **Test** locally (`npm test` if available).
5. **Commit** with a clear message:

   ```bash
   git commit -m "Add feature X"
   ```
6. **Push** your branch and open a **Pull Request** on GitHub.

### Reporting Bugs

* Open an **Issue** with a descriptive title and reproduction steps.

### Code of Conduct

See [CODE\_OF\_CONDUCT.md]([CODE_OF_CONDUCT.md](https://chatgpt.com/c/CODE_OF_CONDUCT.md)) for community guidelines.

---

# FAQ.md

# FAQ

## Troubleshooting

**Q:** I get a `MongoNetworkError`.
**A:** Verify your `MONGO_URI` in `.env` and ensure MongoDB is accessible.

**Q:** Sessions not persisting?
**A:** Confirm `SESSION_SECRET` is set and `connect-mongo` is installed.

## Customization

**Q:** Can I integrate badge scanners?
**A:** Yes—write a script that listens to scanner input and POSTs to `/checkin`.

---

# Roadmap.md

# Roadmap

## Upcoming (v1.1)

* [ ] Admin dashboard for all users’ history
* [ ] CSV export of records
* [ ] Dockerfile for containerized deployment

## Future Ideas

* Geolocation-based check-in
* HR/payroll system integration
* Mobile-optimized UI

*Contributions toward these goals are welcome!*

```
```