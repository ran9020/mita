# Mitá mitá ☕️

הוצאות, קניות, משימות ופגישות לשניים. הממשק רץ כאן ב-GitHub Pages, והמידע נשמר בגיליון בגוגל דרך Apps Script.

## התקנה (פעם אחת, בערך 20 דקות)

הסדר חשוב, כי כל שלב צריך כתובת מהשלב שלפניו.

### 1. GitHub Pages: הכתובת של האפליקציה

1. נכנסים ל-github.com ופותחים חשבון אם אין.
2. למעלה מימין **+** ← **New repository**. שם: `mita`. מסמנים **Public** ← **Create repository**.
3. בעמוד הריק לוחצים **uploading an existing file**, גוררים פנימה את כל הקבצים מהתיקייה הזאת (index.html, config.js, manifest.webmanifest, האייקונים, README.md) ← **Commit changes**.
4. **Settings** ← בתפריט מצד שמאל **Pages** ← תחת Branch בוחרים `main` ו-`/ (root)` ← **Save**.
5. אחרי דקה-שתיים תופיע למעלה הכתובת, משהו כמו `https://YOUR-NAME.github.io/mita/`. שומרים אותה בצד.

### 2. Google Cloud: כפתור "התחברות עם גוגל"

1. נכנסים ל-console.cloud.google.com עם החשבון שלך ← למעלה בבורר הפרויקטים ← **New project** ← שם `Mita` ← Create. מוודאים שהפרויקט החדש נבחר.
2. בחיפוש למעלה: **Google Calendar API** ← **Enable**.
3. בחיפוש: **Google Auth Platform** (או OAuth consent screen) ← **Get started**:
   - App name: `Mitá mitá`, support email: האימייל שלך ← Next.
   - Audience: **External** ← Next. Contact: האימייל שלך ← Finish.
4. **Audience** ← **Test users** ← **Add users**: האימייל שלך והאימייל של מרטין ← Save.
5. **Clients** ← **Create client**:
   - Application type: **Web application**, Name: `Mita web`.
   - **Authorized JavaScript origins**: `https://YOUR-NAME.github.io` (בלי `/mita` ובלי `/` בסוף).
   - **Authorized redirect URIs**: `https://YOUR-NAME.github.io/mita/` (עם `/` בסוף, בדיוק כמו הכתובת משלב 1).
   - Create ← מעתיקים את ה-**Client ID** (נגמר ב-`.apps.googleusercontent.com`).

### 3. Apps Script: השרת

1. פותחים את הפרויקט הקיים ב-Apps Script ומחליפים את כל התוכן של **Code.gs** בקובץ Code.gs החדש.
2. בשורה `var OAUTH_CLIENT_ID = '...'` בראש הקובץ מדביקים את ה-Client ID ← שמירה.
3. **Deploy** ← **New deployment** ← גלגל השיניים ← **Web app**:
   - Execute as: **Me**
   - Who has access: **Anyone**
   - Deploy ← מאשרים הרשאות (תופיע בקשה חדשה לגישה לשירותים חיצוניים, זה בשביל בדיקת ההתחברות) ← מעתיקים את ה-**Web app URL** (נגמר ב-`/exec`).
   - הפריסה הישנה יכולה להישאר. הממשק הישן ימשיך לעבוד במקביל.

> למה "Anyone"? כל אחד יכול *לשלוח בקשה* לכתובת, אבל הסקריפט עונה רק למי שמחובר עם גוגל דרך האפליקציה שלכם, ורק לשני האימיילים שבהגדרות. כל השאר מקבלים שגיאה.

### 4. מחברים הכול

1. ב-GitHub פותחים את **config.js** ← עיפרון לעריכה ← מדביקים את שני הערכים:
   ```js
   apiUrl: 'https://script.google.com/macros/s/.../exec',
   clientId: '....apps.googleusercontent.com'
   ```
   ← **Commit changes**. אחרי דקה זה באוויר.
2. נכנסים לכתובת של האפליקציה ← **התחברות עם גוגל**. גוגל יראה אזהרה ש"האפליקציה לא אומתה". זה כי היא שלכם ולא עברה בדיקה של גוגל: **Continue** ← מאשרים יומן.

### 5. לטלפון

**אייפון:** פותחים את הכתובת ב-Safari ← כפתור שיתוף ← **Add to Home Screen** ← Add. נפתח במסך מלא עם האייקון. בפעם הראשונה מתוך האייקון צריך להתחבר שוב, כי האייפון שומר אפליקציות של מסך הבית בנפרד מ-Safari.

**אנדרואיד:** ב-Chrome ← תפריט ⋮ ← **Add to Home screen** / **Install app**.


## התראות פוש (OneSignal), פעם אחת

**1. Create the OneSignal app**
1. Go to onesignal.com → **Sign up** (free plan).
2. **New App/Website** → name: `Mita` → choose **Web** → Next.
3. Integration type: **Custom Code**.
4. Site setup:
   - **Site Name:** `Mitá mitá`
   - **Site URL:** `https://ran9020.github.io`
   - **Default Icon URL:** `https://ran9020.github.io/mita/icon-192.png`
   - Turn on **Auto Resubscribe** if you see it.
5. If there's an **Advanced / Service Worker** section, set:
   - Path to service worker files: `/mita/`
   - Main + Updater service worker filename: `OneSignalSDKWorker.js`
   - Service worker registration scope: `/mita/`
6. **Save**. Copy the **App ID** it shows you.
7. Go to **Settings → Keys & IDs** → **Add Key** (API key) → copy it right away (it's shown only once).

**2. GitHub:** upload `OneSignalSDKWorker.js` to the repo (next to index.html).

**3. Apps Script:** in Code.gs, paste the App ID and the API Key into the two lines `ONESIGNAL_APP_ID` and `ONESIGNAL_API_KEY` → Cmd+S → **Deploy → Manage deployments → ✏️ → New version → Deploy**. You only paste them once; after that the script saves them on its own.

**4. On each phone (you and Martín):**
1. The app must be on the home screen **from Safari** (Share → Add to Home Screen), not through Shortcuts.
2. Open it from the icon → ⚙️ → **התראות** → **🔔 הפעלת התראות בטלפון הזה** → **Allow**.
3. Pick which notifications you want (the chips), then tap **📲 שלחו לי התראה לדוגמה**.

Requires iOS 16.4 or later. Reminders, budget alerts and fixed expenses are sent by the daily automation (⚙️ → התראות → הפעלת אוטומציה). The rest (new expense, task, meeting) are sent instantly.

## דברים שכדאי לדעת

- **הכניסה:** רק האימיילים שמוגדרים בהגדרות של האפליקציה (⚙️ ← אנחנו) יכולים להיכנס.
- **פגישות:** כל אחד קובע פגישות ביומן *שלו*, והשני מקבל הזמנה. רק מי שקבע יכול לבטל.
- **המיילים האוטומטיים:** יוצאים מהחשבון שבו הסקריפט רץ (שלך).
- **ההתחברות:** מתרעננת לבד בערך כל שעה. לפעמים זה הבהוב קצר של מסך.
- **שינוי בקוד:** משנים את הקבצים ב-GitHub (או Code.gs + New version ב-Apps Script).
