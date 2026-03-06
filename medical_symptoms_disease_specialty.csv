"""
MediFlow - ML Model Training Script
=====================================
Dataset : medical_symptoms_disease_specialty.csv
Models  : TF-IDF vectorizer → Random Forest (specialty + disease)
Outputs : models/vectorizer.pkl
          models/specialty_model.pkl
          models/disease_model.pkl
          models/label_encoders.pkl
          models/model_metadata.json
"""

import os, json, pickle, warnings
import pandas as pd
import numpy as np
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.preprocessing import LabelEncoder
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.metrics import classification_report, accuracy_score
from sklearn.pipeline import Pipeline

warnings.filterwarnings("ignore")

# ── Paths ──────────────────────────────────────────────────────────────────────
BASE_DIR   = os.path.dirname(os.path.abspath(__file__))
DATA_PATH  = os.path.join(BASE_DIR, "medical_symptoms_disease_specialty.csv")
MODEL_DIR  = os.path.join(BASE_DIR, "models")
os.makedirs(MODEL_DIR, exist_ok=True)

# ── Severity mapping per disease ───────────────────────────────────────────────
SEVERITY_MAP = {
    "Heart Failure": 9, "Stroke": 9, "Leukemia": 9, "Lung Cancer": 9,
    "Breast Cancer": 9, "HIV": 8, "Tuberculosis": 8, "Appendicitis": 8,
    "Meningitis": 8, "Epilepsy": 8, "Nephritis": 7, "Pneumonia": 7,
    "Hepatitis": 7, "Disc Herniation": 7, "Anemia": 7, "CKD": 7,
    "Diabetes Mellitus": 6, "Hypertension-related kidney disease": 6,
    "COPD": 6, "Asthma": 6, "Rheumatoid Arthritis": 6, "Lupus": 6,
    "Malaria": 6, "Kidney Stones": 6, "Gallstones": 6,
    "Hypothyroidism": 5, "PCOS": 5, "Endometriosis": 5,
    "Osteoarthritis": 5, "Gout": 5, "IBS": 5, "Hernia": 5,
    "Fibroids": 5, "Hemophilia": 5, "Angina": 5,
    "Arrhythmia": 5, "Prostate Enlargement": 4, "Migraine": 4,
    "Gastritis": 4, "Allergic Rhinitis": 4, "UTI": 4,
    "Fracture": 4, "Otitis Media": 4, "Tonsillitis": 4,
    "Sinusitis": 4, "Schizophrenia": 4, "Anxiety": 4, "Depression": 4,
    "Eczema": 3, "Psoriasis": 3, "Acne": 3, "Conjunctivitis": 3,
    "Food Allergy": 3, "Glaucoma": 3, "Cataract": 3,
    "Chickenpox": 3, "Measles": 3, "Bronchiolitis": 3,
}

def preprocess(text):
    """Lowercase, strip, normalize symptom text."""
    return str(text).lower().strip()

def load_data():
    print("📂 Loading dataset...")
    df = pd.read_csv(DATA_PATH)
    df.dropna(inplace=True)
    df["Symptoms"] = df["Symptoms"].apply(preprocess)
    df["Severity"] = df["Disease"].map(SEVERITY_MAP).fillna(4).astype(int)
    print(f"   ✓ {len(df)} records | {df['Disease'].nunique()} diseases | {df['Specialty Doctor'].nunique()} specialties")
    return df

def train_specialty_model(X_train, X_test, y_train, y_test, vectorizer):
    """Train Random Forest for specialty prediction."""
    print("\n🌲 Training Specialty Classifier (Random Forest)...")
    le = LabelEncoder()
    y_train_enc = le.fit_transform(y_train)
    y_test_enc  = le.transform(y_test)

    X_train_vec = vectorizer.transform(X_train)
    X_test_vec  = vectorizer.transform(X_test)

    clf = RandomForestClassifier(
        n_estimators=200,
        max_depth=None,
        min_samples_split=2,
        min_samples_leaf=1,
        n_jobs=-1,
        random_state=42
    )
    clf.fit(X_train_vec, y_train_enc)

    y_pred = clf.predict(X_test_vec)
    acc = accuracy_score(y_test_enc, y_pred)
    print(f"   ✓ Accuracy: {acc*100:.2f}%")
    print("\n   Classification Report (Specialty):")
    print(classification_report(y_test_enc, y_pred, target_names=le.classes_))
    return clf, le, acc

def train_disease_model(X_train, X_test, y_train, y_test, vectorizer):
    """Train Random Forest for disease prediction."""
    print("\n🏥 Training Disease Classifier (Random Forest)...")
    le = LabelEncoder()
    y_train_enc = le.fit_transform(y_train)
    y_test_enc  = le.transform(y_test)

    X_train_vec = vectorizer.transform(X_train)
    X_test_vec  = vectorizer.transform(X_test)

    clf = RandomForestClassifier(
        n_estimators=200,
        max_depth=None,
        min_samples_split=2,
        n_jobs=-1,
        random_state=42
    )
    clf.fit(X_train_vec, y_train_enc)

    y_pred = clf.predict(X_test_vec)
    acc = accuracy_score(y_test_enc, y_pred)
    print(f"   ✓ Accuracy: {acc*100:.2f}%")
    return clf, le, acc

def save_models(vectorizer, spec_clf, spec_le, dis_clf, dis_le, meta):
    print("\n💾 Saving models...")
    with open(os.path.join(MODEL_DIR, "vectorizer.pkl"), "wb") as f:
        pickle.dump(vectorizer, f)
    with open(os.path.join(MODEL_DIR, "specialty_model.pkl"), "wb") as f:
        pickle.dump(spec_clf, f)
    with open(os.path.join(MODEL_DIR, "disease_model.pkl"), "wb") as f:
        pickle.dump(dis_clf, f)
    with open(os.path.join(MODEL_DIR, "label_encoders.pkl"), "wb") as f:
        pickle.dump({"specialty": spec_le, "disease": dis_le}, f)
    with open(os.path.join(MODEL_DIR, "model_metadata.json"), "w") as f:
        json.dump(meta, f, indent=2)
    print("   ✓ vectorizer.pkl")
    print("   ✓ specialty_model.pkl")
    print("   ✓ disease_model.pkl")
    print("   ✓ label_encoders.pkl")
    print("   ✓ model_metadata.json")

def main():
    print("=" * 55)
    print("   MediFlow ML Training Pipeline")
    print("=" * 55)

    df = load_data()

    # ── Build TF-IDF vectorizer on full symptom corpus ─────────────────────────
    print("\n📊 Fitting TF-IDF Vectorizer...")
    vectorizer = TfidfVectorizer(
        ngram_range=(1, 3),
        max_features=5000,
        sublinear_tf=True,
        analyzer="word",
        token_pattern=r"[a-z][a-z ]+"
    )
    vectorizer.fit(df["Symptoms"])
    print(f"   ✓ Vocabulary size: {len(vectorizer.vocabulary_)}")

    # ── Train/test split ───────────────────────────────────────────────────────
    X_train, X_test, y_spec_train, y_spec_test, y_dis_train, y_dis_test = train_test_split(
        df["Symptoms"],
        df["Specialty Doctor"],
        df["Disease"],
        test_size=0.2,
        random_state=42,
        stratify=df["Specialty Doctor"]
    )
    print(f"\n   Train: {len(X_train)} | Test: {len(X_test)}")

    # ── Train models ───────────────────────────────────────────────────────────
    spec_clf, spec_le, spec_acc = train_specialty_model(X_train, X_test, y_spec_train, y_spec_test, vectorizer)
    dis_clf,  dis_le,  dis_acc  = train_disease_model(X_train, X_test, y_dis_train, y_dis_test, vectorizer)

    # ── Metadata ───────────────────────────────────────────────────────────────
    meta = {
        "specialty_accuracy": round(spec_acc * 100, 2),
        "disease_accuracy":   round(dis_acc * 100, 2),
        "total_records":      len(df),
        "specialties":        sorted(df["Specialty Doctor"].unique().tolist()),
        "diseases":           sorted(df["Disease"].unique().tolist()),
        "severity_map":       SEVERITY_MAP,
        "tfidf_features":     len(vectorizer.vocabulary_),
        "model_type":         "RandomForestClassifier",
    }

    save_models(vectorizer, spec_clf, spec_le, dis_clf, dis_le, meta)

    print("\n" + "=" * 55)
    print(f"   ✅ Training Complete!")
    print(f"   Specialty Accuracy : {spec_acc*100:.2f}%")
    print(f"   Disease  Accuracy  : {dis_acc*100:.2f}%")
    print("=" * 55)

if __name__ == "__main__":
    main()
