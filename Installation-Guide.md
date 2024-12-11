# Installation Guide

Follow these steps to set up and run KrisKindler on your local machine.

## Prerequisites
1. **Node.js** and **npm**: Ensure both are installed. Download them from [Node.js Official Website](https://nodejs.org).
2. **MongoDB Cloud Database**: Set up a cloud-hosted MongoDB database at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
3. A code editor, such as **Visual Studio Code**.

## Steps to Install
1. Clone the repository:
   ```bash
   git clone https://github.com/EricMurray-G00423903/KrisKindler.git

2. Install Dependencies
   ```bash
   cd kriskindler
   npm install
   cd ../server
   npm install

3. Create the .env File
   - Create the file within the ./server/ directory

4. Add the MongoDB URI Connection
   ```bash
   MONGO_URI=<your-mongodb-connection-string>
   PORT=4000    <Custom Port isn't necessary; Server uses port 4000 by default>

5. Running the App
   ```bash
   Frontend - Root> cd kriskindler
   npm start
   Backend - Root> cd server
   nodemon server.js