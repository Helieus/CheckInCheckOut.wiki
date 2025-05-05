# FAQ

## Troubleshooting

**Q:** I get a `MongoNetworkError` at startup.
**A:** Ensure your MongoDB connection string is correctly configured in your application (e.g., in `server.js` or as an environment variable) and that your MongoDB server or Atlas cluster is running and reachable.

**Q:** Sessions aren’t persisting between requests.
**A:** Verify that your session secret is correctly set in the application configuration, that `connect-mongo` is installed, and that the session store (MongoDB) is accessible.

## Customization

**Q:** Can I integrate badge scanners for check-in?
**A:** Yes—write a client-side script or service that listens for scanner input and sends a POST request to the `/checkin` endpoint with the user’s ID. You can also modify the check-in controller to support devices like RFID or biometric scanners.

**Q:** How do I change the default user credentials?
**A:** Update the sample users in `/models/User.js` or seed new users via MongoDB directly. Then restart the server to use the new credentials.

**Q:** Can I deploy this app with Docker?
**A:** Yes—create a `Dockerfile` that sets up Node.js, copies your code, installs dependencies, and runs `node server.js`. Don’t forget to mount a volume for your `.env` file or set environment variables in your container orchestrator.

_If you have other questions, feel free to open a new issue or discussion!_