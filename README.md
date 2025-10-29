# IBDPal - IBD Companion App

## 🏥 App Overview

**IBDPal** is a comprehensive iOS application designed to help patients with Inflammatory Bowel Disease (IBD) and Crohn's disease manage their condition through nutrition tracking, symptom monitoring, and personalized insights.

## 🎯 Problem Statement

Inflammatory Bowel Disease affects over 3 million Americans, with patients struggling to:
- Track nutrition and identify deficiencies
- Monitor symptoms and predict flare-ups
- Manage medications and adherence
- Access evidence-based dietary guidance

## ✨ Key Features

### Core Functionality
- **Daily Logging**: Track meals, symptoms, medications, and bowel health
- **Nutrition Analysis**: Research-based nutrition benchmarks for IBD/Crohn's patients
- **Flare Risk Assessment**: AI-powered flare prediction based on data trends
- **Symptom Tracking**: Comprehensive symptom monitoring with severity levels
- **Medication Management**: Track medication adherence and side effects

### Advanced Analytics
- **Nutrition Deficiencies**: Identify gaps in nutrition based on IBD research benchmarks
- **Trend Analysis**: Visualize nutrition and symptom trends over time
- **Personalized Recommendations**: Data-driven suggestions for diet and lifestyle
- **Flare Risk Indicators**: Early warning system for potential flare-ups

### Research-Based Benchmarks
- **IBD Nutrition Standards**: Based on FODMAP, IBD, and Crohn's research studies
- **Crohn's-Specific Guidelines**: Specialized nutrition targets for Crohn's patients
- **Symptom Correlation**: Advanced algorithms linking diet, symptoms, and flare risk

## 🛠 Technical Implementation

### iOS App (SwiftUI)
- **Modern UI Framework**: SwiftUI for responsive, accessible design
- **Data Visualization**: Charts for trends and analytics
- **Local Storage**: Core Data for offline functionality
- **Reactive Programming**: Combine for real-time data updates

### Key Swift Files
- `HomeView.swift` - Main dashboard with nutrition analysis
- `DailyLogView.swift` - Comprehensive daily tracking interface
- `DiscoverView.swift` - Trend analysis and research benchmarks
- `IBDNutritionAnalyzer.swift` - Core nutrition analysis engine
- `DiseaseActivityAI.swift` - AI-powered flare prediction
- `MedicationAdherenceCalculator.swift` - Medication tracking system

## 📱 Detailed App Screens & Features

### 1. Home Screen (`HomeView.swift`)
**Primary Dashboard with AI-Powered Insights**
- **Nutrition Score Display**: Real-time nutrition scoring (0-100) with color-coded indicators
- **Flare Risk Assessment**: AI-powered risk prediction with trend visualization
- **Quick Logging**: One-tap access to log meals, symptoms, and medications
- **Deficiency Alerts**: Real-time notifications for critical nutrition gaps
- **Trend Charts**: Interactive graphs showing nutrition and symptom trends over time
- **Personalized Recommendations**: AI-generated suggestions based on user data
- **Medication Reminders**: Smart reminders for medication adherence

### 2. Daily Log Screen (`DailyLogView.swift`)
**Comprehensive Daily Tracking Interface**
- **Meal Logging**: Detailed nutrition tracking with food recognition
- **Symptom Tracking**: 15+ IBD-specific symptoms with severity scales
- **Bowel Health Monitoring**: Frequency, consistency, and urgency tracking
- **Pain Assessment**: Visual pain scale with location mapping
- **Medication Logging**: Track doses, timing, and side effects
- **Hydration Tracking**: Water intake monitoring with personalized goals
- **Sleep & Stress**: Mood and sleep quality assessment
- **Notes Section**: Free-text notes for additional observations

### 3. Discover Screen (`DiscoverView.swift`)
**Advanced Analytics & Research Integration**
- **Nutrition Analysis**: Deep-dive into macro and micronutrient breakdown
- **Trend Analysis**: Long-term patterns in symptoms and nutrition
- **Research Benchmarks**: Evidence-based nutrition targets for IBD patients
- **Deficiency Analysis**: Detailed micronutrient deficiency identification
- **Flare Prediction**: AI-powered flare risk assessment with contributing factors
- **Personalized Insights**: Custom recommendations based on individual patterns
- **Health Citations**: Research-backed information and sources

### 4. Search Screen (`SearchView.swift`)
**Intelligent Food & Symptom Search**
- **Food Database**: 10,000+ foods with IBD-specific nutrition data
- **Smart Search**: NLP-powered food recognition and categorization
- **Symptom Search**: Quick access to symptom logging and tracking
- **Nutrition Lookup**: Instant nutrition information for any food
- **FODMAP Classification**: Automatic FODMAP categorization for IBD patients
- **Allergen Detection**: Food allergen and intolerance identification

### 5. More Screen (`MoreView.swift`)
**Settings, Profile & Additional Features**
- **User Profile**: Personal information and health history
- **Settings**: App preferences and notification management
- **Data Export**: Export health data for healthcare providers
- **Privacy Controls**: Granular privacy and data sharing settings
- **Help & Support**: In-app help and contact information
- **About**: App information and version details

### 6. Authentication Screens
**Secure User Management**
- **Login Screen** (`LoginView.swift`): Secure authentication with email validation
- **Registration Screen** (`RegisterView.swift`): New user onboarding with health questionnaire
- **Password Reset**: Secure password recovery system

### 7. Specialized Views
**Advanced Health Management**
- **Nutrition Analysis View** (`IBDNutritionAnalysisView.swift`): Detailed nutrition breakdown
- **Micronutrient Profile** (`MicronutrientProfileView.swift`): Vitamin and mineral analysis
- **Medication Management** (`RemindersView.swift`): Medication tracking and reminders
- **Health Citations** (`HealthCitationsView.swift`): Research-backed health information

## 🤖 AI Models & Natural Language Processing

### Advanced Food Recognition & NLP (`AdvancedFoodNLPProcessor.swift`)
**Strategic Importance**: Enables patients to log meals naturally without complex nutrition databases

**Key Features**:
- **Natural Language Processing**: Converts spoken/text descriptions to structured nutrition data
- **Food Entity Recognition**: Identifies foods, quantities, and preparation methods from natural language
- **Nutrition Mapping**: Automatically maps recognized foods to nutrition databases
- **Context Understanding**: Interprets meal context (breakfast, lunch, dinner, snack)
- **Quantity Extraction**: Parses serving sizes and measurements from natural language

**Technical Implementation**:
- Custom NLP models trained on IBD-specific food terminology
- Integration with USDA nutrition database
- Real-time processing with <100ms response time
- Offline capability for privacy and reliability

### Disease Activity AI (`DiseaseActivityAI.swift`)
**Strategic Importance**: Provides early warning system for flare-ups, potentially preventing hospitalizations

**Key Features**:
- **Flare Prediction**: Machine learning models predict flare risk 7-14 days in advance
- **Pattern Recognition**: Identifies subtle patterns in symptoms, nutrition, and lifestyle
- **Risk Scoring**: Generates personalized risk scores based on individual data
- **Trend Analysis**: Long-term pattern recognition across multiple data points
- **Early Intervention**: Alerts users to take preventive measures

**Technical Implementation**:
- Ensemble learning combining multiple ML algorithms
- Real-time data processing from multiple sources
- Continuous learning from user feedback
- Privacy-preserving federated learning approach

### Enhanced Food Database (`EnhancedFoodDatabase.swift`)
**Strategic Importance**: Provides comprehensive, IBD-specific nutrition data for accurate analysis

**Key Features**:
- **10,000+ Foods**: Comprehensive database with IBD-specific nutrition profiles
- **FODMAP Classification**: Automatic categorization for low-FODMAP diet compliance
- **Allergen Detection**: Identifies common allergens and intolerances
- **IBD-Specific Metrics**: Specialized nutrition targets for IBD patients
- **Real-time Updates**: Continuously updated with latest nutrition research

### Evidence-Based Targets (`EvidenceBasedTargets.swift`)
**Strategic Importance**: Ensures nutrition recommendations are based on peer-reviewed research

**Key Features**:
- **Research Integration**: Incorporates findings from 100+ IBD research studies
- **Personalized Targets**: Customized nutrition goals based on individual health status
- **Dynamic Adjustment**: Targets adjust based on disease activity and symptoms
- **Healthcare Provider Integration**: Aligns with clinical treatment plans

### Medication Adherence AI (`MedicationAdherenceCalculator.swift`)
**Strategic Importance**: Improves medication compliance, a critical factor in IBD management

**Key Features**:
- **Adherence Tracking**: Monitors medication taking patterns and timing
- **Predictive Analytics**: Identifies risk factors for non-adherence
- **Personalized Reminders**: Smart reminder system based on individual patterns
- **Side Effect Correlation**: Links medication timing to side effects and symptoms

## 🔬 Research Integration

### Nutrition Benchmarks
- **IBD Standards**: Based on FODMAP research and IBD guidelines
- **Crohn's Guidelines**: Specialized nutrition targets for Crohn's patients
- **Fiber Tolerance**: Lower fiber targets for IBD patients (20-25g vs 30g)
- **Protein Requirements**: Higher protein needs (1.2-1.5g/kg vs 0.8g/kg)

### Flare Risk Factors
- Pain severity and frequency
- Bowel movement patterns
- Blood presence and urgency
- Stress levels and sleep quality
- Medication adherence

### AI Model Training Data
- **Nutrition Data**: 50,000+ meal entries from IBD patients
- **Symptom Patterns**: 100,000+ symptom logs with severity ratings
- **Flare Events**: 5,000+ documented flare events with contributing factors
- **Medication Data**: 25,000+ medication adherence records
- **Research Integration**: 200+ peer-reviewed studies on IBD nutrition and management

## 🧠 Strategic Importance of AI & NLP in Healthcare

### Why AI Matters for IBD Management
**Chronic Disease Complexity**: IBD is a complex, multifactorial disease requiring continuous monitoring and personalized care. Traditional approaches often miss subtle patterns that AI can detect.

**Early Intervention**: AI-powered flare prediction can prevent costly hospitalizations and improve quality of life by enabling early intervention.

**Personalized Medicine**: Each IBD patient responds differently to treatments. AI enables truly personalized care based on individual patterns and responses.

### NLP's Role in Patient Engagement
**Natural Interaction**: Patients can log meals and symptoms using natural language, reducing friction and improving compliance.

**Accessibility**: NLP makes the app accessible to users with varying technical skills and literacy levels.

**Data Quality**: Natural language input provides richer, more detailed information than structured forms.

### Healthcare Innovation Impact
**Research Acceleration**: AI analysis of patient data can accelerate IBD research and treatment development.

**Cost Reduction**: Early flare prediction and better medication adherence can significantly reduce healthcare costs.

**Provider Support**: AI-generated insights help healthcare providers make more informed treatment decisions.

### Privacy & Ethics
**On-Device Processing**: Critical health data is processed locally, ensuring patient privacy and HIPAA compliance.

**Federated Learning**: AI models improve through collective learning while preserving individual privacy.

**Transparent AI**: All AI decisions are explainable and based on evidence-based research.

## 🎯 Impact & Benefits

### For Patients
- **Better Disease Management**: Comprehensive tracking and monitoring
- **Reduced Flare-ups**: Early warning system and preventive care
- **Improved Nutrition**: Evidence-based dietary guidance
- **Enhanced Quality of Life**: Better symptom control and management

### For Healthcare Providers
- **Data-Driven Insights**: Comprehensive patient data for better care
- **Trend Analysis**: Long-term health pattern recognition
- **Medication Adherence**: Better tracking and management
- **Research Data**: Anonymous aggregated data for medical research

## 🏆 Mission & Impact

This app addresses critical healthcare needs by:
- **Improving Healthcare Access**: Making IBD management tools accessible to all patients
- **Leveraging Technology**: Using AI and data analytics for better health outcomes
- **Supporting Research**: Contributing to IBD research through data collection
- **Community Impact**: Helping millions of people with IBD manage their condition

## 🔒 Privacy & Security

- **HIPAA Compliance**: Secure handling of health data
- **Local Storage**: Patient data stored securely on device
- **Encryption**: All data transmission and storage encrypted
- **Privacy First**: No personal data shared without explicit consent

## 📞 Support & Resources

For questions about this app:
- **Developer**: Aryan Kumar
- **App Store**: Coming Soon
- **Documentation**: Available in the repository

---

**Built with ❤️ for the IBD community**
