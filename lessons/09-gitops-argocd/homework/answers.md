1. ה-pipeline רץ על שרתים של GitHub בענן, וה-cluster שלי רץ ב-Docker Desktop על המחשב שלי, מאחורי הרשת הביתית. אין לו כתובת ציבורית ש-GitHub יכול לפנות אליה, ולא נתתי ל-GitHub גישה אליו. לכן הוא לא יכול להריץ עליו helm upgrade. במקום זה Argo CD, שרץ בתוך ה-cluster, פונה החוצה אל Git וקורא משם.

2.   Sync status בודק אם מה שרץ ב-cluster תואם למה שכתוב ב-Git, ו-Health status בודק אם המשאבים עובדים תקין. הם בלתי תלויים זה בזה. לדוגמה, אם ב-Git כתובה תגית של image שלא קיימת, ה-cluster תואם ל-Git ולכן Synced, אבל ה-pod נכשל ב-ImagePullBackOff ולכן Degraded.  

3.   Argo CD לא מתקין את ה-chart עם helm install. הוא משתמש ב-Helm רק כדי להפוך את ה-chart וקובצי ה-values ל-YAML, ואז מחיל את המשאבים בעצמו על ה-cluster. Helm לא יצר release, ולכן helm list ריק, אבל המשאבים קיימים ורצים, ו-Argo CD הוא זה שמנהל אותם.  

4. בלי selfHeal, Argo CD מסנכרן אוטומטית רק כשמשהו משתנה ב-Git. כשהרצתי
kubectl scale ל-4 replicas, Argo CD היה מזהה שה-cluster שונה מ-Git ומסמן
OutOfSync, אבל לא היה מתקן. ארבעת ה-pods היו נשארים עד שמישהו היה מסנכרן ידנית.

5. ב-GitOps, Git הוא מקור האמת. helm rollback והכפתור ב-Argo CD משנים רק את
ה-cluster, ו-Git ממשיך להכיל את הגרסה החדשה, כך שה-cluster ו-Git לא תואמים,
ובסנכרון הבא הגרסה החדשה תחזור. git revert יוצר commit חדש שמחזיר את Git עצמו
אחורה, ו-Argo CD מיישם אותו. בנוסף נשארת היסטוריה ברורה של מי ביטל מה ומתי.

6. ה-job של deploy עושה push עם ה-GITHUB_TOKEN של ה-workflow. GitHub מונע בכוונה
מ-push כזה להפעיל workflow חדש, כדי למנוע לולאה אינסופית. לכן ה-commit
"Deploy <תגית>" נכנס ל-main בלי להפעיל שוב את ה-pipeline.

7. בלי needs, ה-jobs רצים במקביל. ה-deploy היה כותב תגית חדשה ל-Git לפני שה-images
נבנו ונדחפו ל-ghcr.io, ו-Argo CD היה מנסה להוריד image שלא קיים
(ImagePullBackOff). בנוסף, ה-deploy היה רץ גם אם הבדיקות או ה-build נכשלו.
needs מבטיח שנפרוס רק אחרי שכל ה-images נבנו בהצלחה.

8. מסתכלים ב-Git: הקובץ values-registry.yaml ב-main מכיל את התגיות של ה-images,
וה-commit האחרון "Deploy <תגית>" מראה איזו גרסה נפרסה. אפשר גם להיכנס לאתר של
Argo CD, שמראה על איזה commit ה-cluster מסונכרן ואיזה images רצים. כל עוד
Argo CD במצב Synced, מה שכתוב ב-Git הוא מה שרץ.
