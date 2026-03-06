# ⚕️ MediFlow — Smart Patient Inflow & Triage System

A full-stack hospital triage system with ML-powered symptom analysis, built with:
- **ML**: scikit-learn (TF-IDF + Random Forest) trained on 20,000 patient records
- **Backend**: Flask REST API + SQLite database
- **Frontend**: Pure HTML, CSS, JavaScript (no frameworks)

---

## 📁 Project Structure

```
mediflow/
├── ml/
│   ├── medical_symptoms_disease_specialty.csv   ← Your dataset
│   ├── train_model.py                           ← Training script
│   └── models/                                  ← Generated after training
│       ├── vectorizer.pkl
│       ├── specialty_model.pkl
│       ├── disease_model.pkl
│       ├── label_encoders.pkl
│       └── model_metadata.json
├── backend/
│   ├── app.py                                   ← Flask API
│   └── mediflow.db                              ← SQLite (auto-created)
├── frontend/
│   ├── index.html                               ← Main entry point
│   ├── css/
│   │   └── style.css
│   └── js/
│       ├── api.js                               ← API client + utilities
│       └── app.js                               ← All UI logic
└── requirements.txt
```

---

## 🚀 Setup Instructions

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Train the ML Model
```bash
cd ml
python train_model.py
```
This will:
- Load your 20,000-row CSV dataset
- Fit a TF-IDF vectorizer (ngram 1-3, 5000 features)
- Train Random Forest for **specialty prediction** (~96% accuracy)
- Train Random Forest for **disease prediction** (~95% accuracy)
- Save all `.pkl` files to `ml/models/`

### 3. Start the Backend
```bash
cd backend
python app.py
```
API runs at: `http://localhost:5000`

### 4. Open the Frontend
Open `frontend/index.html` in your browser.  
Or serve with any static server:
```bash
cd frontend
python -m http.server 8080
# Open http://localhost:8080
```

---

## 🔐 Demo Credentials

| Role    | ID      | Password  |
|---------|---------|-----------|
| Patient | P001    | pass123   |
| Doctor  | D001    | doc123    |
| Admin   | admin   | admin123  |

---

## 🤖 ML Model Details

| Property       | Value                        |
|----------------|------------------------------|
| Dataset        | 20,000 records               |
| Diseases       | 57                           |
| Specialties    | 20                           |
| Algorithm      | Random Forest (200 trees)    |
| Vectorizer     | TF-IDF (ngram 1-3)           |
| Specialty Acc  | ~95.88%                      |
| Disease Acc    | ~95.05%                      |

### Priority Scoring Formula
```
priority_score = severity × 10 + min(wait_time × 0.5, 20)
```
- Ensures critical patients are seen first
- Gradually boosts score for long-waiting mild cases (starvation prevention)

---

## 🌐 API Endpoints

### Auth
| Method | Endpoint              | Description            |
|--------|-----------------------|------------------------|
| POST   | /api/auth/login       | Login (all roles)      |
| POST   | /api/auth/logout      | Logout                 |

### Patients
| Method | Endpoint                | Description           |
|--------|-------------------------|-----------------------|
| POST   | /api/patients/register  | Register new patient  |
| GET    | /api/patients/me        | Get own profile+triage|
| GET    | /api/patients           | List all (admin only) |

### Doctors
| Method | Endpoint                   | Description          |
|--------|----------------------------|----------------------|
| POST   | /api/doctors/register      | Register new doctor  |
| GET    | /api/doctors/me            | Get own profile      |
| GET    | /api/doctors/me/queue      | Get patient queue    |
| GET    | /api/doctors               | List all             |

### Triage
| Method | Endpoint              | Description               |
|--------|-----------------------|---------------------------|
| POST   | /api/triage/predict   | Predict specialty (no save)|
| POST   | /api/triage/submit    | Submit + assign doctor    |

### Admin
| Method | Endpoint                            | Description          |
|--------|-------------------------------------|----------------------|
| GET    | /api/admin/stats                    | Dashboard stats      |
| GET    | /api/admin/assignments              | All assignments      |
| PUT    | /api/admin/assignments/:id/status   | Update status        |
