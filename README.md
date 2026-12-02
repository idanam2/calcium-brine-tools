# כלים לתמלחת קלציום

אתר אחד בעברית עם שלושה כלים לעבודה עם תמלחת קלציום, מותאם לטלפון, עם מצב בהיר וכהה ואפשרות להוסיף למסך הבית:

- **איזון בומה:** איך לערבב מיכלים ומים כדי להגיע לבומה יעד.
- **תיקון pH:** כמה סודה קאוסטית להוסיף לקוביה כדי להגיע ל-pH יעד.
- **מכונות:** לכל מכונה, נפח ובומה להשלמה (top-up) ומנת סודה קאוסטית.

קובץ HTML יחיד, בלי תלויות ובלי שרת: פותחים את `index.html` בדפדפן.

| איזון בומה | תיקון pH | מכונות |
|---|---|---|
| ![איזון בומה](docs/bome.png) | ![תיקון pH](docs/ph.png) | ![מכונות](docs/machines.png) |

**אתר חי:** https://idanam2.github.io/calcium-brine-tools/

קישור ישיר ללשונית: `#bome`, `#ph` או `#mach`.

## English

A single-file, mobile-friendly Hebrew web app with three tools for calcium brine: **Baumé balancing** (mixing tanks and water to reach a target Baumé), **pH correction** (caustic soda dose per cube) and **machines** (top-up volume and Baumé plus caustic dose for each machine). It has light and dark modes and can be added to a phone's home screen. No dependencies and no server.

## מבנה
- `index.html`: האתר המאוחד.
- `originals/`: שני המחשבונים המקוריים. קוד החישוב באתר המאוחד הועתק מהם ללא שינוי.
- `docs/`: תמונות מסך.
