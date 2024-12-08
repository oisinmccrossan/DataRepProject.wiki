# Installation Guide

Follow these steps to set up the MERN application:

## Prerequisites
- Node.js (LTS version)
- MongoDB Atlas account
- Git

## Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/oisinmccrossan/DataRepProject
   cd (https://github.com/oisinmccrossan/DataRepProject)

2. Install Dependencies
npm install
cd client
npm install

3. Configure the database:
Create a MongoDB cluster on Atlas.
Add your connection string to .env in the root directory:
MONGO_URI=<your-connection-string>

4. Start the server and client
npm start
cd client
npm start