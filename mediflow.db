"""
MediFlow Backend — Flask + SQLite
===================================
Run: python app.py
API base: http://localhost:5000/api
"""

import os, json, pickle, sqlite3, hashlib, uuid
from datetime import datetime
from functools import wraps
import flask
from flask import Flask, request, jsonify, g

BASE_DIR   = os.path.dirname(os.path.abspath(__file__))
ML_DIR     = os.path.join(BASE_DIR, "..", "ml", "models")
DB_PATH    = os.path.join(BASE_DIR, "mediflow.db")

app = Flask(__name__)
app.config["SECRET_KEY"] = "mediflow-secret-2024"

# ── Load ML Models ─────────────────────────────────────────────────────────────
print("Loading ML models...")
with open(os.path.join(ML_DIR, "vectorizer.pkl"),      "rb") as f: VECTORIZER  = pickle.load(f)
with open(os.path.join(ML_DIR, "specialty_model.pkl"), "rb") as f: SPEC_MODEL  = pickle.load(f)
with open(os.path.join(ML_DIR, "disease_model.pkl"),   "rb") as f: DIS_MODEL   = pickle.load(f)
with open(os.path.join(ML_DIR, "label_encoders.pkl"),  "rb") as f: ENCODERS    = pickle.load(f)
with open(os.path.join(ML_DIR, "model_metadata.json"), "r")  as f: META        = json.load(f)
print("✓ Models loaded")

SEVERITY_MAP = META["severity_map"]

# ── Helpers ────────────────────────────────────────────────────────────────────
def hash_pw(pw): return hashlib.sha256(pw.encode()).hexdigest()

def get_db():
    if "db" not in g:
        g.db = sqlite3.connect(DB_PATH)
        g.db.row_factory = sqlite3.Row
        g.db.execute("PRAGMA journal_mode=WAL")
    return g.db

@app.teardown_appcontext
def close_db(e=None):
    db = g.pop("db", None)
    if db: db.close()

def cors(resp):
    resp.headers["Access-Control-Allow-Origin"]  = "*"
    resp.headers["Access-Control-Allow-Headers"] = "Content-Type, Authorization"
    resp.headers["Access-Control-Allow-Methods"] = "GET,POST,PUT,DELETE,OPTIONS"
    return resp

@app.after_request
def after(resp): return cors(resp)

@app.before_request
def options_handler():
    if request.method == "OPTIONS":
        return cors(jsonify({}))

def ok(data={}, msg="success", code=200):
    return jsonify({"status": "ok", "message": msg, "data": data}), code

def err(msg, code=400):
    return jsonify({"status": "error", "message": msg}), code

def auth_required(roles=None):
    def decorator(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            token = request.headers.get("Authorization", "").replace("Bearer ", "")
            db = get_db()
            sess = db.execute("SELECT * FROM sessions WHERE token=?", (token,)).fetchone()
            if not sess:
                return err("Unauthorized", 401)
            if roles and sess["role"] not in roles:
                return err("Forbidden", 403)
            request.user = dict(sess)
            return fn(*args, **kwargs)
        return wrapper
    return decorator

# ── DB Init ────────────────────────────────────────────────────────────────────
def init_db():
    db = sqlite3.connect(DB_PATH)
    db.executescript("""
    CREATE TABLE IF NOT EXISTS patients (
        id          TEXT PRIMARY KEY,
        name        TEXT NOT NULL,
        age         INTEGER,
        gender      TEXT,
        phone       TEXT UNIQUE,
        email       TEXT,
        blood_group TEXT,
        history     TEXT DEFAULT 'None',
        password    TEXT NOT NULL,
        created_at  TEXT DEFAULT (datetime('now'))
    );

    CREATE TABLE IF NOT EXISTS doctors (
        id          TEXT PRIMARY KEY,
        name        TEXT NOT NULL,
        specialty   TEXT NOT NULL,
        phone       TEXT UNIQUE,
        email       TEXT,
        experience  TEXT,
        available   INTEGER DEFAULT 1,
        password    TEXT NOT NULL,
        created_at  TEXT DEFAULT (datetime('now'))
    );

    CREATE TABLE IF NOT EXISTS sessions (
        token       TEXT PRIMARY KEY,
        user_id     TEXT NOT NULL,
        role        TEXT NOT NULL,
        name        TEXT,
        created_at  TEXT DEFAULT (datetime('now'))
    );

    CREATE TABLE IF NOT EXISTS triages (
        id          TEXT PRIMARY KEY,
        patient_id  TEXT NOT NULL,
        symptoms    TEXT NOT NULL,
        disease     TEXT,
        specialty   TEXT,
        severity    INTEGER DEFAULT 3,
        priority_score REAL DEFAULT 0,
        chat_log    TEXT DEFAULT '[]',
        status      TEXT DEFAULT 'Waiting',
        created_at  TEXT DEFAULT (datetime('now')),
        FOREIGN KEY(patient_id) REFERENCES patients(id)
    );

    CREATE TABLE IF NOT EXISTS assignments (
        id          TEXT PRIMARY KEY,
        triage_id   TEXT NOT NULL,
        patient_id  TEXT NOT NULL,
        doctor_id   TEXT NOT NULL,
        assigned_at TEXT DEFAULT (datetime('now')),
        status      TEXT DEFAULT 'Waiting',
        notes       TEXT,
        FOREIGN KEY(triage_id)  REFERENCES triages(id),
        FOREIGN KEY(patient_id) REFERENCES patients(id),
        FOREIGN KEY(doctor_id)  REFERENCES doctors(id)
    );
    """)

    # Seed demo data
    c = db.cursor()
    if not c.execute("SELECT 1 FROM patients WHERE id='P001'").fetchone():
        c.execute("INSERT INTO patients VALUES (?,?,?,?,?,?,?,?,?,datetime('now'))",
                  ("P001","Anita Sharma",34,"Female","9876543210","anita@email.com","B+","Hypertension",hash_pw("pass123")))
        c.execute("INSERT INTO patients VALUES (?,?,?,?,?,?,?,?,?,datetime('now'))",
                  ("P002","Ravi Kumar",58,"Male","9123456789","ravi@email.com","O+","Diabetes",hash_pw("pass123")))

    if not c.execute("SELECT 1 FROM doctors WHERE id='D001'").fetchone():
        doctors = [
            ("D001","Dr. Meera Nair","Cardiologist","9001000001","meera@hospital.com","12 years",1,hash_pw("doc123")),
            ("D002","Dr. Suresh Iyer","Neurologist","9001000002","suresh@hospital.com","8 years",1,hash_pw("doc123")),
            ("D003","Dr. Priya Menon","Gastroenterologist","9001000003","priya@hospital.com","5 years",1,hash_pw("doc123")),
            ("D004","Dr. Arjun Das","Orthopedic Surgeon","9001000004","arjun@hospital.com","15 years",0,hash_pw("doc123")),
            ("D005","Dr. Kavya Reddy","Pulmonologist","9001000005","kavya@hospital.com","7 years",1,hash_pw("doc123")),
        ]
        for d in doctors:
            c.execute("INSERT INTO doctors VALUES (?,?,?,?,?,?,?,?,datetime('now'))", d)

    db.commit()
    db.close()
    print("✓ Database initialized")

# ── ML Predict ─────────────────────────────────────────────────────────────────
def predict_triage(symptoms_text):
    text = symptoms_text.lower().strip()
    vec  = VECTORIZER.transform([text])

    spec_enc = SPEC_MODEL.predict(vec)[0]
    spec     = ENCODERS["specialty"].inverse_transform([spec_enc])[0]
    spec_prob = round(float(SPEC_MODEL.predict_proba(vec).max()) * 100, 1)

    dis_enc  = DIS_MODEL.predict(vec)[0]
    disease  = ENCODERS["disease"].inverse_transform([dis_enc])[0]
    dis_prob = round(float(DIS_MODEL.predict_proba(vec).max()) * 100, 1)

    severity = SEVERITY_MAP.get(disease, 4)

    # top-3 specialty alternatives
    spec_probs = SPEC_MODEL.predict_proba(vec)[0]
    top3_idx   = spec_probs.argsort()[-3:][::-1]
    alternatives = [{"specialty": ENCODERS["specialty"].inverse_transform([i])[0],
                     "confidence": round(float(spec_probs[i])*100, 1)} for i in top3_idx]

    return {
        "specialty":     spec,
        "specialty_conf": spec_prob,
        "disease":       disease,
        "disease_conf":  dis_prob,
        "severity":      severity,
        "severity_label": "Critical" if severity>=8 else "High" if severity>=6 else "Moderate" if severity>=4 else "Mild",
        "alternatives":  alternatives,
    }

def compute_priority(severity, wait_minutes=0):
    return round(severity * 10 + min(wait_minutes * 0.5, 20), 2)

def next_id(prefix, table, id_col):
    db = get_db()
    rows = db.execute(f"SELECT {id_col} FROM {table} WHERE {id_col} LIKE '{prefix}%'").fetchall()
    nums = [int(r[0][len(prefix):]) for r in rows if r[0][len(prefix):].isdigit()]
    nxt  = max(nums) + 1 if nums else 1
    return f"{prefix}{str(nxt).zfill(3)}"

# ═══════════════════════════════════════════════════════════════════════════════
# AUTH ROUTES
# ═══════════════════════════════════════════════════════════════════════════════

@app.route("/api/auth/login", methods=["POST"])
def login():
    d    = request.json or {}
    role = d.get("role","").strip()
    pw   = d.get("password","").strip()
    if not role or not pw: return err("Missing fields")

    db = get_db()

    # ── Admin: username + password ─────────────────────────────────────────────
    if role == "admin":
        uid = d.get("id","").strip()
        if uid == "admin" and pw == "admin123":
            token = str(uuid.uuid4())
            db.execute("INSERT OR REPLACE INTO sessions VALUES (?,?,?,?,datetime('now'))",
                       (token, "ADMIN", "admin", "Administrator"))
            db.commit()
            return ok({"token": token, "name": "Administrator", "role": "admin"})
        return err("Invalid admin credentials")

    # ── Patient: phone number + password ──────────────────────────────────────
    if role == "patient":
        phone = d.get("phone","").strip()
        if not phone: return err("Please enter your registered phone number")
        user = db.execute(
            "SELECT * FROM patients WHERE phone=? AND password=?",
            (phone, hash_pw(pw))).fetchone()
        if not user: return err("No account found with that phone number and password")
        token = str(uuid.uuid4())
        db.execute("INSERT OR REPLACE INTO sessions VALUES (?,?,?,?,datetime('now'))",
                   (token, user["id"], "patient", user["name"]))
        db.commit()
        row = dict(user); row.pop("password", None)
        return ok({"token": token, "role": "patient", **row})

    # ── Doctor: Doctor ID + password ───────────────────────────────────────────
    if role == "doctor":
        uid = d.get("id","").strip()
        if not uid: return err("Please enter your Doctor ID")
        user = db.execute(
            "SELECT * FROM doctors WHERE id=? AND password=?",
            (uid, hash_pw(pw))).fetchone()
        if not user: return err("Invalid Doctor ID or password")
        token = str(uuid.uuid4())
        db.execute("INSERT OR REPLACE INTO sessions VALUES (?,?,?,?,datetime('now'))",
                   (token, user["id"], "doctor", user["name"]))
        db.commit()
        row = dict(user); row.pop("password", None)
        return ok({"token": token, "role": "doctor", **row})

    return err("Invalid role")

@app.route("/api/auth/logout", methods=["POST"])
@auth_required()
def logout():
    db = get_db()
    db.execute("DELETE FROM sessions WHERE token=?",
               (request.headers.get("Authorization","").replace("Bearer ",""),))
    db.commit()
    return ok(msg="Logged out")

# ═══════════════════════════════════════════════════════════════════════════════
# PATIENT ROUTES
# ═══════════════════════════════════════════════════════════════════════════════

import re as _re

def validate_phone(v):  return bool(_re.match(r'^[6-9]\d{9}$', str(v).strip()))
def validate_email(v):  return not v or bool(_re.match(r'^[^\s@]+@[^\s@]+\.[^\s@]+$', str(v).strip()))
def validate_password(v): return len(str(v)) >= 8 and bool(_re.search(r'[A-Za-z]', v)) and bool(_re.search(r'\d', v))
def validate_age(v):
    try: return 1 <= int(v) <= 120
    except: return False

@app.route("/api/patients/register", methods=["POST"])
def register_patient():
    d = request.json or {}
    required = ["name","age","gender","phone","password"]
    if not all(d.get(k) for k in required): return err("Missing required fields")
    if not validate_phone(d["phone"]):    return err("Invalid phone: must be 10-digit Indian mobile starting with 6-9")
    if not validate_email(d.get("email","")): return err("Invalid email address format")
    if not validate_password(d["password"]):  return err("Password must be at least 8 characters with a letter and number")
    if not validate_age(d["age"]):        return err("Age must be between 1 and 120")
    db = get_db()
    if db.execute("SELECT 1 FROM patients WHERE phone=?", (d["phone"].strip(),)).fetchone():
        return err("Phone number already registered")
    if d.get("email") and db.execute("SELECT 1 FROM patients WHERE email=?", (d["email"].strip(),)).fetchone():
        return err("Email address already registered")
    pid = next_id("P", "patients", "id")
    db.execute("INSERT INTO patients(id,name,age,gender,phone,email,blood_group,history,password) VALUES(?,?,?,?,?,?,?,?,?)",
               (pid, d["name"].strip(), int(d["age"]), d["gender"],
                d["phone"].strip(), d.get("email","").strip(),
                d.get("blood_group","Unknown").strip(),
                d.get("history","None").strip(), hash_pw(d["password"])))
    db.commit()
    return ok({"patient_id": pid}, f"Registration successful! Your Patient ID is {pid}", 201)

@app.route("/api/patients/me", methods=["GET"])
@auth_required(["patient"])
def get_patient_me():
    db = get_db()
    p  = db.execute("SELECT * FROM patients WHERE id=?", (request.user["user_id"],)).fetchone()
    if not p: return err("Not found", 404)
    row = dict(p); row.pop("password", None)

    # active triage
    triage = db.execute(
        "SELECT * FROM triages WHERE patient_id=? ORDER BY created_at DESC LIMIT 1",
        (request.user["user_id"],)).fetchone()
    assignment = None
    if triage:
        a = db.execute("SELECT a.*, d.name as doc_name, d.specialty FROM assignments a JOIN doctors d ON a.doctor_id=d.id WHERE a.triage_id=?",
                       (triage["id"],)).fetchone()
        if a: assignment = dict(a)

    return ok({"patient": row, "triage": dict(triage) if triage else None, "assignment": assignment})

@app.route("/api/patients", methods=["GET"])
@auth_required(["admin"])
def list_patients():
    db = get_db()
    rows = db.execute("SELECT id,name,age,gender,phone,email,blood_group,history,created_at FROM patients ORDER BY created_at DESC").fetchall()
    return ok({"patients": [dict(r) for r in rows]})

# ═══════════════════════════════════════════════════════════════════════════════
# DOCTOR ROUTES
# ═══════════════════════════════════════════════════════════════════════════════

@app.route("/api/doctors/register", methods=["POST"])
def register_doctor():
    d = request.json or {}
    required = ["name","specialty","phone","password"]
    if not all(d.get(k) for k in required): return err("Missing required fields")
    if not validate_phone(d["phone"]):        return err("Invalid phone: must be 10-digit Indian mobile starting with 6-9")
    if not validate_email(d.get("email","")): return err("Invalid email address format")
    if not validate_password(d["password"]):  return err("Password must be at least 8 characters with a letter and number")
    db = get_db()
    if db.execute("SELECT 1 FROM doctors WHERE phone=?", (d["phone"].strip(),)).fetchone():
        return err("Phone number already registered")
    if d.get("email") and db.execute("SELECT 1 FROM doctors WHERE email=?", (d["email"].strip(),)).fetchone():
        return err("Email address already registered")
    did = next_id("D", "doctors", "id")
    db.execute("INSERT INTO doctors(id,name,specialty,phone,email,experience,available,password) VALUES(?,?,?,?,?,?,?,?)",
               (did, d["name"].strip(), d["specialty"], d["phone"].strip(),
                d.get("email","").strip(), d.get("experience","N/A"), 1, hash_pw(d["password"])))
    db.commit()
    return ok({"doctor_id": did}, f"Registration successful! Your Doctor ID is {did}", 201)

@app.route("/api/doctors", methods=["GET"])
@auth_required(["admin","patient"])
def list_doctors():
    db = get_db()
    rows = db.execute("SELECT id,name,specialty,phone,email,experience,available,created_at FROM doctors ORDER BY name").fetchall()
    return ok({"doctors": [dict(r) for r in rows]})

@app.route("/api/doctors/me/queue", methods=["GET"])
@auth_required(["doctor"])
def doctor_queue():
    db  = get_db()
    did = request.user["user_id"]
    rows = db.execute("""
        SELECT a.id as assign_id, a.status, a.assigned_at,
               t.id as triage_id, t.symptoms, t.disease, t.specialty,
               t.severity, t.priority_score, t.created_at as triage_time,
               p.id as patient_id, p.name, p.age, p.gender, p.blood_group, p.history
        FROM assignments a
        JOIN triages t ON a.triage_id = t.id
        JOIN patients p ON a.patient_id = p.id
        WHERE a.doctor_id = ?
        ORDER BY t.priority_score DESC
    """, (did,)).fetchall()
    return ok({"queue": [dict(r) for r in rows]})

@app.route("/api/doctors/me", methods=["GET"])
@auth_required(["doctor"])
def doctor_me():
    db = get_db()
    d  = db.execute("SELECT id,name,specialty,phone,email,experience,available FROM doctors WHERE id=?",
                    (request.user["user_id"],)).fetchone()
    return ok({"doctor": dict(d) if d else {}})

@app.route("/api/doctors/<did>/availability", methods=["PUT"])
@auth_required(["doctor","admin"])
def toggle_availability(did):
    d = request.json or {}
    db = get_db()
    db.execute("UPDATE doctors SET available=? WHERE id=?", (1 if d.get("available") else 0, did))
    db.commit()
    return ok(msg="Updated")

# ═══════════════════════════════════════════════════════════════════════════════
# TRIAGE ROUTES
# ═══════════════════════════════════════════════════════════════════════════════

@app.route("/api/triage/predict", methods=["POST"])
@auth_required(["patient"])
def triage_predict():
    d = request.json or {}
    symptoms = d.get("symptoms","").strip()
    if not symptoms: return err("Symptoms required")
    result = predict_triage(symptoms)
    return ok(result)

@app.route("/api/triage/submit", methods=["POST"])
@auth_required(["patient"])
def triage_submit():
    d        = request.json or {}
    symptoms = d.get("symptoms","").strip()
    chat_log = d.get("chat_log", [])
    if not symptoms: return err("Symptoms required")

    db         = get_db()
    patient_id = request.user["user_id"]
    result     = predict_triage(symptoms)

    # compute wait time based on existing queue
    waiting = db.execute(
        "SELECT COUNT(*) as c FROM assignments a JOIN triages t ON a.triage_id=t.id WHERE t.specialty=? AND a.status='Waiting'",
        (result["specialty"],)).fetchone()["c"]
    wait_minutes   = waiting * 15
    priority_score = compute_priority(result["severity"], wait_minutes)

    tid = str(uuid.uuid4())[:8].upper()
    db.execute(
        "INSERT INTO triages(id,patient_id,symptoms,disease,specialty,severity,priority_score,chat_log,status) VALUES(?,?,?,?,?,?,?,?,?)",
        (tid, patient_id, symptoms, result["disease"], result["specialty"],
         result["severity"], priority_score, json.dumps(chat_log),
         "Immediate" if result["severity"] >= 8 else "Waiting"))

    # assign best available doctor in that specialty
    doc = db.execute(
        "SELECT * FROM doctors WHERE specialty=? AND available=1 ORDER BY id LIMIT 1",
        (result["specialty"],)).fetchone()
    if not doc:
        doc = db.execute("SELECT * FROM doctors WHERE available=1 ORDER BY id LIMIT 1").fetchone()
    if not doc:
        doc = db.execute("SELECT * FROM doctors ORDER BY id LIMIT 1").fetchone()

    aid = str(uuid.uuid4())[:8].upper()
    db.execute(
        "INSERT INTO assignments(id,triage_id,patient_id,doctor_id,status) VALUES(?,?,?,?,?)",
        (aid, tid, patient_id, doc["id"], "Immediate" if result["severity"]>=8 else "Waiting"))

    db.commit()
    return ok({
        **result,
        "triage_id":       tid,
        "assignment_id":   aid,
        "priority_score":  priority_score,
        "estimated_wait":  wait_minutes,
        "assigned_doctor": {"id": doc["id"], "name": doc["name"],
                            "specialty": doc["specialty"], "experience": doc["experience"]},
    }, "Triage complete", 201)

# ═══════════════════════════════════════════════════════════════════════════════
# ADMIN ROUTES
# ═══════════════════════════════════════════════════════════════════════════════

@app.route("/api/admin/stats", methods=["GET"])
@auth_required(["admin"])
def admin_stats():
    db = get_db()
    stats = {
        "total_patients":   db.execute("SELECT COUNT(*) FROM patients").fetchone()[0],
        "total_doctors":    db.execute("SELECT COUNT(*) FROM doctors").fetchone()[0],
        "total_triages":    db.execute("SELECT COUNT(*) FROM triages").fetchone()[0],
        "active_cases":     db.execute("SELECT COUNT(*) FROM assignments WHERE status!='Completed'").fetchone()[0],
        "critical_cases":   db.execute("SELECT COUNT(*) FROM triages WHERE severity>=8").fetchone()[0],
        "available_doctors":db.execute("SELECT COUNT(*) FROM doctors WHERE available=1").fetchone()[0],
        "model_accuracy":   META["specialty_accuracy"],
    }
    return ok(stats)

@app.route("/api/admin/assignments", methods=["GET"])
@auth_required(["admin"])
def admin_assignments():
    db = get_db()
    rows = db.execute("""
        SELECT a.id, a.status, a.assigned_at,
               p.id as patient_id, p.name as patient_name, p.age, p.gender,
               d.id as doctor_id, d.name as doctor_name, d.specialty,
               t.symptoms, t.disease, t.severity, t.priority_score
        FROM assignments a
        JOIN patients p ON a.patient_id=p.id
        JOIN doctors  d ON a.doctor_id =d.id
        JOIN triages  t ON a.triage_id =t.id
        ORDER BY t.priority_score DESC
    """).fetchall()
    return ok({"assignments": [dict(r) for r in rows]})

@app.route("/api/admin/assignments/<aid>/status", methods=["PUT"])
@auth_required(["admin","doctor"])
def update_assignment(aid):
    d = request.json or {}
    db = get_db()
    db.execute("UPDATE assignments SET status=?, notes=? WHERE id=?",
               (d.get("status","Waiting"), d.get("notes",""), aid))
    db.commit()
    return ok(msg="Updated")

@app.route("/api/model/info", methods=["GET"])
def model_info():
    return ok({"specialties": META["specialties"], "diseases": META["diseases"],
               "accuracy": META["specialty_accuracy"]})

# ═══════════════════════════════════════════════════════════════════════════════

if __name__ == "__main__":
    init_db()
    print("🚀 MediFlow API running at http://localhost:5000")
    app.run(debug=True, port=5000)
