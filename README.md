# סקילז מושן גרפיקס לסוכני AI — קטלוג בעברית

שלושה סקילז open-source (רישיון MIT) למושן גרפיקס ואנימציה עם סוכן קוד כמו Claude Code או Codex, שנבדקו והותקנו אצל אלעד שילה ב־18.12.2026.

**חשוב:** זה קטלוג והפניות בלבד. הקוד לא מועתק לכאן — כל סקיל שייך ליוצרים שלו, ומתקינים אותו מהמקור הרשמי בקישורים למטה. הקומיט המצוין הוא הגרסה שהותקנה ונבדקה אצלנו.

## 1. bang-motion

מושן גרפיקס קולנועי בדפדפן במקום מצגת: עולם רציף אחד, מצלמה שזזה, טיפוגרפיה קינטית וחמישה סגנונות הסבר. התוצר הוא קובץ `index.html` אחד (HTML + CSS + GSAP, Three.js כשצריך), עם ייצוא MP4 אופציונלי בעזרת Node ו־ffmpeg. עובד עם Claude Code, Codex, Gemini CLI ו־Cursor. גרסה מותקנת: 1.19.0.

- מקור: https://github.com/bangtutorial/bang-motion
- קומיט מותקן: `c1aa65e921c970d858705fcb4a53a8294d1a4131`
- רישיון: MIT
- קרדיט: Bang Tutorial — https://youtube.com/bangtutorial

התקנה:

```bash
git clone https://github.com/bangtutorial/bang-motion
# העתיקו את התיקייה לתיקיית הסקילז של הסוכן שלכם, למשל:
cp -r bang-motion ~/.claude/skills/
```

## 2. claude-drawing

איור פרוצדורלי ב־83 סגנונות — צבעי מים, דיו, אוקיו־אה, ויטראז׳ ועוד — עם numpy ו־Pillow על CPU, בלי מודל תמונות. כולל GIF של הציור נבנה קו אחר קו, כמו יד של אמן.

- מקור: https://github.com/cloveric/claude-drawing-skill
- קומיט מותקן: `6af36dc717b63d6ddafb54d2eaa120cacd99ab4d`
- רישיון: MIT
- קרדיט: cloveric — https://github.com/cloveric

התקנה:

```bash
git clone https://github.com/cloveric/claude-drawing-skill
cp -r claude-drawing-skill ~/.claude/skills/claude-drawing
pip install -r ~/.claude/skills/claude-drawing/requirements.txt
```

## 3. huashu-art-motion

קטלוג סגנונות אמנות לאנימציה: 35–36 סגנונות, 9 דקדוקי הסבר, אנימציית Canvas ורינדור FFmpeg — מצבעי מים עד אמנות יפנית. שימו לב: תיעוד הסקיל בעיקר בסינית (יש README באנגלית).

- מקור: https://github.com/alchaincyf/huashu-art-motion
- קומיט מותקן: `ca7faa69ef7fd4e811a097ed4363d04810767157`
- רישיון: MIT
- קרדיט: alchaincyf (Huashu) — https://github.com/alchaincyf

התקנה:

```bash
git clone https://github.com/alchaincyf/huashu-art-motion
cp -r huashu-art-motion ~/.claude/skills/
```

## איך בוחרים

- סרטון הסבר או פרומו שזז כמו וידאו ולא כמו שקפים: **bang-motion**.
- איור בסגנון אמנותי שנבנה קו אחר קו: **claude-drawing**.
- אנימציה בסגנון אמנות היסטורי מתוך קטלוג רחב: **huashu-art-motion**.

## קרדיטים ורישיונות

כל שלושת הסקילז מופצים ברישיון MIT על ידי היוצרים שלהם: Bang Tutorial, cloveric ו־alchaincyf. הריפו הזה לא מכיל קוד שלהם, רק תיאור בעברית והפניות למקור. לשימוש, עדכונים ותרומה — לכו לריפוזיטוריז המקוריים ותנו כוכב.
