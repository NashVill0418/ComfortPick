Project Title: BudgetWise: A Machine Learning-Based Student Budget Tracking and Expense Prediction System with Overspending Alerts

Idea: A web-based budget tracking system for students who live on daily, weekly, or monthly allowances. Students log their expenses by category (food, transportation, school supplies, personal needs, others). The system analyzes their spending history and predicts their total expenses for the next week and month, plus category-level forecasts. It also gives practical alerts such as:

an estimated "days until your allowance runs out"
a suggested daily spending limit
a warning when spending is on track to exceed the allowance

The system compares several prediction models (moving average baseline, Linear Regression, Random Forest, XGBoost, and ARIMA or Prophet) and uses the best-performing one. It follows an Agile (Scrum) process, with UML design, testing, and evaluation using ISO/IEC 25010 and the System Usability Scale (SUS).

Problem it addresses: College students on allowances often fail to track their expenses and realize they have overspent only when the money runs out. Traditional budget trackers record and report past spending but do not help students anticipate future spending. Most are also designed for adults with salaries, bills, and savings goals, not for short allowance cycles.

Closest existing work: Student Budget Planner (2026): Uses machine learning and Linear Regression to predict student expenses. (I could not verify its details, so read the actual paper or app and cite it properly.) BudgetWise differs by comparing multiple models against a baseline, adding allowance-cycle awareness, and giving early overspending alerts. YNAB: Provides expense tracking, budget planning, and reports, but it is built for income-and-bills budgeting and offers little forecasting for students

Data needed: Allowance amount and frequency (daily, weekly, monthly), Daily expense amounts, categories, and transaction dates. Previous spending records (at least 14 days per student before predicting)

Context flags: allowance days, exam weeks, holidays

Source: 30 to 50 students logging expenses for 4 to 8 weeks (with informed consent and anonymization), a retrospective survey of past 2 to 4 weeks, and synthetic spending profiles for early pipeline testing only (not for final accuracy claims)

Compute needed: Laptop, Python (pandas, scikit-learn, XGBoost, statsmodels or Prophet) with Google Colab for experiments. Flask or FastAPI to serve the model. PHP, MySQL, and JavaScript for the web application
Testing tools: PHPUnit and pytest

Biggest risk: Obtaining enough accurate and consistent student spending records to train and evaluate the model, since students have different allowances and spending habits and may forget to log expenses.

Mitigation: Start data collection early with a simple Google Form or spreadsheet, before the app is finished.
Mitigation: Use group averages by allowance bracket for new users (cold start), then switch to personalized predictions as data grows.
Mitigation: Use time-based train/test splits and show that the model beats the moving-average baseline.

Team interest: 5/5

Feasibility: 4/5


ParkWise: A Smart Parking Slot Availability and Navigation System

Idea: A web-based system that shows drivers which parking spaces are available and guides them to an available slot.

Problem it addresses: Drivers waste time and fuel searching for vacant parking spaces, especially in crowded parking lots.

Closest existing work: Smart parking guidance systems and parking availability applications that display vacant spaces in real time.

Data needed: Parking slot IDs, occupied or vacant status, timestamps, and parking lot layout.

Compute needed: Laptop, PHP, MySQL, JavaScript

Biggest risk: Obtaining accurate, real-time parking occupancy data. Without sensors, a camera, or reliable manual updates, availability information may become outdated.

Team interest: 5/5

Feasibility: 4/5

AtRisk: An Academic Performance Prediction and Early Warning System for Students

Idea: A web-based system where instructors enter grades, quiz scores, and attendance. A model predicts which students may fail or drop a subject, and the system sends the instructor and student an early warning with suggested interventions (consultation, tutoring).

Problem it addresses: Instructors usually discover struggling students only after midterms or finals, when it is too late to help.

Closest existing work: Learning management systems such as Moodle (analytics plugins) and commercial early alert platforms (such as Civitas Learning). These are expensive or hard to configure for a single department.

Data needed: Anonymized grades, assessment scores, attendance, and final outcomes from past classes. The public UCI Student Performance dataset can be used for initial training.

Compute needed: Laptop, PHP, MySQL, JavaScript, Python with scikit-learn (Google Colab for training).

Biggest risk: Privacy and ethics of student records, and obtaining enough real data. Predictions must be presented as support, not as labels on students.

Team interest: 4/5

Feasibility: 4/5

SchedWise: An Automated Class Scheduling and Room Conflict Detection System

Idea: A web-based system that generates class schedules from subjects, instructors, rooms, and time slots, and detects conflicts (double-booked rooms, overlapping instructor loads). It can use a constraint-based or genetic algorithm to propose conflict-free schedules.

Problem it addresses: Manual scheduling is slow and error-prone, and conflicts are often found only after enrollment starts.

Closest existing work: aSc Timetables, FET (Free Timetabling Software), and university ERP scheduling modules. Many are desktop-based or not tailored to a small department's rules.

Data needed: Subject list and units, instructor availability and load limits, room capacity and type (lecture or lab), time slots, and section lists.

Compute needed: Laptop, PHP, MySQL, JavaScript, and Python for the scheduling algorithm.

Biggest risk: Real scheduling rules are complicated and full of exceptions, so the scope must be limited to one department or program to stay manageable.

Team interest: 4/5

Feasibility: 3/5
