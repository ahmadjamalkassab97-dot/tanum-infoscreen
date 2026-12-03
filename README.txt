Tanum InfoScreen - säker uppdatering

1. Behåll Worker-bindingen INFO_KV kopplad till namespace TANUM_INFO.
2. Publicera worker.js som Worker-kod.
3. Öppna /admin, logga in och välj "Ladda ner säkerhetskopia".
4. Den nya säkerhetskopian innehåller både items och tanum_infoscreen_posts_v1 samt ticker.

VIKTIGT:
- Den här versionen skriver nya ändringar endast till items.
- Den raderar INTE den äldre nyckeln automatiskt.
- Om items finns och är en tom lista visas den som tom; äldre inlägg återuppstår inte från reservnyckeln.
- Radera inte TANUM_INFO-nyckeln manuellt. Kontrollera först den kompletta säkerhetskopian.
