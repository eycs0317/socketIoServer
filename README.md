# Socket.io Deployment Test

Server-side code using **Node.js** to test deployments with a Socket.io connection.

### 🔗 Project Links

- **Frontend Repository:** [socketIoNext](https://github.com/eycs0317/socketIoNext)
- **Live Server:** [Render Deployment](https://socketioserver-t3d6.onrender.com)

---

### ⚠️ Configuration Note

Before deploying or running locally, ensure you update the **CORS origin** in `index.js` to match your frontend entry point.

```javascript
const io = new Server(server, {
  cors: {
    // Allow Next.js (port 3000) and your local IP
    origin: [
      "[https://main.d2z4mrmjwbw1fp.amplifyapp.com](https://main.d2z4mrmjwbw1fp.amplifyapp.com)",
      "http://localhost:3000",
    ],
    methods: ["GET", "POST"],
    credentials: true,
  },
});
```
