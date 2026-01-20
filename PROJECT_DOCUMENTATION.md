# תיעוד מפורט - פרויקט Dynamic Form System

## תוכן עניינים
1. [סקירה כללית](#סקירה-כללית)
2. [טכנולוגיות](#טכנולוגיות)
3. [ארכיטקטורה כללית](#ארכיטקטורה-כללית)
4. [מבנה הפרויקט](#מבנה-הפרויקט)
5. [Backend - שרת](#backend---שרת)
6. [Frontend - לקוח](#frontend---לקוח)
7. [Shared - קוד משותף](#shared---קוד-משותף)
8. [מסד הנתונים](#מסד-הנתונים)
9. [עמודים וממשק משתמש](#עמודים-וממשק-משתמש)
10. [לוגיקת עסקים](#לוגיקת-עסקים)
11. [אבטחה](#אבטחה)
12. [פריסה](#פריסה)

---

## סקירה כללית

פרויקט זה הוא מערכת דינמית ליצירת טפסים (Dynamic Form System) המאפשרת:
- יצירת טפסים דינמיים על בסיס סכמת JSON
- אימות נתונים בצד הלקוח והשרת
- שמירת הגשות במסד נתונים
- הצגת הגשות קודמות
- דשבורד אנליטיקה עם גרפים וסטטיסטיקות

הפרויקט בנוי כמונורפו (Monorepo) עם שלושה חבילות עיקריות:
- **front** - אפליקציית React
- **back** - שרת Node.js/Express
- **shared** - קוד משותף לאימות ולוגיקה

---

## טכנולוגיות

### Frontend
- **React 19.1.1** - ספריית UI
- **Vite 7.1.5** - כלי Build ו-Dev Server
- **Material-UI (MUI) 7.3.2** - ספריית רכיבי UI
- **React Router DOM 7.8.2** - ניהול ניתוב
- **React Hook Form 7.62.0** - ניהול טפסים
- **Yup 1.7.0** - אימות נתונים
- **TanStack React Query 5.85.9** - ניהול מצב שרת וקאש
- **date-fns 4.1.0** - עבודה עם תאריכים
- **bcryptjs 3.0.2** - הצפנת סיסמאות

### Backend
- **Node.js** - סביבת ריצה
- **Express 4.21.2** - מסגרת שרת
- **AWS SDK v3** - אינטגרציה עם DynamoDB
  - `@aws-sdk/client-dynamodb`
  - `@aws-sdk/lib-dynamodb`
- **bcryptjs 3.0.2** - הצפנת סיסמאות
- **Yup 1.7.0** - אימות נתונים
- **UUID 12.0.0** - יצירת מזהים ייחודיים
- **CORS 2.8.5** - ניהול CORS
- **dotenv 17.2.2** - ניהול משתני סביבה

### Database
- **AWS DynamoDB** - מסד נתונים NoSQL

### DevOps & Deployment
- **Vercel** - פלטפורמת פריסה
- **npm workspaces** - ניהול מונורפו
- **ESLint** - בדיקת איכות קוד

---

## ארכיטקטורה כללית

### מבנה Monorepo
```
HomeWork-dynamic-form-dev/
├── front/          # אפליקציית React
├── back/           # שרת Node.js
├── shared/         # קוד משותף
└── package.json    # ניהול workspaces
```

### זרימת נתונים
```
User Input → React Form → Validation (Yup) → API Call → Backend Validation → DynamoDB
                                                              ↓
                                                         Response → UI Update
```

### ארכיטקטורת Backend
```
Routes → Controllers → Services → Repositories → DynamoDB Adapter
```

### ארכיטקטורת Frontend
```
Pages → Components → Hooks → API Client → Backend
```

---

## מבנה הפרויקט

### Backend (`back/`)
```
back/
├── app.js                          # נקודת כניסה ראשית
├── package.json
└── src/
    ├── adapters/
    │   └── dynamodb.adapter.js     # התאמת DynamoDB
    ├── controllers/
    │   ├── schema.controller.js    # בקר סכמה
    │   ├── submissions.controller.js # בקר הגשות
    │   └── analytics.controller.js  # בקר אנליטיקה
    ├── errors/
    │   ├── AppError.js             # שגיאות כלליות
    │   └── DomainErrors.js         # שגיאות דומיין
    ├── middlewares/
    │   ├── errorHandler.js         # טיפול בשגיאות
    │   └── notFound.js             # 404 handler
    ├── repositories/
    │   └── submissionsRepo.js      # גישה למסד נתונים
    ├── routes/
    │   ├── schema.routes.js        # נתיבי סכמה
    │   ├── submissions.routes.js   # נתיבי הגשות
    │   └── analytics.routes.js     # נתיבי אנליטיקה
    ├── schema.js                   # טעינת סכמה
    ├── services/
    │   ├── submissions.Service.js  # לוגיקת הגשות
    │   ├── analytics.Service.js     # לוגיקת אנליטיקה
    │   └── analytics/               # שירותי אנליטיקה מפוצלים
    │       ├── age.Service.js
    │       ├── gender.Service.js
    │       ├── timeline.Service.js
    │       └── dataCollector.Service.js
    └── utils/
        ├── analyticsConfig.js       # הגדרות אנליטיקה
        ├── asyncHandler.js          # wrapper ל-async
        ├── hash.js                 # יצירת hash להגשות
        └── mapHelpers.js           # עזרי מיפוי
```

### Frontend (`front/`)
```
front/
├── index.html
├── vite.config.js
├── package.json
└── src/
    ├── main.jsx                    # נקודת כניסה
    ├── App.jsx                      # רכיב ראשי
    ├── App.css
    ├── index.css
    ├── api/                         # תקשורת עם שרת
    │   ├── apiClient.js            # לקוח API כללי
    │   ├── schema.js               # API סכמה
    │   ├── submissions.js          # API הגשות
    │   └── analytics.js            # API אנליטיקה
    ├── app/                        # הגדרות אפליקציה
    │   ├── routes.jsx              # הגדרות ניתוב
    │   ├── providers.jsx           # React Query Provider
    │   ├── theme.js                # ערכת נושא MUI
    │   └── error-boundary.jsx      # טיפול בשגיאות
    ├── components/                 # רכיבים
    │   ├── common/
    │   │   ├── Loading.jsx         # אינדיקטור טעינה
    │   │   └── Toast.jsx           # הודעות toast
    │   ├── form/
    │   │   ├── DynamicForm.jsx     # טופס דינמי ראשי
    │   │   ├── FormField.jsx      # שדה טופס יחיד
    │   │   └── FormActions.jsx    # כפתורי פעולה
    │   ├── submissions/
    │   │   ├── SubmissionsTabs.jsx # טאבים של הגשות
    │   │   └── ...                 # רכיבי הגשות נוספים
    │   └── analytics/
    │       ├── SummaryCards.jsx    # כרטיסי סיכום
    │       ├── GenderChart.jsx     # גרף מגדר
    │       ├── AgeChart.jsx        # גרף גיל
    │       └── SubmissionsTimelineChart.jsx # גרף ציר זמן
    ├── hooks/                      # Custom hooks
    │   ├── schema.js               # hook לסכמה
    │   ├── submissions.js          # hook להגשות
    │   └── analytics.js            # hook לאנליטיקה
    ├── helpers/
    │   └── schemaUtils.js          # עזרי סכמה
    └── pages/
        ├── DynamicFormPage.jsx      # עמוד טופס ראשי
        └── AnalyticsPage.jsx       # עמוד אנליטיקה
```

### Shared (`shared/`)
```
shared/
├── package.json
├── index.js                        # נקודת יצוא ראשית
├── schema/
│   └── form.schema.json            # סכמת JSON של הטופס
└── validation/
    ├── buildYupFromSchema.js       # בניית Yup schema
    ├── fieldValidators.js          # ולידטורים לשדות
    └── options.js                  # עזרי אופציות
```

---

## Backend - שרת

### נקודת כניסה (`app.js`)
הקובץ הראשי מגדיר את שרת Express:
- הגדרת CORS
- Parsing JSON
- חיבור Routes
- Middleware לטיפול בשגיאות
- האזנה על פורט 4000 (או משתנה סביבה)

### Routes (נתיבים)

#### 1. Schema Routes (`/schema`)
- **GET `/schema`** - קבלת סכמת הטופס
  - תמיכה ב-ETag לקאש
  - מחזיר סכמה מ-`form.schema.json`

#### 2. Submissions Routes (`/submissions`)
- **POST `/submissions`** - יצירת הגשה חדשה
  - אימות נתונים עם Yup
  - יצירת hash להגשה
  - בדיקת כפילויות
  - הצפנת סיסמה
  - שמירה ב-DynamoDB
  
- **GET `/submissions`** - קבלת רשימת הגשות
  - תמיכה ב-pagination עם cursor
  - מיון לפי תאריך (חדש לישן)
  - הגבלת תוצאות (עד 500)

#### 3. Analytics Routes (`/analytics`)
- **GET `/analytics`** - קבלת נתוני אנליטיקה
  - סריקת כל ההגשות
  - חישוב סטטיסטיקות:
    - סך הגשות
    - פילוח לפי מגדר
    - גיל ממוצע
    - חלוקה לפי קבוצות גיל
    - הגשות לפי יום
    - תאריך הגשה אחרון

### Controllers (בקרים)

#### Schema Controller
- טיפול בבקשות סכמה
- שימוש ב-ETag לקאש
- מחזיר 304 אם לא השתנה

#### Submissions Controller
- **createSubmission**: 
  - טוען סכמה
  - בונה Yup schema
  - מאמת נתונים
  - יוצר hash
  - שומר הגשה
  
- **getSubmissions**:
  - מטפל ב-pagination
  - מחזיר רשימה ממוינת

#### Analytics Controller
- קורא ל-AnalyticsService
- מחזיר נתונים מעובדים

### Services (שירותים)

#### Submissions Service
- **saveSubmission**:
  - מצפין סיסמה עם bcrypt (10 rounds)
  - מנרמל email (lowercase, trim)
  - יוצר אובייקט item
  - שומר ב-DynamoDB
  
- **listSubmissions**:
  - סורק DynamoDB
  - ממיין לפי תאריך
  - מחזיר עם cursor ל-pagination

#### Analytics Service
מחלקה מרכזית המנהלת חישובי אנליטיקה:
- **accumulateData**: צובר נתונים מהגשות
- **calculateFinalResults**: מחשב תוצאות סופיות
- שירותים מפוצלים:
  - `genderService` - ספירת מגדרים
  - `ageService` - חישוב גיל וחלוקה לקטגוריות
  - `timelineService` - הגשות לפי יום
  - `dataCollectorService` - איסוף נתונים מ-DynamoDB

### Repositories (מאגרי נתונים)

#### Submissions Repository
- **putSubmission**: 
  - שמירת item ב-DynamoDB
  - ConditionExpression למניעת כפילויות
  - טיפול בשגיאות ספציפיות
  
- **scanSubmissions**:
  - סריקת טבלה
  - תמיכה ב-pagination עם ExclusiveStartKey
  - ProjectionExpression לבחירת שדות

### Adapters (מתאמים)

#### DynamoDB Adapter
- הגדרת DynamoDBClient
- הגדרת DynamoDBDocumentClient
- הגדרת region (eu-north-1)
- הסרת undefined values

### Error Handling

#### Domain Errors
- **ValidationError**: שגיאת אימות
- **DuplicateSubmissionError**: הגשה כפולה
- **InternalError**: שגיאה פנימית
- **AppError**: שגיאה כללית

#### Error Middleware
- טיפול מרכזי בשגיאות
- החזרת תגובות JSON מובנות
- לוגים לניפוי באגים

---

## Frontend - לקוח

### נקודת כניסה (`main.jsx`)
- הגדרת React Router
- הגדרת React Query Provider
- הגדרת MUI Theme Provider
- Error Boundary

### Routing (`app/routes.jsx`)
- **`/`** - עמוד טופס דינמי (DynamicFormPage)
- **`/analytics`** - עמוד אנליטיקה (AnalyticsPage)
- Lazy loading לעמוד אנליטיקה

### Pages (עמודים)

#### DynamicFormPage
עמוד ראשי המכיל:
- **טופס דינמי** (40% רוחב במסכים גדולים)
- **רשימת הגשות קודמות** (60% רוחב)
- **Toast notifications** להודעות

לוגיקה:
- טוען סכמה עם `useSchema` hook
- מציג loading state
- מטפל בשגיאות
- שולח הגשה עם `useCachedSubmissions`
- מציג הודעות הצלחה/כישלון
- איפוס טופס לאחר הגשה מוצלחת

#### AnalyticsPage
עמוד אנליטיקה המכיל:
- **Summary Cards** - כרטיסי סיכום
- **Gender Chart** - גרף מגדר
- **Age Chart** - גרף גיל
- **Timeline Chart** - גרף ציר זמן

לוגיקה:
- טוען נתוני אנליטיקה עם `useAnalytics`
- מציג loading state
- מטפל בשגיאות
- מציג גרפים עם נתונים

### Components (רכיבים)

#### Form Components

**DynamicForm**:
- שימוש ב-React Hook Form
- בניית Yup schema מהסכמה
- הגדרת default values
- אימות onBlur
- טיפול ב-submit ו-reset

**FormField**:
- רכיב דינמי לפי סוג שדה
- תמיכה בכל סוגי השדות:
  - text, email, password
  - number, date
  - select, checkbox
- הצגת שגיאות אימות
- עיצוב Material-UI

**FormActions**:
- כפתור Submit
- כפתור Reset
- מצב disabled בזמן שליחה

#### Submissions Components

**SubmissionsTabs**:
- הצגת הגשות בטאבים
- פילטור לפי מגדר
- פילטור לפי תאריך
- תמיכה ב-pagination
- עיצוב Material-UI

#### Analytics Components

**SummaryCards**:
- כרטיס סך הגשות
- כרטיס גיל ממוצע
- כרטיס הגשה אחרונה

**GenderChart**:
- גרף Pie/Bar של מגדרים
- אחוזים וספירות

**AgeChart**:
- גרף של קבוצות גיל
- חלוקה לקטגוריות

**SubmissionsTimelineChart**:
- גרף קו/בר של הגשות לפי יום
- תצוגה כרונולוגית

#### Common Components

**Loading**:
- אינדיקטור טעינה
- CircularProgress מ-MUI

**Toast**:
- הודעות toast
- תמיכה ב-severity (success, error, warning, info)
- auto-hide
- מיקום מותאם

### Hooks (Custom Hooks)

#### useSchema
- שימוש ב-React Query
- טעינת סכמה
- תמיכה ב-ETag
- קאש של 60 שניות
- מחזיר סכמה או נתונים מקאש

#### useCachedSubmissions
- שימוש ב-React Query Mutation
- שליחת הגשה
- עדכון קאש אוטומטי
- טיפול בשגיאות

#### useAnalytics
- שימוש ב-React Query
- טעינת נתוני אנליטיקה
- קאש של 5 דקות
- refetch אוטומטי

### API Client (`api/`)

#### apiClient.js
- פונקציה כללית `apiFetch`
- הגדרת base URL (localhost בפיתוח)
- טיפול ב-headers
- טיפול בשגיאות HTTP

#### schema.js
- `getSchema()` - קבלת סכמה עם ETag

#### submissions.js
- `createSubmission(data)` - יצירת הגשה
- `getSubmissions(params)` - קבלת רשימה

#### analytics.js
- `getAnalytics()` - קבלת נתוני אנליטיקה

### Helpers

#### schemaUtils.js
- `getDefaultValues(schema)` - יצירת default values
- `defaultForField(field)` - ערך ברירת מחדל לפי סוג שדה

---

## Shared - קוד משותף

### Schema (`schema/form.schema.json`)
סכמת JSON המגדירה את הטופס:
```json
{
  "title": "User Registration",
  "fields": [
    {
      "name": "username",
      "label": "Username",
      "type": "text",
      "required": true,
      "minLength": 2
    },
    // ... שדות נוספים
  ]
}
```

### Validation (`validation/`)

#### buildYupFromSchema.js
- בונה Yup schema object מסכמת JSON
- ממיר כל שדה ל-validator מתאים

#### fieldValidators.js
ולידטורים לפי סוג שדה:
- **email**: אימות email, min/max length
- **password**: min/max length
- **text**: trim, min/max length, pattern
- **number**: type check, min/max
- **date**: פורמט YYYY-MM-DD, לא בעתיד
- **select**: oneOf validation
- **checkbox**: boolean validation

#### options.js
- `toAllowedOptions()` - המרת אופציות לרשימה

---

## מסד הנתונים

### DynamoDB Table: `Submissions`

#### Schema
```javascript
{
  hash: String,              // Primary Key - hash של ההגשה
  email: String,             // Email מנורמל
  username: String,          // שם משתמש
  passwordHash: String,      // סיסמה מוצפנת (bcrypt)
  birthdate: String,         // תאריך לידה (YYYY-MM-DD)
  gender: String,            // מגדר
  createdAt: String         // תאריך יצירה (ISO string)
}
```

#### Indexes
- **Primary Key**: `hash`
- אין Secondary Indexes (שימוש ב-Scan)

#### Operations
- **PutItem**: יצירת הגשה חדשה
  - ConditionExpression למניעת כפילויות
- **Scan**: קבלת רשימת הגשות
  - ProjectionExpression לבחירת שדות
  - Pagination עם ExclusiveStartKey

### Hash Generation
Hash נוצר מכל שדות הטופס (חוץ מ-password):
- מנרמל נתונים
- יוצר string ייחודי
- משמש לזיהוי כפילויות

---

## עמודים וממשק משתמש

### עמוד טופס דינמי (`/`)

#### Layout
- **Grid Layout** עם 2 עמודות:
  - עמודה שמאלית (40%): טופס
  - עמודה ימנית (60%): הגשות קודמות
- **Responsive**: במסכים קטנים - עמודות מלאות רוחב

#### רכיבים
1. **Paper Container** - קונטיינר עם צל
2. **Typography Title** - כותרת הטופס
3. **DynamicForm** - טופס דינמי
4. **SubmissionsTabs** - טאבים של הגשות
5. **Toast** - הודעות

#### Navigation
- כפתור "Analytics" בפינה ימנית עליונה

### עמוד אנליטיקה (`/analytics`)

#### Layout
- **Container** מרוכז
- **Grid Layout** לגרפים
- **Responsive** - עמודות מתאימות למסך

#### רכיבים
1. **Header** - כותרת ותיאור
2. **SummaryCards** - כרטיסי סיכום (3 כרטיסים)
3. **Charts Grid**:
   - Gender Chart (50% רוחב)
   - Age Chart (50% רוחב)
4. **Timeline Chart** - גרף ציר זמן (100% רוחב)

#### Navigation
- כפתור "Form" בפינה ימנית עליונה

### עיצוב (Design)

#### Material-UI Theme
- ערכת נושא Material Design
- צבעים מותאמים
- טיפוגרפיה מותאמת
- Spacing מותאם

#### Responsive Design
- **Breakpoints**:
  - xs: 0px
  - sm: 600px
  - md: 900px
  - lg: 1200px
- **Grid System**: שימוש ב-MUI Grid
- **Typography**: מותאם למסכים שונים

#### UX Features
- **Loading States**: אינדיקטורים בכל מקום רלוונטי
- **Error States**: הודעות שגיאה ברורות
- **Toast Notifications**: הודעות הצלחה/כישלון
- **Form Validation**: אימות בזמן אמת
- **Auto-reset**: איפוס טופס לאחר הגשה מוצלחת

---

## לוגיקת עסקים

### יצירת הגשה

1. **טעינת סכמה** - מהקובץ JSON
2. **אימות בצד הלקוח** - Yup schema
3. **שליחה לשרת** - POST `/submissions`
4. **אימות בצד השרת** - Yup schema שוב
5. **יצירת hash** - מכל השדות (חוץ מ-password)
6. **בדיקת כפילויות** - חיפוש hash ב-DynamoDB
7. **הצפנת סיסמה** - bcrypt (10 rounds)
8. **שמירה** - PutItem ל-DynamoDB
9. **תגובה** - הצלחה או שגיאה

### מניעת כפילויות

- יצירת hash ייחודי מכל השדות
- ConditionExpression ב-PutItem
- זיהוי ConditionalCheckFailedException
- החזרת שגיאה מותאמת

### אנליטיקה

1. **איסוף נתונים** - Scan של כל ההגשות
2. **עיבוד**:
   - ספירת מגדרים
   - חישוב גיל מכל birthdate
   - חלוקה לקטגוריות גיל
   - אגירת הגשות לפי יום
3. **חישוב סופי**:
   - סך הגשות
   - פילוח מגדר
   - גיל ממוצע
   - חלוקת גיל
   - ציר זמן

### קאש (Caching)

#### Frontend
- **React Query**:
  - Schema: 60 שניות
  - Analytics: 5 דקות
  - Submissions: עדכון אוטומטי לאחר יצירה

#### Backend
- **ETag** לסכמה:
  - חישוב ETag מהקובץ
  - בדיקת If-None-Match header
  - החזרת 304 אם לא השתנה

---

## אבטחה

### הצפנת סיסמאות
- **bcrypt** עם 10 rounds
- סיסמאות לא נשמרות כטקסט פשוט
- hash נשמר ב-DynamoDB

### אימות נתונים
- **אימות כפול**: לקוח ושרת
- **Yup Schema**: אימות חזק
- **Sanitization**: trim, lowercase
- **Type Checking**: בדיקת טיפוסים

### מניעת כפילויות
- Hash ייחודי לכל הגשה
- ConditionExpression ב-DynamoDB
- זיהוי וטיפול בשגיאות

### CORS
- הגדרת CORS ב-Express
- תמיכה בבקשות cross-origin

### Environment Variables
- משתני סביבה ל-AWS credentials
- לא חשופים בקוד
- ניהול עם dotenv

---

## פריסה

### Vercel Configuration (`vercel.json`)

#### Builds
1. **Frontend**:
   - `@vercel/static-build`
   - Build command: `npm run build`
   - Output: `front/dist`

2. **Backend**:
   - `@vercel/node`
   - Entry: `back/app.js`
   - Max duration: 30 שניות

#### Routes
- `/api/*` → Backend
- `/*` → Frontend (SPA)

#### Environment
- `NODE_ENV=production`

### Environment Variables

#### Backend
```env
PORT=4000
DYNAMO_TABLE=Submissions
AWS_REGION=eu-north-1
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
```

#### Frontend
- אין משתני סביבה נדרשים (משתמש ב-relative paths)

### Deployment Process

1. **Build Frontend**:
   ```bash
   cd front
   npm run build
   ```

2. **Deploy to Vercel**:
   - חיבור GitHub repository
   - הגדרת environment variables
   - Vercel בונה ומפריס אוטומטית

3. **Database Setup**:
   - יצירת DynamoDB table
   - הגדרת Primary Key: `hash`
   - הגדרת IAM permissions

---

## תכונות מתקדמות

### React Query Integration
- ניהול מצב שרת אוטומטי
- קאש חכם
- Refetch אוטומטי
- Optimistic updates

### Error Handling
- Error Boundary ב-React
- Error middleware ב-Express
- הודעות שגיאה מותאמות למשתמש
- לוגים לניפוי באגים

### Performance
- Lazy loading לעמוד אנליטיקה
- Pagination להגשות
- ETag לסכמה
- קאש ב-React Query

### Accessibility
- שימוש ב-Material-UI (תמיכה ב-accessibility)
- Labels נכונים
- ARIA attributes

---

## סיכום

פרויקט זה מציג מערכת מלאה ליצירת טפסים דינמיים עם:

✅ **ארכיטקטורה נקייה** - הפרדה בין שכבות  
✅ **אימות חזק** - כפול (לקוח ושרת)  
✅ **אבטחה** - הצפנת סיסמאות, מניעת כפילויות  
✅ **UX מעולה** - UI מודרני, loading states, error handling  
✅ **אנליטיקה** - דשבורד עם גרפים וסטטיסטיקות  
✅ **פריסה** - מוכן ל-Vercel  
✅ **קוד איכותי** - מונורפו, shared code, error handling  

הפרויקט מוכן לשימוש ויכול לשמש כבסיס למערכות טפסים דינמיות מורכבות יותר.
