create database health_record;
use health_record;
CREATE TABLE PERSON (
    person_id       INT PRIMARY KEY,
    full_name       VARCHAR(255),
    age             INT,
    gender          VARCHAR(50),
    height_cm       FLOAT,
    weight_kg       FLOAT,
    medical_history TEXT NOT null
);
ALTER TABLE PERSON
  MODIFY medical_history TEXT NOT NULL;


CREATE TABLE VITAL_SIGNS (
    vital_id            INT PRIMARY KEY,
    person_id           INT,
    body_temp_c         FLOAT,
    heart_rate_bpm      INT,
    bp_systolic         INT,
    bp_diastolic        INT,
    respiratory_rate    FLOAT,
    recorded_at         DATETIME,
    FOREIGN KEY (person_id) REFERENCES PERSON(person_id)
);
alter table VITAL_SIGNS add column  respiratory_rate float;

CREATE TABLE PHYSICAL_HEALTH (
    phys_id         INT PRIMARY KEY,
    person_id       INT,
    bmi             FLOAT,
    fitness_level   VARCHAR(100),
    skin_condition  VARCHAR(100),
    hair_condition  VARCHAR(100),
    balanced_diet   BOOLEAN,
    posture_rating  VARCHAR(50),
    vision_status   VARCHAR(100),
    hearing_status  VARCHAR(100),
    assessed_on     DATE,
    FOREIGN KEY (person_id) REFERENCES PERSON(person_id)
);

-- NUTRITION
CREATE TABLE NUTRITION (
    nutrition_id        INT PRIMARY KEY,
    person_id           INT,
    daily_food_intake   TEXT,
    balanced_diet       BOOLEAN,
    water_intake_L      FLOAT,
    eating_habits       VARCHAR(255),
    logged_on           DATE,
    FOREIGN KEY (person_id) REFERENCES PERSON(person_id)
);

-- PHYSICAL ACTIVITY
CREATE TABLE PHYSICAL_ACTIVITY (
    activity_id         INT PRIMARY KEY,
    person_id           INT,
    frequency_per_week  INT,
    activity_type       VARCHAR(100),
    duration_minutes    INT,
    logged_on           DATE,
    FOREIGN KEY (person_id) REFERENCES PERSON(person_id)
);

-- MENTAL HEALTH
CREATE TABLE MENTAL_HEALTH (
    mental_id           INT PRIMARY KEY,
    person_id           INT,
    stress_level        VARCHAR(50),
    mood                VARCHAR(100),
    emotional_stability VARCHAR(100),
    sleep_hours         FLOAT,
    sleep_quality       VARCHAR(50),
    logged_on           DATE,
    FOREIGN KEY (person_id) REFERENCES PERSON(person_id)
);

-- HYGIENE & LIFESTYLE
CREATE TABLE HYGIENE_LIFESTYLE (
    hygiene_id          INT PRIMARY KEY,
    person_id           INT,
    cleanliness_rating  VARCHAR(50),
    handwashing_habit   BOOLEAN,
    oral_hygiene        BOOLEAN,
    sleep_routine       VARCHAR(255),
    logged_on           DATE,
    FOREIGN KEY (person_id) REFERENCES PERSON(person_id)
);

-- SUBSTANCE USE
CREATE TABLE SUBSTANCE_USE (
    substance_id        INT PRIMARY KEY,
    person_id           INT,
    smoking             BOOLEAN,
    smoking_frequency   VARCHAR(100),
    alcohol_use         BOOLEAN,
    alcohol_frequency   VARCHAR(100),
    drug_use            BOOLEAN,
    drug_details        VARCHAR(255),
    logged_on           DATE,
    FOREIGN KEY (person_id) REFERENCES PERSON(person_id)
);

-- MEDICAL CARE
CREATE TABLE MEDICAL_CARE (
    care_id             INT PRIMARY KEY,
    person_id           INT,
    vaccination_status  VARCHAR(255),
    last_checkup        DATE,
    next_checkup        DATE,
    FOREIGN KEY (person_id) REFERENCES PERSON(person_id)
);


CREATE TABLE MEDICATION (
    med_id      INT PRIMARY KEY,
    name        VARCHAR(255),
    dosage      VARCHAR(100),
    frequency   VARCHAR(100)
);


CREATE TABLE PERSON_MEDICATION (
    person_id   INT,
    med_id      INT,
    start_date  DATE,
    end_date    DATE,
    PRIMARY KEY (person_id, med_id),
    FOREIGN KEY (person_id) REFERENCES PERSON(person_id),
    FOREIGN KEY (med_id)    REFERENCES MEDICATION(med_id)
);




-- ============================================================
--  health_record  –  Sample Data (10 persons, full coverage)
-- ============================================================-- ─────────────────────────────────────────────
-- PERSON
-- ─────────────────────────────────────────────
INSERT INTO PERSON (person_id, full_name, age, gender, height_cm, weight_kg, medical_history) VALUES
(1,  'Ali Hassan',        34, 'Male',   175.0, 78.5,  'Hypertension diagnosed 2019; seasonal allergies'),
(2,  'Sara Ahmed',        28, 'Female', 162.0, 58.0,  'No significant history; mild iron-deficiency anaemia'),
(3,  'Muhammad Tariq',    45, 'Male',   170.0, 92.0,  'Type 2 Diabetes (2020); hyperlipidaemia'),
(4,  'Fatima Noor',       31, 'Female', 158.5, 63.0,  'Asthma (childhood); anxiety disorder'),
(5,  'Bilal Khan',        52, 'Male',   180.0, 85.0,  'Coronary artery disease (2018); GERD'),
(6,  'Ayesha Malik',      23, 'Female', 165.0, 54.5,  'No significant history'),
(7,  'Usman Raza',        38, 'Male',   172.0, 80.0,  'Chronic lower-back pain; mild depression'),
(8,  'Zara Qureshi',      41, 'Female', 160.0, 70.5,  'Hypothyroidism (2015); migraines'),
(9,  'Kamran Siddiqui',   29, 'Male',   177.0, 74.0,  'No significant history; sports-related knee injury (2022)'),
(10, 'Hina Baig',         36, 'Female', 163.0, 66.0,  'Polycystic ovary syndrome; vitamin D deficiency');

-- ─────────────────────────────────────────────
-- VITAL SIGNS  (one reading per person)
-- ─────────────────────────────────────────────
INSERT INTO VITAL_SIGNS (vital_id, person_id, body_temp_c, heart_rate_bpm, bp_systolic, bp_diastolic, respiratory_rate, recorded_at) VALUES
(1,  1,  36.8, 78,  135, 88,  16.0, '2025-01-10 08:30:00'),
(2,  2,  36.6, 72,  112, 74,  14.5, '2025-01-11 09:00:00'),
(3,  3,  37.1, 85,  148, 94,  18.0, '2025-01-12 07:45:00'),
(4,  4,  36.5, 80,  118, 76,  15.0, '2025-01-13 10:15:00'),
(5,  5,  36.9, 68,  142, 90,  17.0, '2025-01-14 08:00:00'),
(6,  6,  36.4, 70,  108, 70,  14.0, '2025-01-15 09:30:00'),
(7,  7,  36.7, 76,  125, 82,  16.5, '2025-01-16 08:45:00'),
(8,  8,  36.6, 74,  130, 85,  15.5, '2025-01-17 11:00:00'),
(9,  9,  36.5, 65,  115, 72,  13.5, '2025-01-18 07:30:00'),
(10, 10, 36.8, 79,  122, 80,  16.0, '2025-01-19 09:15:00');

-- ─────────────────────────────────────────────
-- PHYSICAL HEALTH
-- ─────────────────────────────────────────────
INSERT INTO PHYSICAL_HEALTH (phys_id, person_id, bmi, fitness_level, skin_condition, hair_condition, balanced_diet, posture_rating, vision_status, hearing_status, assessed_on) VALUES
(1,  1,  25.6, 'Moderate',  'Normal',          'Normal',          TRUE,  'Good',      '20/20',              'Normal',       '2025-01-10'),
(2,  2,  22.1, 'Good',      'Normal',          'Healthy',         TRUE,  'Excellent', '20/25 – mild myopia', 'Normal',       '2025-01-11'),
(3,  3,  31.8, 'Low',       'Dry patches',     'Thinning',        FALSE, 'Fair',      '20/30 – corrected',  'Normal',       '2025-01-12'),
(4,  4,  25.1, 'Moderate',  'Normal',          'Normal',          TRUE,  'Good',      '20/20',              'Normal',       '2025-01-13'),
(5,  5,  26.2, 'Low',       'Normal',          'Greying',         FALSE, 'Poor',      '20/40 – corrected',  'Mild loss',    '2025-01-14'),
(6,  6,  20.0, 'Excellent', 'Normal',          'Healthy',         TRUE,  'Excellent', '20/20',              'Normal',       '2025-01-15'),
(7,  7,  27.0, 'Moderate',  'Normal',          'Normal',          FALSE, 'Poor',      '20/20',              'Normal',       '2025-01-16'),
(8,  8,  27.5, 'Moderate',  'Mild pigmentation','Hair loss noted', FALSE, 'Fair',      '20/25 – corrected',  'Normal',       '2025-01-17'),
(9,  9,  23.6, 'Good',      'Normal',          'Healthy',         TRUE,  'Good',      '20/20',              'Normal',       '2025-01-18'),
(10, 10, 24.8, 'Moderate',  'Acne-prone',      'Brittle',         FALSE, 'Good',      '20/20',              'Normal',       '2025-01-19');

-- ─────────────────────────────────────────────
-- NUTRITION
-- ─────────────────────────────────────────────
INSERT INTO NUTRITION (nutrition_id, person_id, daily_food_intake, balanced_diet, water_intake_L, eating_habits, logged_on) VALUES
(1,  1,  'Roti, dal, chicken, salad, fruit',                  TRUE,  2.5, 'Regular meals; occasional fast food',      '2025-01-10'),
(2,  2,  'Oatmeal, eggs, vegetables, lentils, yoghurt',       TRUE,  2.0, 'Three balanced meals daily',               '2025-01-11'),
(3,  3,  'Rice, biryani, sweets, fried snacks, soda',         FALSE, 1.2, 'Irregular; high sugar & refined carbs',    '2025-01-12'),
(4,  4,  'Fruits, sandwiches, grilled chicken, salads',       TRUE,  2.2, 'Three meals; snacks between meals',        '2025-01-13'),
(5,  5,  'Paratha, beef, fried items, tea',                   FALSE, 1.5, 'High sodium; skips breakfast often',       '2025-01-14'),
(6,  6,  'Smoothies, salads, pasta, fish, nuts',              TRUE,  2.8, 'Very clean diet; meal-preps weekly',       '2025-01-15'),
(7,  7,  'Mixed diet; takeaway 3×/week',                      FALSE, 1.8, 'Irregular meal times; stress eating',      '2025-01-16'),
(8,  8,  'Vegetables, rice, chicken, herbal tea',             TRUE,  2.0, 'Mostly home-cooked; low-iodine concern',   '2025-01-17'),
(9,  9,  'Protein shakes, eggs, chicken, vegetables, fruit',  TRUE,  3.0, 'High-protein; pre/post-workout meals',     '2025-01-18'),
(10, 10, 'Bread, cheese, vegetables, occasional junk food',   FALSE, 1.6, 'Irregular; tends to skip lunch',           '2025-01-19');

-- ─────────────────────────────────────────────
-- PHYSICAL ACTIVITY
-- ─────────────────────────────────────────────
INSERT INTO PHYSICAL_ACTIVITY (activity_id, person_id, frequency_per_week, activity_type, duration_minutes, logged_on) VALUES
(1,  1,  3, 'Jogging',         30, '2025-01-10'),
(2,  2,  5, 'Yoga & Walking',  45, '2025-01-11'),
(3,  3,  1, 'Light walking',   20, '2025-01-12'),
(4,  4,  4, 'Cycling',         40, '2025-01-13'),
(5,  5,  2, 'Swimming',        30, '2025-01-14'),
(6,  6,  6, 'HIIT & Running',  50, '2025-01-15'),
(7,  7,  2, 'Walking',         25, '2025-01-16'),
(8,  8,  3, 'Stretching & Yoga', 35, '2025-01-17'),
(9,  9,  5, 'Weight training', 60, '2025-01-18'),
(10, 10, 3, 'Zumba & Walking', 40, '2025-01-19');

-- ─────────────────────────────────────────────
-- MENTAL HEALTH
-- ─────────────────────────────────────────────
INSERT INTO MENTAL_HEALTH (mental_id, person_id, stress_level, mood, emotional_stability, sleep_hours, sleep_quality, logged_on) VALUES
(1,  1,  'Moderate', 'Stable',    'Stable',     7.0, 'Good',      '2025-01-10'),
(2,  2,  'Low',      'Positive',  'Very stable', 8.0, 'Excellent', '2025-01-11'),
(3,  3,  'High',     'Anxious',   'Unstable',    5.5, 'Poor',      '2025-01-12'),
(4,  4,  'High',     'Nervous',   'Moderate',    6.5, 'Fair',      '2025-01-13'),
(5,  5,  'Moderate', 'Stable',    'Stable',      7.0, 'Good',      '2025-01-14'),
(6,  6,  'Low',      'Happy',     'Very stable', 8.5, 'Excellent', '2025-01-15'),
(7,  7,  'High',     'Low',       'Unstable',    5.0, 'Poor',      '2025-01-16'),
(8,  8,  'Moderate', 'Tired',     'Moderate',    6.0, 'Fair',      '2025-01-17'),
(9,  9,  'Low',      'Energetic', 'Very stable', 7.5, 'Good',      '2025-01-18'),
(10, 10, 'Moderate', 'Moderate',  'Moderate',    6.5, 'Fair',      '2025-01-19');

-- ─────────────────────────────────────────────
-- HYGIENE & LIFESTYLE
-- ─────────────────────────────────────────────
INSERT INTO HYGIENE_LIFESTYLE (hygiene_id, person_id, cleanliness_rating, handwashing_habit, oral_hygiene, sleep_routine, logged_on) VALUES
(1,  1,  'Good',      TRUE,  TRUE,  'Sleeps by 23:00; wakes 06:30',        '2025-01-10'),
(2,  2,  'Excellent', TRUE,  TRUE,  'Sleeps by 22:00; wakes 06:00',        '2025-01-11'),
(3,  3,  'Fair',      FALSE, FALSE, 'Irregular; often sleeps after 01:00', '2025-01-12'),
(4,  4,  'Good',      TRUE,  TRUE,  'Sleeps by 23:30; wakes 07:00',        '2025-01-13'),
(5,  5,  'Good',      TRUE,  FALSE, 'Sleeps by 22:30; wakes 05:30',        '2025-01-14'),
(6,  6,  'Excellent', TRUE,  TRUE,  'Strict 22:00–06:00 schedule',         '2025-01-15'),
(7,  7,  'Fair',      FALSE, TRUE,  'Irregular; screen time until 02:00',  '2025-01-16'),
(8,  8,  'Good',      TRUE,  TRUE,  'Sleeps by 23:00; wakes 07:00',        '2025-01-17'),
(9,  9,  'Good',      TRUE,  TRUE,  'Sleeps by 22:30; wakes 06:00',        '2025-01-18'),
(10, 10, 'Fair',      TRUE,  FALSE, 'Irregular; averages 6.5 h/night',     '2025-01-19');

-- ─────────────────────────────────────────────
-- SUBSTANCE USE
-- ─────────────────────────────────────────────
INSERT INTO SUBSTANCE_USE (substance_id, person_id, smoking, smoking_frequency, alcohol_use, alcohol_frequency, drug_use, drug_details, logged_on) VALUES
(1,  1,  FALSE, 'None',           FALSE, 'None',           FALSE, 'None', '2025-01-10'),
(2,  2,  FALSE, 'None',           FALSE, 'None',           FALSE, 'None', '2025-01-11'),
(3,  3,  TRUE,  '10 cigs/day',    FALSE, 'None',           FALSE, 'None', '2025-01-12'),
(4,  4,  FALSE, 'None',           FALSE, 'None',           FALSE, 'None', '2025-01-13'),
(5,  5,  TRUE,  '5 cigs/day',     TRUE,  'Socially (2×/month)', FALSE, 'None', '2025-01-14'),
(6,  6,  FALSE, 'None',           FALSE, 'None',           FALSE, 'None', '2025-01-15'),
(7,  7,  FALSE, 'None',           TRUE,  'Weekly (1–2 drinks)', FALSE, 'None', '2025-01-16'),
(8,  8,  FALSE, 'None',           FALSE, 'None',           FALSE, 'None', '2025-01-17'),
(9,  9,  FALSE, 'None',           FALSE, 'None',           FALSE, 'None', '2025-01-18'),
(10, 10, FALSE, 'None',           FALSE, 'None',           FALSE, 'None', '2025-01-19');

-- ─────────────────────────────────────────────
-- MEDICAL CARE
-- ─────────────────────────────────────────────
INSERT INTO MEDICAL_CARE (care_id, person_id, vaccination_status, last_checkup, next_checkup) VALUES
(1,  1,  'COVID-19 (boosted), Flu (2024), Hep-B complete',        '2024-07-15', '2025-07-15'),
(2,  2,  'COVID-19 (2-dose), Flu (2024)',                          '2024-10-01', '2025-10-01'),
(3,  3,  'COVID-19 (2-dose), Flu (2023) – overdue',               '2023-12-10', '2025-02-01'),
(4,  4,  'COVID-19 (boosted), Flu (2024), HPV complete',           '2024-09-20', '2025-09-20'),
(5,  5,  'COVID-19 (2-dose), Flu (2024), Pneumococcal',           '2024-06-05', '2025-06-05'),
(6,  6,  'COVID-19 (boosted), Flu (2024), Hep-A, Hep-B complete', '2024-11-12', '2025-11-12'),
(7,  7,  'COVID-19 (2-dose), Flu (2023) – overdue',               '2023-08-30', '2025-03-01'),
(8,  8,  'COVID-19 (boosted), Flu (2024), Thyroid monitoring',     '2024-08-22', '2025-02-22'),
(9,  9,  'COVID-19 (boosted), Flu (2024)',                         '2024-12-05', '2025-12-05'),
(10, 10, 'COVID-19 (2-dose), Flu (2024), HPV (1st dose)',          '2024-09-10', '2025-03-10');

-- ─────────────────────────────────────────────
-- MEDICATION
-- ─────────────────────────────────────────────
INSERT INTO MEDICATION (med_id, name, dosage, frequency) VALUES
(1,  'Lisinopril',       '10 mg',    'Once daily'),
(2,  'Metformin',        '500 mg',   'Twice daily with meals'),
(3,  'Atorvastatin',     '20 mg',    'Once daily at bedtime'),
(4,  'Salbutamol Inhaler','100 mcg/puff','As needed (up to 4×/day)'),
(5,  'Aspirin',          '75 mg',    'Once daily'),
(6,  'Bisoprolol',       '5 mg',     'Once daily'),
(7,  'Sertraline',       '50 mg',    'Once daily in the morning'),
(8,  'Levothyroxine',    '50 mcg',   'Once daily on empty stomach'),
(9,  'Sumatriptan',      '50 mg',    'As needed for migraine'),
(10, 'Metformin',        '1000 mg',  'Twice daily with meals'),
(11, 'Vitamin D3',       '2000 IU',  'Once daily'),
(12, 'Iron Supplement',  '325 mg',   'Once daily with vitamin C');

-- ─────────────────────────────────────────────
-- PERSON_MEDICATION
-- ─────────────────────────────────────────────
INSERT INTO PERSON_MEDICATION (person_id, med_id, start_date, end_date) VALUES

(1,  1,  '2019-06-01', NULL),

(3,  2,  '2020-03-15', NULL),
(3,  3,  '2020-03-15', NULL),
(3,  10, '2021-09-01', NULL),

(4,  4,  '2018-05-10', NULL),
(4,  7,  '2022-01-20', NULL),

(5,  1,  '2018-11-01', NULL),
(5,  5,  '2018-11-01', NULL),
(5,  6,  '2018-11-01', NULL),
(5,  3,  '2019-02-10', NULL),

(7,  7,  '2023-04-05', NULL),
-- Zara Qureshi – hypothyroidism + migraines
(8,  8,  '2015-08-12', NULL),
(8,  9,  '2015-09-01', NULL),

(10, 11, '2023-01-15', NULL),

(2,  12, '2024-03-01', '2024-09-01');
