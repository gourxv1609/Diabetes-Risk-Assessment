# 🩺 Diabetes Risk Assessment System

An intelligent Machine Learning powered healthcare screening platform designed to estimate an individual's diabetes risk using clinical, lifestyle, and health-related indicators. The system leverages an ensemble of Machine Learning and Deep Learning models to provide accurate risk assessment, personalized recommendations, and interactive health analytics.

---

## 📌 Project Overview

Diabetes is one of the fastest-growing chronic diseases worldwide. Early identification of high-risk individuals can significantly improve preventive care and health outcomes.

This web-based clinical decision support system analyzes user health information and predicts diabetes risk using an ensemble of:
- **Random Forest**
- **XGBoost**
- **Artificial Neural Network (ANN)**

The platform combines modern web technologies with advanced machine learning techniques to provide real-time risk predictions and actionable health recommendations.

---

## 🎯 Objectives

- Predict diabetes risk using patient health indicators.
- Assist users in identifying potential risk factors.
- Provide personalized health recommendations.
- Visualize model outputs and analytics in an intuitive dashboard.
- Demonstrate practical application of Machine Learning in healthcare.

---

## 🚀 Key Features

### Health Screening Portal
- Multi-step health assessment form
- User-friendly data collection workflow
- Real-time health profile evaluation

### Ensemble Machine Learning Prediction
- Random Forest Classifier
- XGBoost Classifier
- Artificial Neural Network (ANN)
- Combined ensemble-based risk scoring

### Risk Analysis Dashboard
- Diabetes risk score visualization
- Risk categorization (Low / Moderate / High)
- Model contribution breakdown
- Key risk factor identification

### Personalized Recommendations
- Lifestyle improvement suggestions
- Preventive healthcare guidance
- Risk reduction recommendations

### Modern User Experience
- Responsive design
- Dark Mode support
- Interactive visualizations
- Professional healthcare dashboard

---

## 🏗️ System Architecture

```text
User Input
     │
     ▼
React Frontend
     │
     ▼
FastAPI Backend
     │
     ▼
Data Preprocessing
     │
     ▼
Ensemble Prediction Engine
 ┌─────────────┬─────────────┬─────────────┐
 │ Random      │  XGBoost    │    ANN      │
 │ Forest      │  Model      │  Model      │
 └─────────────┴─────────────┴─────────────┘
     │
     ▼
Risk Aggregation
     │
     ▼
Risk Score + Recommendations
     │
     ▼
Results Dashboard
🧠 Machine Learning PipelineDatasetBehavioral Risk Factor Surveillance System (BRFSS)Source: CDC BRFSS SurveyYears: 2023 & 2024Records Used: ~80,000 after preprocessingDomain: Healthcare & Disease Risk PredictionFeatures UsedAge GroupGenderBMIGeneral Health StatusPhysical Health DaysMental Health DaysSmoking StatusAlcohol ConsumptionExercise StatusHeart Disease HistoryStroke HistoryPersonal Doctor AvailabilityMedical Checkup StatusData PreprocessingMissing value handlingFeature encodingData normalization/scalingFeature selectionDataset balancing and cleaning🤖 Models UsedRandom Forest: A tree-based ensemble learning algorithm that combines multiple decision trees to improve prediction stability and reduce overfitting.XGBoost: A gradient boosting framework optimized for performance, speed, and predictive accuracy on structured healthcare data.Artificial Neural Network (ANN): A deep learning model capable of capturing complex nonlinear relationships between health indicators and diabetes risk.Ensemble Prediction: Predictions from all three models are combined to generate a robust final risk score.💻 Technology StackCategoryTechnologiesFrontendReact.js, Vite, Tailwind CSS, Recharts, Lucide ReactBackendFastAPI, Python, Pydantic, UvicornMachine LearningScikit-Learn, XGBoost, TensorFlow / Keras, NumPy, PandasDevelopment ToolsGit, GitHub, VS CodeDeploymentNetlify / Vercel (Frontend), Render (Backend)📂 Project StructurePlaintextDiabetes-Risk-Assessment/
│
├── frontend/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   └── services/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── app/
│   ├── tests/
│   ├── saved_models/
│   └── requirements.txt
│
├── README.md
└── DEPLOYMENT.md
⚙️ Installation Guide1. Clone RepositoryBashgit clone [https://github.com/gourxv1609/Diabetes-Risk-Assessment.git](https://github.com/gourxv1609/Diabetes-Risk-Assessment.git)
cd Diabetes-Risk-Assessment
2. Frontend SetupBashcd frontend
npm install
npm run dev
Frontend will run on http://localhost:5173.3. Backend SetupBashcd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
Backend will run on http://127.0.0.1:8000API Documentation: http://127.0.0.1:8000/docs📊 Expected OutputThe system generates:Diabetes Risk ScoreRisk CategoryModel-wise Prediction ScoresPersonalized RecommendationsKey Risk Contributors🔒 DisclaimerThis project is intended for educational and research purposes only. The predictions generated by this system do not constitute a medical diagnosis and should not replace professional medical advice. Users are encouraged to consult qualified healthcare professionals for clinical decisions.🔮 Future EnhancementsExplainable AI (SHAP/LIME Integration)PDF Report GenerationUser Authentication & History TrackingCloud Model MonitoringMobile Application SupportReal-Time Health Data IntegrationAdvanced Risk Explainability Dashboard⭐ AcknowledgementsCDC BRFSS DatasetScikit-Learn CommunityXGBoost DevelopersTensorFlow TeamFastAPI FrameworkReact EcosystemDiabetes Risk Assessment System — Empowering Preventive Healthcare Through Artificial Intelligence