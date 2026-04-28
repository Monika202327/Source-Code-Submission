# Source-Code-Submission
📁 Project Structure
village-data-platform/
│
├── backend/
│   ├── server.js
│   ├── db.js
│   ├── package.json
│   ├── routes/
│   │   ├── locationRoutes.js
│   ├── controllers/
│   │   ├── locationController.js
│
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│
├── data-processing/
│   ├── clean_data.py
│   ├── convert_to_json.py
│
├── database/
│   ├── schema.sql
│
├── .env
├── .gitignore
├── README.md
## 1. Backend Setup (Node.js)
backend/package.json
{
  "name": "location-api",
  "version": "1.0.0",
  "main": "server.js",
  "dependencies": {
    "express": "^4.18.2",
    "pg": "^8.11.0",
    "cors": "^2.8.5",
    "dotenv": "^16.0.0",
    "redis": "^4.6.0"
  }
}
backend/db.js
const { Pool } = require("pg");
require("dotenv").config();

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  ssl: { rejectUnauthorized: false },
});

module.exports = pool;
backend/server.js
const express = require("express");
const cors = require("cors");
const locationRoutes = require("./routes/locationRoutes");

const app = express();
app.use(cors());
app.use(express.json());

app.use("/api", locationRoutes);

app.listen(5000, () => console.log("Server running on port 5000"));
backend/routes/locationRoutes.js
const express = require("express");
const router = express.Router();
const controller = require("../controllers/locationController");

router.get("/states", controller.getStates);
router.get("/districts/:state", controller.getDistricts);
router.get("/subdistricts/:district", controller.getSubdistricts);
router.get("/areas/:subdistrict", controller.getAreas);
router.get("/search", controller.searchArea);

module.exports = router;
backend/controllers/locationController.js
const pool = require("../db");

## Get states
exports.getStates = async (req, res) => {
  const result = await pool.query("SELECT DISTINCT state_name FROM locations");
  res.json(result.rows);
};

## Get districts
exports.getDistricts = async (req, res) => {
  const result = await pool.query(
    "SELECT DISTINCT district_name FROM locations WHERE state_name=$1",
    [req.params.state]
  );
  res.json(result.rows);
};

## Get subdistricts
exports.getSubdistricts = async (req, res) => {
  const result = await pool.query(
    "SELECT DISTINCT subdistrict_name FROM locations WHERE district_name=$1",
    [req.params.district]
  );
  res.json(result.rows);
};


## Get areas
exports.getAreas = async (req, res) => {
  const result = await pool.query(
    "SELECT area_name FROM locations WHERE subdistrict_name=$1",
    [req.params.subdistrict]
  );
  res.json(result.rows);
};

## Search
exports.searchArea = async (req, res) => {
  const result = await pool.query(
    "SELECT area_name FROM locations WHERE area_name ILIKE $1 LIMIT 20",
    [`%${req.query.q}%`]
  );
  res.json(result.rows);
};
## 2. Frontend Setup (React + Vite)
frontend/package.json
{
  "name": "location-ui",
  "version": "1.0.0",
  "dependencies": {
    "axios": "^1.6.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  }
}
frontend/src/App.jsx
import { useEffect, useState } from "react";
import axios from "axios";

function App() {
  const [states, setStates] = useState([]);
  const [districts, setDistricts] = useState([]);

  useEffect(() => {
    axios.get("http://localhost:5000/api/states")
      .then(res => setStates(res.data));
  }, []);

  const loadDistricts = async (state) => {
    const res = await axios.get(`http://localhost:5000/api/districts/${state}`);
    setDistricts(res.data);
  };

  return (
    <div>
      <h2>Location Selector</h2>

      <select onChange={(e) => loadDistricts(e.target.value)}>
        <option>Select State</option>
        {states.map(s => <option key={s.state_name}>{s.state_name}</option>)}
      </select>

      <select>
        <option>Select District</option>
        {districts.map(d => <option key={d.district_name}>{d.district_name}</option>)}
      </select>
    </div>
  );
}

## 3. Data Processing (Python)
data-processing/clean_data.py
import pandas as pd
import re

df = pd.read_csv("raw_data.csv")

df.columns = [
    "state_code","state_name","district_code","district_name",
    "subdistrict_code","subdistrict_name","place_code","area_name"
]

df = df.apply(lambda col: col.astype(str).str.strip())
df["area_name"] = df["area_name"].apply(lambda x: re.sub(r"\(\d+\)", "", x))

df.drop_duplicates(inplace=True)

df.to_csv("clean_data.csv", index=False)
## 4. Database Schema
database/schema.sql
CREATE TABLE locations (
    id SERIAL PRIMARY KEY,
    state_name TEXT,
    district_name TEXT,
    subdistrict_name TEXT,
    area_name TEXT
);
## 5. .env File
DATABASE_URL=postgresql://postgres:password@localhost:5432/locationdb
##6. .gitignore
node_modules/
.env
__pycache__/
*.csv
