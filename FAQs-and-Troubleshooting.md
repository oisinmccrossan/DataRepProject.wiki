# FAQs and Troubleshooting

## FAQs
**Q:** What if the app doesn't connect to the database?  
**A:** Verify your `MONGO_URI` in the `.env` file and ensure your IP is whitelisted in MongoDB Atlas.

**Q:** How do I reset the database?  
**A:** Clear the cluster data on MongoDB Atlas and re-run the app.

## Troubleshooting
- **Issue:** React app not starting.  
  **Solution:** Ensure Node.js is installed, and run `npm install` in the `client` folder.

- **Issue:** API requests fail.  
  **Solution:** Check if the server is running on port 4000.
