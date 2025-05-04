# Architecture

**CheckInCheckOut** follows an MVC structure:

/models – Mongoose schemas (User, AttendanceRecord)
/views – EJS templates for rendering HTML
/controllers – Express route handlers for auth and check-in/out
/public – Static assets (CSS, client-side JS)
index.js – Application entry point (Express setup, middleware)


- **Database:** MongoDB via Mongoose  
- **Sessions:** Managed by `express-session` and `connect-mongo`  
- **Templating:** EJS for server-side rendering  
- **Styling:** Bootstrap CSS framework  

_Examine `/controllers` for detailed routing logic._
