from flask import Flask, request, jsonify
import sqlite3
from flask_cors import CORS

app = Flask(__name__)
CORS(app)

DATABASE = "skillhub.db"

# Connect database
def connect_db():
    return sqlite3.connect(DATABASE)

# Initialize DB
def init_db():
    conn = connect_db()
    with open("database.sql") as f:
        conn.executescript(f.read())
    conn.commit()
    conn.close()

init_db()

# Login API
@app.route("/login", methods=["POST"])
def login():
    data = request.json
    if data["username"] == "admin" and data["password"] == "admin":
        return jsonify({"success": True})
    return jsonify({"success": False})

# Get courses
@app.route("/courses", methods=["GET"])
def get_courses():
    conn = connect_db()
    cursor = conn.cursor()
    cursor.execute("SELECT name, description FROM courses")
    courses = cursor.fetchall()
    conn.close()
    return jsonify(courses)

if __name__ == "__main__":
    app.run(debug=True)
