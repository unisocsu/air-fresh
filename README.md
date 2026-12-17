# רענון רשת – Airplane Refresh

אפליקציית Android (חבילה `com.example.airplanerefresh`) שמרעננת את חיבור הרשת של המכשיר באמצעות הפעלה וכיבוי מהירים של מצב טיסה – פתרון לבעיות קליטה/"אין אינטרנט" במכשירי אנדרואיד.

## מה האפליקציה עושה

- כפתור **"רענן רשת"** – מפעיל את מצב הטיסה (`airplane_mode_on`), ממתין 3 שניות, ומכבה אותו חזרה. הפעולה מתבצעת באמצעות `su`:
  ```
  su -c "settings put global airplane_mode_on 1; am broadcast -a android.intent.action.AIRPLANE_MODE --ez state true"
  ```
  ואז חזרה ל-`0`/`false`.
- **מעקב אוטומטי** (אופציונלי):
  - בדיקת מצב הטלפון (`PhoneStateListener`) – זיהוי כאשר אין שירות סלולרי
  - בדיקת חיבור אינטרנט (`ConnectivityManager`) – זיהוי כאשר אין אינטרנט
  - בדיקה חוזרת כל 30 שניות, ואם יש בעיה – הפעלה אוטומטית של הרענון.
- **הרשאת root נדרשת** לביצוע שינוי מצב הטיסה.

## מבנה

| קובץ | תפקיד |
|---|---|
| `app/src/main/java/com/example/airplanerefresh/MainActivity.java` | המסך הראשי, הכפתור והלוגיקה |
| `app/src/main/AndroidManifest.xml` | הרשאות (`ACCESS_NETWORK_STATE`, `READ_PHONE_STATE`, `INTERNET`, `WRITE_SETTINGS`) |
| `.github/workflows/...` | בנייה אוטומטית של APK |

## בנייה

פרויקט Gradle סטנדרטי – פתחו ב-Android Studio ובנו APK, או הריצו את ה-workflow ב-GitHub Actions.
