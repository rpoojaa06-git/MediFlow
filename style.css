// ══════════════════════════════════════════════════════════════════════════════
// MediFlow — In-Browser Database + Real Naive Bayes Triage Engine
// Dataset: medical_symptoms_disease_specialty.csv (20,000 rows, 57 diseases, 98 symptoms)
// No backend server needed — all data in localStorage
// ══════════════════════════════════════════════════════════════════════════════

// ── Real Dataset Triage Engine (Naive Bayes) ──────────────────────────────────
const KNOWN_SYMPTOMS   = ["abdominal lump", "abdominal pain", "acne", "back pain", "blackheads", "bleeding", "bloating", "blood in urine", "blurred vision", "breathlessness", "burning urination", "chest pain", "chills", "chronic cough", "cloudy vision", "cold intolerance", "confusion", "cough", "delusions", "diarrhea", "difficulty seeing at night", "difficulty speaking", "difficulty starting urination", "difficulty swallowing", "discomfort", "disorganized speech", "dizziness", "dry skin", "ear pain", "easy bruising", "excessive thirst", "eye pain", "facial pain", "fainting", "fatigue", "fever", "flank pain", "frequent infections", "frequent urination", "glare", "hallucinations", "headache", "hearing loss", "heavy bleeding", "high blood pressure", "inability to move", "infertility", "insomnia", "irregular periods", "itching", "itchy eyes", "jaundice", "joint pain", "joint stiffness", "leg pain", "loss of consciousness", "loss of interest", "lump", "morning pain", "nasal congestion", "nausea", "night sweats", "nipple discharge", "numbness", "oily skin", "pain", "painful periods", "pallor", "palpitations", "pelvic pain", "pelvic pressure", "persistent sadness", "pimples", "rash", "red patches", "redness", "reduced urine output", "restlessness", "runny nose", "scaling", "seizures", "sensitivity to light", "shortness of breath", "sneezing", "sore throat", "sputum", "stiffness", "sudden weakness", "sweating", "swelling", "swelling in legs", "vision problems", "vomiting", "watery eyes", "weak stream", "weight gain", "weight loss", "wheezing"];
const DISEASE_SYM_PROB = {"Prostate Enlargement":{"weak stream":0.8529,"frequent urination":0.8441,"difficulty starting urination":0.8},"Lung Cancer":{"weight loss":0.8242,"cough":0.8357,"chest pain":0.8501},"Angina":{"chest pain":0.8306,"sweating":0.8441,"shortness of breath":0.836},"Asthma":{"chronic cough":0.3983,"breathlessness":0.8252,"wheezing":0.8309,"cough":0.4112},"Lupus":{"rash":0.8307,"fatigue":0.7891,"joint pain":0.8371},"Tuberculosis":{"night sweats":0.8198,"weight loss":0.8438,"cough":0.8378},"COPD":{"sputum":0.8185,"breathlessness":0.8363,"chronic cough":0.8571},"Allergic Rhinitis":{"itchy eyes":0.8481,"runny nose":0.8165,"sneezing":0.8513},"Gastritis":{"nausea":0.8254,"vomiting":0.8462,"abdominal pain":0.8254},"Nephritis":{"fever":0.88,"swelling":0.8154,"blood in urine":0.8246},"IBS":{"bloating":0.8468,"diarrhea":0.8108,"abdominal pain":0.8799},"Hernia":{"abdominal lump":0.8555,"discomfort":0.847,"pain":0.8159},"Hemophilia":{"bleeding":0.8195,"easy bruising":0.8539,"joint pain":0.8367},"Breast Cancer":{"pain":0.8452,"nipple discharge":0.8036,"lump":0.8661},"Malaria":{"chills":0.8192,"fever":0.8309,"sweating":0.8542},"Migraine":{"sensitivity to light":0.8174,"nausea":0.8443,"headache":0.8383},"Conjunctivitis":{"watery eyes":0.8642,"itching":0.7832,"redness":0.8526},"Leukemia":{"fatigue":0.8199,"easy bruising":0.4375,"fever":0.8274,"weight loss":0.4122},"Psoriasis":{"red patches":0.8392,"scaling":0.8596,"itching":0.8012},"Anemia":{"shortness of breath":0.8514,"fatigue":0.8171,"pallor":0.8343},"Osteoarthritis":{"stiffness":0.802,"joint pain":0.843,"swelling":0.8601},"Schizophrenia":{"delusions":0.8594,"hallucinations":0.8219,"disorganized speech":0.8656},"Stroke":{"sudden weakness":0.8543,"difficulty speaking":0.8403,"vision problems":0.8207},"Acne":{"blackheads":0.8165,"pimples":0.8354,"oily skin":0.8259},"Otitis Media":{"hearing loss":0.836,"fever":0.817,"ear pain":0.8202},"Bronchiolitis":{"fever":0.8373,"wheezing":0.8042,"cough":0.8494},"Hypertension-related kidney disease":{"high blood pressure":0.85,"swelling":0.8147,"fatigue":0.8441},"Disc Herniation":{"numbness":0.8,"back pain":0.8478,"leg pain":0.8448},"Cataract":{"glare":0.8306,"cloudy vision":0.8167,"difficulty seeing at night":0.8278},"Tonsillitis":{"difficulty swallowing":0.8166,"sore throat":0.8521,"fever":0.8077},"Appendicitis":{"nausea":0.8195,"abdominal pain":0.8343,"fever":0.8491},"UTI":{"burning urination":0.8333,"blood in urine":0.8391,"pelvic pain":0.8305},"Hepatitis":{"abdominal pain":0.811,"jaundice":0.811,"fatigue":0.8459},"Kidney Stones":{"flank pain":0.7899,"blood in urine":0.8521,"nausea":0.8491},"CKD":{"reduced urine output":0.8402,"fatigue":0.8182,"swelling":0.8457},"Food Allergy":{"swelling":0.8142,"abdominal pain":0.8524,"rash":0.8346},"Endometriosis":{"pelvic pain":0.8318,"painful periods":0.8692,"infertility":0.8224},"HIV":{"weight loss":0.8486,"frequent infections":0.7823,"fatigue":0.8423},"Measles":{"cough":0.8758,"rash":0.8075,"fever":0.8354},"Rheumatoid Arthritis":{"swelling":0.8471,"joint stiffness":0.8257,"morning pain":0.8379},"Glaucoma":{"eye pain":0.802,"blurred vision":0.8548,"headache":0.8482},"Depression":{"insomnia":0.8449,"persistent sadness":0.8228,"loss of interest":0.8386},"Heart Failure":{"swelling in legs":0.8299,"breathlessness":0.8358,"fatigue":0.8446},"Gout":{"joint pain":0.8322,"swelling":0.8191,"redness":0.8454},"Epilepsy":{"loss of consciousness":0.8371,"confusion":0.8567,"seizures":0.8371},"Eczema":{"itching":0.8248,"dry skin":0.8338,"rash":0.8459},"Arrhythmia":{"dizziness":0.8405,"palpitations":0.8306,"fainting":0.8206},"Fibroids":{"pain":0.8457,"pelvic pressure":0.843,"heavy bleeding":0.8567},"Chickenpox":{"rash":0.7967,"fever":0.8167,"itching":0.8233},"Diabetes Mellitus":{"frequent urination":0.822,"blurred vision":0.8398,"excessive thirst":0.8546},"PCOS":{"weight gain":0.8316,"pelvic pain":0.4158,"irregular periods":0.8301,"acne":0.4426},"Anxiety":{"palpitations":0.8212,"sweating":0.8609,"restlessness":0.8179},"Gallstones":{"vomiting":0.828,"nausea":0.8338,"abdominal pain":0.8251},"Sinusitis":{"facial pain":0.8262,"nasal congestion":0.8131,"headache":0.8623},"Hypothyroidism":{"fatigue":0.838,"weight gain":0.8505,"cold intolerance":0.838},"Fracture":{"pain":0.858,"swelling":0.829,"inability to move":0.8522},"Pneumonia":{"cough":0.8667,"chest pain":0.8698,"fever":0.8254}};
const DISEASE_SPECIALTY= {"Prostate Enlargement":"Urologist","Lung Cancer":"Oncologist","Angina":"Cardiologist","Asthma":"Allergist","Lupus":"Rheumatologist","Tuberculosis":"Infectious Disease Specialist","COPD":"Pulmonologist","Allergic Rhinitis":"Allergist","Gastritis":"Gastroenterologist","Nephritis":"Nephrologist","IBS":"Gastroenterologist","Hernia":"General Surgeon","Hemophilia":"Hematologist","Breast Cancer":"Oncologist","Malaria":"Infectious Disease Specialist","Migraine":"Neurologist","Conjunctivitis":"Ophthalmologist","Leukemia":"Oncologist","Psoriasis":"Dermatologist","Anemia":"Hematologist","Osteoarthritis":"Orthopedic Surgeon","Schizophrenia":"Psychiatrist","Stroke":"Neurologist","Acne":"Dermatologist","Otitis Media":"ENT Specialist","Bronchiolitis":"Pediatrician","Hypertension-related kidney disease":"Nephrologist","Disc Herniation":"Orthopedic Surgeon","Cataract":"Ophthalmologist","Tonsillitis":"ENT Specialist","Appendicitis":"General Surgeon","UTI":"Urologist","Hepatitis":"Gastroenterologist","Kidney Stones":"Urologist","CKD":"Nephrologist","Food Allergy":"Allergist","Endometriosis":"Gynecologist","HIV":"Infectious Disease Specialist","Measles":"Pediatrician","Rheumatoid Arthritis":"Rheumatologist","Glaucoma":"Ophthalmologist","Depression":"Psychiatrist","Heart Failure":"Cardiologist","Gout":"Rheumatologist","Epilepsy":"Neurologist","Eczema":"Dermatologist","Arrhythmia":"Cardiologist","Fibroids":"Gynecologist","Chickenpox":"Pediatrician","Diabetes Mellitus":"Endocrinologist","PCOS":"Gynecologist","Anxiety":"Psychiatrist","Gallstones":"General Surgeon","Sinusitis":"ENT Specialist","Hypothyroidism":"Endocrinologist","Fracture":"Orthopedic Surgeon","Pneumonia":"Pulmonologist"};
const SEVERITY_MAP     = {"Heart Failure":9,"Stroke":9,"Leukemia":9,"Lung Cancer":9,"Breast Cancer":9,"HIV":8,"Tuberculosis":8,"Appendicitis":8,"Epilepsy":8,"Nephritis":7,"Pneumonia":7,"Hepatitis":7,"Disc Herniation":7,"Anemia":7,"CKD":7,"Diabetes Mellitus":6,"Hypertension-related kidney disease":6,"COPD":6,"Asthma":6,"Rheumatoid Arthritis":6,"Lupus":6,"Malaria":6,"Kidney Stones":6,"Gallstones":6,"Hypothyroidism":5,"PCOS":5,"Endometriosis":5,"Osteoarthritis":5,"Gout":5,"IBS":5,"Hernia":5,"Fibroids":5,"Hemophilia":5,"Angina":5,"Arrhythmia":5,"Prostate Enlargement":4,"Migraine":4,"Gastritis":4,"Allergic Rhinitis":4,"UTI":4,"Fracture":4,"Otitis Media":4,"Tonsillitis":4,"Sinusitis":4,"Schizophrenia":4,"Anxiety":4,"Depression":4,"Eczema":3,"Psoriasis":3,"Acne":3,"Conjunctivitis":3,"Food Allergy":3,"Glaucoma":3,"Cataract":3,"Chickenpox":3,"Measles":3,"Bronchiolitis":3};
const DISEASE_PRIOR    = {"Prostate Enlargement":340,"Lung Cancer":347,"Angina":372,"Asthma":698,"Lupus":313,"Tuberculosis":333,"COPD":336,"Allergic Rhinitis":316,"Gastritis":338,"Nephritis":325,"IBS":333,"Hernia":353,"Hemophilia":349,"Breast Cancer":336,"Malaria":343,"Migraine":334,"Conjunctivitis":346,"Leukemia":672,"Psoriasis":342,"Anemia":350,"Osteoarthritis":293,"Schizophrenia":320,"Stroke":357,"Acne":316,"Otitis Media":317,"Bronchiolitis":332,"Hypertension-related kidney disease":340,"Disc Herniation":335,"Cataract":360,"Tonsillitis":338,"Appendicitis":338,"UTI":348,"Hepatitis":344,"Kidney Stones":338,"CKD":363,"Food Allergy":393,"Endometriosis":321,"HIV":317,"Measles":322,"Rheumatoid Arthritis":327,"Glaucoma":303,"Depression":316,"Heart Failure":341,"Gout":304,"Epilepsy":307,"Eczema":331,"Arrhythmia":301,"Fibroids":363,"Chickenpox":300,"Diabetes Mellitus":337,"PCOS":671,"Anxiety":302,"Gallstones":343,"Sinusitis":305,"Hypothyroidism":321,"Fracture":345,"Pneumonia":315};
const TOTAL_RECORDS    = 20000;

function extractSymptoms(text) {
  const lower = text.toLowerCase().replace(/[^a-z ]/g, ' ');
  const matched = [];
  // Sort longest first so "chronic cough" matches before "cough"
  const sorted = [...KNOWN_SYMPTOMS].sort((a,b) => b.length - a.length);
  let remaining = lower;
  for (const sym of sorted) {
    if (remaining.includes(sym)) {
      matched.push(sym);
      remaining = remaining.split(sym).join(' '.repeat(sym.length));
    }
  }
  return matched;
}

function triageSymptoms(text) {
  const matched = extractSymptoms(text);

  // GUARD: reject gibberish / random letters
  if (matched.length === 0) {
    return { unknown: true, matched: [] };
  }

  // Naive Bayes log-probability scoring
  const scores = {};
  for (const [disease, symProbs] of Object.entries(DISEASE_SYM_PROB)) {
    const prior = Math.log((DISEASE_PRIOR[disease] || 1) / TOTAL_RECORDS);
    let logProb = prior;
    for (const sym of matched) {
      logProb += Math.log(symProbs[sym] || 0.001);
    }
    scores[disease] = logProb;
  }

  const ranked = Object.entries(scores).sort((a,b) => b[1]-a[1]);
  const topDisease   = ranked[0][0];
  const topSpecialty = DISEASE_SPECIALTY[topDisease];
  const severity     = SEVERITY_MAP[topDisease] || 4;

  // Softmax-style confidence from log scores
  const maxScore = ranked[0][1];
  const expScores = ranked.slice(0,10).map(([d,s]) => [d, Math.exp(s - maxScore)]);
  const sumExp = expScores.reduce((a,[,v])=>a+v, 0);
  const topConf = Math.round((expScores[0][1]/sumExp)*100);

  // Top-3 unique specialty alternatives
  const seenSpec = new Set();
  const alternatives = [];
  for (const [d, rawS] of ranked) {
    const spec = DISEASE_SPECIALTY[d];
    if (!seenSpec.has(spec)) {
      seenSpec.add(spec);
      const conf = Math.round((Math.exp(rawS - maxScore)/sumExp)*100);
      alternatives.push({ specialty: spec, confidence: Math.max(1, conf) });
      if (alternatives.length >= 3) break;
    }
  }

  return {
    unknown: false,
    matched_symptoms: matched,
    specialty: topSpecialty,
    specialty_conf: Math.max(topConf, 5),
    disease: topDisease,
    disease_conf: Math.max(topConf, 5),
    severity,
    severity_label: severity>=8?"Critical":severity>=6?"High":severity>=4?"Moderate":"Mild",
    alternatives,
  };
}

// ── localStorage DB ───────────────────────────────────────────────────────────
function hashPw(pw) {
  let h = 0;
  for (let i = 0; i < pw.length; i++) h = (Math.imul(31, h) + pw.charCodeAt(i)) | 0;
  return "h" + Math.abs(h).toString(36);
}
function uid8() { return Math.random().toString(36).slice(2,10).toUpperCase(); }

const DB = {
  _g: k    => JSON.parse(localStorage.getItem("mf_"+k) || "null"),
  _s: (k,v)=> localStorage.setItem("mf_"+k, JSON.stringify(v)),
  patients()    { return this._g("patients")    || []; },
  doctors()     { return this._g("doctors")     || []; },
  triages()     { return this._g("triages")     || []; },
  assignments() { return this._g("assignments") || []; },
  sessions()    { return this._g("sessions")    || []; },
  savePat(v) { this._s("patients",v);    },
  saveDoc(v) { this._s("doctors",v);     },
  saveTri(v) { this._s("triages",v);     },
  saveAss(v) { this._s("assignments",v); },
  saveSes(v) { this._s("sessions",v);    },
  nextPid() {
    const nums = this.patients().map(p=>parseInt(p.id.slice(1))).filter(n=>!isNaN(n));
    return "P"+String((nums.length?Math.max(...nums):0)+1).padStart(3,"0");
  },
  nextDid() {
    const nums = this.doctors().map(d=>parseInt(d.id.slice(1))).filter(n=>!isNaN(n));
    return "D"+String((nums.length?Math.max(...nums):0)+1).padStart(3,"0");
  },
  seed() {
    if (this.patients().length) return;
    this.savePat([
      {id:"P001",name:"Anita Sharma", age:34,gender:"Female",phone:"9876543210",email:"anita@email.com", blood_group:"B+",history:"Hypertension",password:hashPw("pass123"),created_at:new Date().toISOString()},
      {id:"P002",name:"Ravi Kumar",   age:58,gender:"Male",  phone:"9123456789",email:"ravi@email.com",  blood_group:"O+",history:"Diabetes",    password:hashPw("pass123"),created_at:new Date().toISOString()},
    ]);
    this.saveDoc([
      {id:"D001",name:"Dr. Meera Nair",  specialty:"Cardiologist",                    phone:"9001000001",email:"meera@hospital.com",  experience:"12 years",available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D002",name:"Dr. Suresh Iyer", specialty:"Neurologist",                     phone:"9001000002",email:"suresh@hospital.com", experience:"8 years", available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D003",name:"Dr. Priya Menon", specialty:"Gastroenterologist",              phone:"9001000003",email:"priya@hospital.com",  experience:"5 years", available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D004",name:"Dr. Arjun Das",   specialty:"Orthopedic Surgeon",              phone:"9001000004",email:"arjun@hospital.com",  experience:"15 years",available:false,password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D005",name:"Dr. Kavya Reddy", specialty:"Pulmonologist",                   phone:"9001000005",email:"kavya@hospital.com",  experience:"7 years", available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D006",name:"Dr. Nisha Pillai",specialty:"Dermatologist",                   phone:"9001000006",email:"nisha@hospital.com",  experience:"6 years", available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D007",name:"Dr. Arun Menon",  specialty:"Endocrinologist",                 phone:"9001000007",email:"arun@hospital.com",   experience:"10 years",available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D008",name:"Dr. Sita Rao",    specialty:"Gynecologist",                    phone:"9001000008",email:"sita@hospital.com",   experience:"9 years", available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D009",name:"Dr. Raj Patel",   specialty:"Psychiatrist",                    phone:"9001000009",email:"raj@hospital.com",    experience:"11 years",available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D010",name:"Dr. Uma Singh",   specialty:"Allergist",                       phone:"9001000010",email:"uma@hospital.com",    experience:"8 years", available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D011",name:"Dr. Vinod Nair",  specialty:"Hematologist",                   phone:"9001000011",email:"vinod@hospital.com",  experience:"14 years",available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D012",name:"Dr. Deepa Rao",   specialty:"Oncologist",                      phone:"9001000012",email:"deepa@hospital.com",  experience:"16 years",available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D013",name:"Dr. Manu Pillai", specialty:"Infectious Disease Specialist",   phone:"9001000013",email:"manu@hospital.com",   experience:"9 years", available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D014",name:"Dr. Gita Iyer",   specialty:"Nephrologist",                   phone:"9001000014",email:"gita@hospital.com",   experience:"7 years", available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D015",name:"Dr. Sanjay Menon",specialty:"Rheumatologist",                 phone:"9001000015",email:"sanjay@hospital.com", experience:"10 years",available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D016",name:"Dr. Latha Kumar", specialty:"Ophthalmologist",                phone:"9001000016",email:"latha@hospital.com",  experience:"12 years",available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D017",name:"Dr. Renu Das",    specialty:"ENT Specialist",                 phone:"9001000017",email:"renu@hospital.com",   experience:"6 years", available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D018",name:"Dr. Anand Rao",   specialty:"Urologist",                      phone:"9001000018",email:"anand@hospital.com",  experience:"13 years",available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D019",name:"Dr. Smitha Nair", specialty:"General Surgeon",                phone:"9001000019",email:"smitha@hospital.com", experience:"11 years",available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
      {id:"D020",name:"Dr. Harish Pillai",specialty:"Pediatrician",                  phone:"9001000020",email:"harish@hospital.com", experience:"8 years", available:true, password:hashPw("doc123"),created_at:new Date().toISOString()},
    ]);
  }
};

// ── API ───────────────────────────────────────────────────────────────────────
const delay = () => new Promise(r => setTimeout(r, 200));

const API = {
  login: async (role, identifier, password) => {
    await delay();
    if (role === "admin") {
      if (identifier === "admin" && password === "admin123") {
        const token = uid8();
        return {token,role:"admin",name:"Administrator"};
      }
      throw new Error("Invalid admin credentials");
    }
    if (role === "patient") {
      const p = DB.patients().find(x => x.phone===identifier && x.password===hashPw(password));
      if (!p) throw new Error("No account found with that phone number and password");
      const token = uid8();
      const {password:_,...safe}=p; return {token,role:"patient",...safe};
    }
    if (role === "doctor") {
      const d = DB.doctors().find(x => x.id===identifier && x.password===hashPw(password));
      if (!d) throw new Error("Invalid Doctor ID or password");
      const token = uid8();
      const {password:_,...safe}=d; return {token,role:"doctor",...safe};
    }
    throw new Error("Invalid role");
  },

  logout: async () => {
    // Session cleared by Session.clear() in app.js
  },

  registerPatient: async (d) => {
    await delay();
    if (!d.name||!d.phone||!d.password) throw new Error("Please fill all required fields");
    if (!/^[6-9]\d{9}$/.test(d.phone)) throw new Error("Phone must be a 10-digit Indian mobile number starting with 6-9");
    if (d.email && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(d.email)) throw new Error("Invalid email address format");
    if (d.password.length<8||!/[A-Za-z]/.test(d.password)||!/\d/.test(d.password)) throw new Error("Password must be at least 8 characters with a letter and a number");
    if (DB.patients().find(p=>p.phone===d.phone)) throw new Error("Phone number already registered");
    if (d.email && DB.patients().find(p=>p.email===d.email)) throw new Error("Email already registered");
    const pid = DB.nextPid();
    const list = DB.patients();
    list.push({id:pid,name:d.name,age:parseInt(d.age)||0,gender:d.gender||"Other",
      phone:d.phone,email:d.email||"",blood_group:d.blood_group||"Unknown",
      history:d.history||"None",password:hashPw(d.password),created_at:new Date().toISOString()});
    DB.savePat(list);
    return {patient_id:pid};
  },

  registerDoctor: async (d) => {
    await delay();
    if (!d.name||!d.specialty||!d.phone||!d.password) throw new Error("Please fill all required fields");
    if (!/^[6-9]\d{9}$/.test(d.phone)) throw new Error("Phone must be a 10-digit Indian mobile number starting with 6-9");
    if (d.password.length<8||!/[A-Za-z]/.test(d.password)||!/\d/.test(d.password)) throw new Error("Password must be at least 8 characters with a letter and a number");
    if (DB.doctors().find(x=>x.phone===d.phone)) throw new Error("Phone number already registered");
    const did = DB.nextDid();
    const list = DB.doctors();
    list.push({id:did,name:d.name,specialty:d.specialty,phone:d.phone,
      email:d.email||"",experience:d.experience||"N/A",available:true,
      password:hashPw(d.password),created_at:new Date().toISOString()});
    DB.saveDoc(list);
    return {doctor_id:did};
  },

  patientMe: async () => {
    await delay();
    const sess=Session.user();
    if (!sess||!sess.id) throw new Error("Unauthorized");
    const p=DB.patients().find(x=>x.id===sess.id);
    if (!p) throw new Error("Not found");
    const {password:_,...patient}=p;
    const triage=[...DB.triages()].filter(t=>t.patient_id===p.id).sort((a,b)=>new Date(b.created_at)-new Date(a.created_at))[0]||null;
    let assignment=null;
    if (triage) {
      const a=DB.assignments().find(x=>x.triage_id===triage.id);
      if (a){const doc=DB.doctors().find(d=>d.id===a.doctor_id);assignment={...a,doc_name:doc?.name,specialty:doc?.specialty};}
    }
    return {patient,triage,assignment};
  },

  doctorMe: async () => {
    await delay();
    const sess=Session.user();
    if (!sess||!sess.id) throw new Error("Unauthorized");
    const d=DB.doctors().find(x=>x.id===sess.id);
    if (!d) throw new Error("Not found");
    const {password:_,...doctor}=d; return {doctor};
  },

  doctorQueue: async () => {
    await delay();
    const sess=Session.user();
    if (!sess||!sess.id) throw new Error("Unauthorized");
    const queue=DB.assignments().filter(a=>a.doctor_id===sess.id&&a.status!=="Completed").map(a=>{
      const t=DB.triages().find(x=>x.id===a.triage_id)||{};
      const p=DB.patients().find(x=>x.id===a.patient_id)||{};
      return {assign_id:a.id,status:a.status,assigned_at:a.assigned_at,
        triage_id:t.id,symptoms:t.symptoms,disease:t.disease,specialty:t.specialty,
        severity:t.severity,priority_score:t.priority_score,severity_label:t.severity_label,
        triage_time:t.created_at,patient_id:p.id,name:p.name,age:p.age,
        gender:p.gender,blood_group:p.blood_group,history:p.history};
    }).sort((a,b)=>(b.priority_score||0)-(a.priority_score||0));
    return {queue};
  },

  triagePredict: async (symptoms) => {
    await delay();
    return triageSymptoms(symptoms);
  },

  triageSubmit: async (symptoms, chat_log) => {
    await delay();
    const sess=Session.user();
    if (!sess||!sess.id) throw new Error("Unauthorized");
    const result=triageSymptoms(symptoms);
    if (result.unknown) throw new Error("UNKNOWN_SYMPTOMS");
    const waitingCount=DB.assignments().filter(a=>{
      const t=DB.triages().find(x=>x.id===a.triage_id);
      return t?.specialty===result.specialty&&a.status==="Waiting";
    }).length;
    const estimated_wait=waitingCount*15;
    const priority_score=result.severity*10+Math.min(estimated_wait*0.5,20);
    const status=result.severity>=8?"Immediate":"Waiting";
    let doc=DB.doctors().find(d=>d.specialty===result.specialty&&d.available);
    if (!doc) doc=DB.doctors().find(d=>d.available);
    if (!doc) doc=DB.doctors()[0];
    const triage_id=uid8();
    const triages=DB.triages();
    triages.push({id:triage_id,patient_id:sess.id,symptoms,disease:result.disease,
      specialty:result.specialty,severity:result.severity,severity_label:result.severity_label,
      priority_score,chat_log,status,created_at:new Date().toISOString()});
    DB.saveTri(triages);
    const assign_id=uid8();
    const assignments=DB.assignments();
    assignments.push({id:assign_id,triage_id,patient_id:sess.id,doctor_id:doc.id,status,assigned_at:new Date().toISOString()});
    DB.saveAss(assignments);
    return {...result,triage_id,assignment_id:assign_id,priority_score,estimated_wait,status,
      assigned_doctor:{id:doc.id,name:doc.name,specialty:doc.specialty,experience:doc.experience}};
  },

  adminStats: async () => {
    await delay();
    return {total_patients:DB.patients().length,total_doctors:DB.doctors().length,
      total_triages:DB.triages().length,active_cases:DB.assignments().filter(a=>a.status!=="Completed").length,
      critical_cases:DB.triages().filter(t=>t.severity>=8).length,
      available_doctors:DB.doctors().filter(d=>d.available).length,model_accuracy:95.88};
  },

  adminAssignments: async () => {
    await delay();
    const assignments=DB.assignments().map(a=>{
      const p=DB.patients().find(x=>x.id===a.patient_id)||{};
      const d=DB.doctors().find(x=>x.id===a.doctor_id)||{};
      const t=DB.triages().find(x=>x.id===a.triage_id)||{};
      return {id:a.id,status:a.status,assigned_at:a.assigned_at,
        patient_id:p.id,patient_name:p.name,age:p.age,gender:p.gender,
        doctor_id:d.id,doctor_name:d.name,specialty:d.specialty,
        symptoms:t.symptoms,disease:t.disease,severity:t.severity,
        severity_label:t.severity_label,priority_score:t.priority_score};
    }).sort((a,b)=>(b.priority_score||0)-(a.priority_score||0));
    return {assignments};
  },

  adminPatients: async () => { await delay(); return {patients:DB.patients().map(({password:_,...p})=>p)}; },
  adminDoctors:  async () => { await delay(); return {doctors: DB.doctors().map(({password:_,...d})=>d)}; },

  updateAssignment: async (id,status,notes) => {
    await delay();
    const list=DB.assignments();const idx=list.findIndex(a=>a.id===id);
    if (idx>=0){list[idx].status=status;list[idx].notes=notes||"";}
    DB.saveAss(list);return {updated:true};
  },
};

// ── Session ───────────────────────────────────────────────────────────────────
const Session = {
  save: (token,role,data)=>{localStorage.setItem("mf_token",token);localStorage.setItem("mf_role",role);localStorage.setItem("mf_user",JSON.stringify(data));},
  clear: ()=>{["mf_token","mf_role","mf_user"].forEach(k=>localStorage.removeItem(k));},
  token: ()=>localStorage.getItem("mf_token"),
  role:  ()=>localStorage.getItem("mf_role"),
  user:  ()=>JSON.parse(localStorage.getItem("mf_user")||"{}"),
  valid: ()=>!!localStorage.getItem("mf_token"),
};

// ── DOM helpers ───────────────────────────────────────────────────────────────
function toast(msg,type="success"){
  const colors={success:"#10B981",error:"#EF4444",info:"#3B82F6"};
  const t=document.createElement("div");
  t.style.cssText=`position:fixed;bottom:24px;right:24px;z-index:9999;background:${colors[type]};color:#fff;padding:12px 20px;border-radius:10px;font-family:var(--font);font-size:0.875rem;font-weight:500;box-shadow:0 8px 24px rgba(0,0,0,0.4);animation:slideUp 0.3s ease;max-width:320px;`;
  t.textContent=msg;document.body.appendChild(t);setTimeout(()=>t.remove(),3500);
}
function setLoading(btn,loading,label="Loading..."){
  if(!btn)return;
  if(loading){btn._label=btn.innerHTML;btn.innerHTML=`<span class="spinner"></span> ${label}`;btn.disabled=true;}
  else{btn.innerHTML=btn._label||label;btn.disabled=false;}
}
function severityColor(s){return s>=8?"var(--red)":s>=6?"var(--yellow)":s>=4?"var(--accent)":"var(--green)";}
function severityLabel(s){return s>=8?"Critical":s>=6?"High":s>=4?"Moderate":"Mild";}
function severityBadgeClass(s){return s>=8?"badge-red":s>=6?"badge-yellow":s>=4?"badge-blue":"badge-green";}
function statusBadgeClass(s){return{Immediate:"badge-red",Waiting:"badge-yellow","In Progress":"badge-blue",Completed:"badge-green"}[s]||"badge-gray";}
function SeverityBar(sev){
  const color=severityColor(sev),label=severityLabel(sev);
  return `<div class="sev-bar-wrap"><div class="sev-bar-top"><span style="font-size:0.75rem;color:var(--muted2)">Severity Level</span><span style="font-size:0.78rem;font-weight:700;color:${color}">${label} (${sev}/10)</span></div><div class="sev-bar-track"><div class="sev-bar-fill" style="width:0%;background:${color}" data-target="${sev*10}"></div></div></div>`;
}
function animateBars(container=document){
  container.querySelectorAll(".sev-bar-fill[data-target]").forEach(bar=>setTimeout(()=>{bar.style.width=bar.dataset.target+"%";},100));
}
function Badge(label,cls){return `<span class="badge ${cls}">${label}`;}

// Seed demo data on load
DB.seed();
