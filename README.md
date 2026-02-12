# Southern-
Controll app

southern/
│
├── app.py
├── requirements.txt
├── Procfile
└── runtime.txt
1️⃣ app.py
Copy code
Python
import os
import datetime
import jwt
from functools import wraps
from flask import Flask, request, jsonify
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

app = Flask(__name__)

# ===============================
# SECURITY CONFIGURATION
# ===============================

app.config["SECRET_KEY"] = os.environ.get("SECRET_KEY")

if not app.config["SECRET_KEY"]:
    raise RuntimeError("SECRET_KEY not set in environment variables")

limiter = Limiter(
    get_remote_address,
    app=app,
    default_limits=["200 per day", "50 per hour"]
)

# ===============================
# AUTH DECORATOR
# ===============================

def token_required(f):
    @wraps(f)
    def decorated(*args, **kwargs):
        token = request.headers.get("Authorization")

        if not token:
            return jsonify({"error": "Token missing"}), 401

        try:
            jwt.decode(token, app.config["SECRET_KEY"], algorithms=["HS256"])
        except jwt.ExpiredSignatureError:
            return jsonify({"error": "Token expired"}), 401
        except jwt.InvalidTokenError:
            return jsonify({"error": "Invalid token"}), 401

        return f(*args, **kwargs)

    return decorated


# ===============================
# LOGIN ROUTE
# ===============================

@app.route("/login", methods=["POST"])
@limiter.limit("5 per minute")
def login():
    data = request.get_json()

    if not data or data.get("password") != os.environ.get("APP_PASSWORD"):
        return jsonify({"error": "Unauthorized"}), 403

    token = jwt.encode(
        {
            "exp": datetime.datetime.utcnow() + datetime.timedelta(hours=2)
        },
        app.config["SECRET_KEY"],
        algorithm="HS256"
    )

    return jsonify({"token": token})


# ===============================
# COMMAND ROUTE
# ===============================

@app.route("/command", methods=["POST"])
@token_required
@limiter.limit("30 per minute")
def command():
    data = request.get_json()

    if not data or "command" not in data:
        return jsonify({"error": "No command received"}), 400

    voice_command = data["command"].lower().strip()

    # Whitelisted commands only (MAX SECURITY)
    allowed_commands = {
        "open camera": "OPEN_CAMERA",
        "open whatsapp": "OPEN_WHATSAPP",
        "check status": "SYSTEM_SECURE",
        "southern status": "ALL_SYSTEMS_OPERATIONAL"
    }

    response = allowed_commands.get(voice_command)

    if not response:
        return jsonify({"error": "Command not allowed"}), 403

    return jsonify({"response": response})


# ===============================
# HEALTH CHECK
# ===============================

@app.route("/")
def home():
    return jsonify({"app": "Southern", "status": "Running Securely"})


if __name__ == "__main__":
    app.run()
2️⃣ requirements.txt
Flask==3.0.0
gunicorn==21.2.0
PyJWT==2.8.0
flask-limiter==3.5.0
3️⃣ Procfile
web: gunicorn app:app
4️⃣ runtime.txt
python-3.11.6
