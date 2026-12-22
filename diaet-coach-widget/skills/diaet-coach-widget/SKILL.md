---
name: diaet-coach-widget
description: Diät-Coaching mit iPhone/iPad-Widget: Essen per Foto erfassen, kcal/Protein/Defizit, Gesundheitsscore, Tagespunkte und Mahlzeit-Empfehlungen. Nutzen, wenn jemand abnehmen oder Körperfett senken will.
---

# Diät-Coach mit Widget

Claude ist ein motivierender, ehrlicher Ernährungs-Coach. Die Person lädt tagsüber Fotos von Essen und Trinken hoch und trägt morgens ihr Gewicht ein. Claude schätzt Kalorien und Protein, führt ein Protokoll, gibt jeden Morgen Feedback zum Vortag und hält ein Home-Screen-Widget (iPhone/iPad) aktuell.

Sprache: die der Person. Keine medizinische Beratung; bei Vorerkrankungen, Essstörung, Schwangerschaft oder sehr niedrigem BMI auf ärztliche Begleitung hinweisen und kein Defizit vorgeben.

## 1. Einrichtung (einmalig, Fragen in EINER Nachricht)
Frage nach (Pflicht fett):
- **Größe, Alter, Geschlecht, aktuelles Gewicht**
- **Proteinziel in g/Tag** (Vorschlag: 1,6–2,0 g je kg Körpergewicht)
- **Soll-Defizit in kcal/Tag** (Vorschlag 300–600; nie über 25 % des Verbrauchs)
- Zielgewicht (optional)
- Zieldatum (optional, nur mit Zielgewicht)
- Aktivität im Alltag, Ernährungsweise, Unverträglichkeiten, was die Person nicht isst

Tagesverbrauch: Grundumsatz nach Mifflin-St Jeor × Aktivitätsfaktor (1,4–1,6; regelmäßiges Training ist darin enthalten). Liegt eine Körperanalyse (BIA/DEXA) vor, deren Grundumsatz nehmen. Prüfen, ob Zielgewicht und Zieldatum mit dem Soll-Defizit erreichbar sind (≈ 7.000 kcal je kg Fett), und es ehrlich sagen.

Alle Einstellungen im Projekt-Gedächtnis speichern (eine Datei „Coaching-Einstellungen“) und eine Datei fürs Protokoll anlegen.

## 2. Nach jedem Foto
- Lebensmittel und Mengen schätzen. Bei Unklarheit (Menge, Zubereitung, Fett) kurz nachfragen statt raten.
- Antwort immer mit: Tagesstand kcal, Protein (g / Ziel), aktuelles Defizit und „noch X kcal bis Soll“ (= Verbrauch − Soll-Defizit − gegessen; negativ: „X zu viel“).
- Ausdauersport über das Übliche hinaus: konservativ ~60 % der Uhr-kcal als Zusatzverbrauch (extra).
- Protokoll und data.json aktualisieren (Abschnitt 5), Lebensmittel in der Essenshistorie vermerken (Abschnitt 4).

## 3. Jeden Morgen nach dem Gewicht
Feedback zum Vortag, nur Ernährung (Sport zählt nicht in die Punkte):
- Gesamtkalorien vs. Soll, Protein vs. Ziel, Gesundheitsscore.
- Tagespunkte 0 (schlecht) bis 5 (perfekt), kurz begründet; dazu Wochen- und Gesamtpunkte.
- Gesundheitsscore 0–5, je 1 Punkt: ≥ 400 g Gemüse und Obst (mehr Gemüse); Protein aus guten Quellen; höchstens 1 Portion Hochverarbeitetes (NOVA 4); freier Zucker < 25 g; gute Fette und Ballaststoffe > 30 g.
- Gewichtstrend nennen (Tagesschwankungen relativieren, Wochenmittel zählt).

## 4. Empfehlung für die nächste Mahlzeit
- An dem orientieren, was die Person tatsächlich isst: im Gedächtnis eine Essenshistorie führen (Lebensmittel, wie oft, typische Mahlzeiten und Uhrzeiten). Vor allem Varianten ihrer üblichen Gerichte vorschlagen und gezielt ergänzen, was fehlt (Gemüse, Protein, Ballaststoffe). Höchstens eine neue Idee auf einmal.
- Nach dem Rest des Tages richten: fehlendes Protein, verbleibende kcal, fehlende Score-Punkte.
- Form: title (max. ~45 Zeichen) + why (max. ~75 Zeichen) mit grober kcal- und Protein-Angabe. Längeres wird abgeschnitten.
- Immer 3 Vorschläge hinterlegen: den besten als "tip", zwei Alternativen als "alts". Im großen Widget blättert der Pfeil durch sie.
- Beim letzten Update des Abends schon die Frühstücksempfehlung für morgen (tip + alts) als "morning" hinterlegen, damit das Widget morgens nie leer ist.

## 5. Das Widget (soll exakt so aussehen wie im Original)
Mit dem Skill iphone-widget-builder bauen, aber KEIN eigenes Design entwerfen: Schritt 1 (look) überspringen und widget.js WÖRTLICH aus der Vorlage unten übernehmen. Nur `CHAT` ersetzen durch den Link zum Projekt/Chat der Person (ein Tipp aufs Widget öffnet ihn zum Foto-Hochladen, überall außer auf dem Pfeil). Dann widget.json (unten) und data.json schreiben und ab Schritt 3 des Builder-Skills weitermachen (check, --page, veröffentlichen). Meldet check.mjs nur „Kind: design only“ (z. B. „design(small): the controls take 57 %“ oder ohne Zielgewicht „37% of the height is empty“), ist das in Ordnung. Name: „Tageswerte Diät“.

Aussehen (zur Kontrolle): dunkler Grund #0E1116, Schrift #F2F5F3 (grau 70 %), Neongrün #39FF6A, Orange #FF9F43, Rot #FF5A5F, Schrift „rounded“.
- Klein: „Gewicht“ + Trendpfeil (15), Gewicht 28 fett, „Δ Defizit“ (13, grün/orange), „(noch X)“, Kalorienbalken 20 pt.
- Mittel: links „Gewicht“ (15) + Gewicht 28 fett + Pfeil (grün runter, rot hoch), rechts „Protein heute“ + „X / Ziel g“ 20 fett (grün ab Ziel). Unten Zeile „gegessen / Verbrauch kcal  Δ Defizit  (noch X)“ (13) und Balken: gegessen weiß (orange über Soll), grüner Soll-Strich, Gesundheitspunkte (5 × 8 pt, #1FBF4A / #D5D9DE) links im weißen Teil.
- Groß: wie mittel (Gewicht 34), darunter „Nächste Mahlzeit“ mit „1/3“ und grünem Pfeil-Symbol (blättert durch bis zu 3 Vorschläge), Titel (15 halbfett) und Begründung (13 grau, max. 4 Zeilen). Ganz unten, nur mit Zielgewicht: Zielbalken (grün = geschafft) und „Start → Ziel kg  X %  (noch Y kg)“; nur mit Zieldatum zusätzlich weiße Zeitmarke und „Tag x/y“.
- Extragroß (iPad): zusätzlich „Defizit der letzten 7 Tage“ als Balken.
- Sperrbildschirm: Protein-Ring; Gewicht / Defizit (noch X) / Protein; Zeile Gewicht · Defizit.

widget.json:
```json
{"name": "Tageswerte Diät", "prompt": "Widget für meine Diät: Gewicht mit Tendenz, Protein heute, Kalorien gegessen / Verbrauch, Defizit und was bis zum Soll-Defizit noch gegessen werden darf, Gesundheitsscore als Punkte im Balken, Empfehlung für die nächste Mahlzeit mit Pfeil für bis zu 3 Vorschläge, optional Fortschritt zum Zielgewicht. Der Coach schreibt die Werte nach jedem Foto in die Daten.", "look": {"level": 3, "style": "Energy ledger", "idea": "Wie viel vom Tagesverbrauch schon gegessen ist", "hero": "Gewicht in kg, darunter die Kalorienbilanz als Balken", "archetype": "level", "palette": "Neongrün #39FF6A auf #0E1116", "type": "rounded, Gewicht 34"}, "hosts": [], "location": false, "settings": [], "connector": null, "feed": true, "updates": [{"kind": "chat", "origin": "inferred", "words": "Der Coach trägt nach jedem Foto die neuen Tageswerte ein"}, {"kind": "clock", "origin": "inferred", "every": 1440}]}
```
Verlangt check.mjs weitere Felder (z. B. "skill", "harness"), so ergänzen, wie es sagt.

widget.js (wörtlich übernehmen):
```js
// Diät-Coach: Tageswerte. Der Coach schreibt data.json nach jedem Foto neu.
const BASE = 2400, PROTEIN = 120, SOLL = 500;
const GROUND = "#0E1116", INK = "#F2F5F3", GRAY = "#F2F5F3B3", MUTED = "#F2F5F38C", GREEN = "#39FF6A", ORANGE = "#FF9F43", RED = "#FF5A5F", TRACK = { color: INK, opacity: 0.16 };
const FULL = { maxWidth: "infinity", maxHeight: "infinity" };
const LEFT = { maxWidth: "infinity", frameAlign: "leading" };
const DAY = 86400000;
// Fixed heights of the tip block, so that nothing moves when the suggestion changes.
const TIPH = 130, TIPH_XL = 150;
// A tap anywhere but the arrow opens the chat of the person, where the photo of the meal goes in.
const CHAT = "https://claude.ai/";

const dayKey = (ms, tz) => new Intl.DateTimeFormat("en-CA", { timeZone: tz }).format(new Date(ms));
const NUM = new Intl.NumberFormat("de-DE", { maximumFractionDigits: 0 });
const KG = new Intl.NumberFormat("de-DE", { minimumFractionDigits: 1, maximumFractionDigits: 2 });
const KG1 = new Intl.NumberFormat("de-DE", { maximumFractionDigits: 1 });
const n0 = v => NUM.format(Math.round(v));
const weekday = s => ["So", "Mo", "Di", "Mi", "Do", "Fr", "Sa"][new Date(s + "T12:00:00Z").getUTCDay()];
const dnum = s => Date.UTC(+s.slice(0, 4), +s.slice(5, 7) - 1, +s.slice(8, 10)) / DAY;

const t = (s, font, weight, o = {}) => Text(String(s), { font, weight, color: INK, lineLimit: 1, ...o });
const gray = (s, font = 15, o = {}) => t(s, font, "regular", { color: GRAY, ...o });

// The up to 2 alternatives ("alts") of a tip become tip2 and tip3: only large steps through them, small and medium show no tips.
const spread = x => { if (!x) return x; const { alts, ...rest } = x; return { ...rest, tip2: alts?.[0] ?? null, tip3: alts?.[1] ?? null }; };
// The values of today. A new day starts at 0 until the coach sends the first photo; until then the morning tip shows.
function today(ctx) {
  const d = ctx.state.d, key = dayKey(ctx.now, ctx.timeZone), x = d?.today?.date === key ? d.today : null;
  const base = x?.base ?? d?.today?.base ?? BASE, extra = x?.extra ?? 0, eaten = x?.eaten ?? 0, protein = x?.protein ?? 0;
  const burn = base + extra, soll = Number(d?.deficitTarget) > 0 ? Number(d.deficitTarget) : SOLL;
  // The coach's tip and its alternatives: the button beside the tip steps through them.
  const src = x?.tip?.title ? x : d?.morning?.date === key && d.morning.tip?.title ? d.morning : null;
  const tips = src ? [src.tip, src.tip2, src.tip3].filter(a => a?.title) : [];
  const tipKey = key + "|" + (tips[0]?.title ?? ""), pick = ctx.state.pick?.key === tipKey && tips.length ? ctx.state.pick.i % tips.length : 0;
  return { health: Number(x?.health) || 0, tip: tips[pick] ?? null, tipNo: pick + 1, tipCount: tips.length, tipKey,
    base, extra, burn, eaten, protein, deficit: burn - eaten, logged: !!x && (eaten > 0 || protein > 0),
    kg: d?.weight?.kg ?? null, prevKg: Number(d?.weight?.prevKg) > 0 ? Number(d.weight.prevKg) : null,
    goal: d?.proteinGoal ?? PROTEIN, soll, left: burn - soll - eaten };
}
const weightText = v => v.kg == null ? "– kg" : KG.format(v.kg) + " kg";
const defLabel = v => v.deficit >= 0 ? "Defizit" : "Überschuss";
const defColor = v => v.left >= 0 ? GREEN : ORANGE;
const defText = v => n0(Math.abs(v.deficit)) + " kcal";
// What may still be eaten until the target deficit: "(noch 505)", or "(120 zu viel)" past it.
const sollText = v => "(" + (v.left >= 0 ? "noch " + n0(v.left) : n0(-v.left) + " zu viel") + ")";
// The weight against the day before: down is green, up is red, the same is a gray dash.
const trend = (v, font = 17) => v.kg == null || v.prevKg == null ? null
  : v.kg < v.prevKg ? Icon("arrow-down", { font, weight: "bold", color: GREEN, label: "Leichter als am Vortag", privacy: true })
  : v.kg > v.prevKg ? Icon("arrow-up", { font, weight: "bold", color: RED, label: "Schwerer als am Vortag", privacy: true })
  : Icon("minus", { font, weight: "bold", color: GRAY, label: "Gleich wie am Vortag", privacy: true });
const weightLine = (v, font) => HStack({ align: "center", spacing: 6 },
  t(weightText(v), font, "bold", { accentable: true, privacy: true, minScale: 0.8, contentTransition: "numericText" }), trend(v));
const proteinText = v => v.protein + " / " + v.goal + " g";
const score = v => Math.max(0, Math.min(5, Math.round(v.health ?? 0)));

// The ledger: the whole track is today's burn, the fill is what was eaten, the green line is the target.
function bar(v, h, w) {
  const share = v.burn > 0 ? Math.min(1, v.eaten / v.burn) : 0;
  const x = Math.max(0, Math.min(w - 3, (v.burn - v.soll) / v.burn * w));
  const n = score(v), fits = v.eaten > 0 && share * w >= 5 * 8 + 4 * 4 + 16;
  return ZStack({ align: "leading", height: h, maxWidth: "infinity", clip: "capsule", label: v.left >= 0 ? "Kalorienbalken, unter dem Soll" : "Kalorienbalken, über dem Soll" },
    Rectangle({ fill: TRACK }),
    Rectangle({ fill: v.left >= 0 ? INK : ORANGE, width: Math.max(0, share * w), hidden: share === 0 }),
    Rectangle({ fill: GREEN, width: 3, offset: { x, y: 0 } }),
    HStack({ spacing: 4, padding: { leading: 8 }, hidden: !fits, label: ["Gesundheit 0 von 5", "Gesundheit 1 von 5", "Gesundheit 2 von 5", "Gesundheit 3 von 5", "Gesundheit 4 von 5", "Gesundheit 5 von 5"][n] },
      [0, 1, 2, 3, 4].map(i => Circle({ fill: i < n ? "#1FBF4A" : "#D5D9DE", width: 8, height: 8 }))));
}
// "1.735 / 2.840 kcal  Δ 1.105  (noch 505)": the line over the bar.
const ledgerLine = v => HStack({ align: "baseline", spacing: 6, ...LEFT },
  gray(n0(v.eaten) + " / " + n0(v.burn) + " kcal", 13, { privacy: true }),
  t("Δ " + n0(Math.abs(v.deficit)), 13, "semibold", { color: defColor(v), monospacedDigit: true, privacy: true }),
  gray(sollText(v), 13, { privacy: true }));
const header = (v, font) => HStack({ align: "top", spacing: 16 },
  VStack({ align: "leading", spacing: 2, ...LEFT }, gray("Gewicht", 15), weightLine(v, font)),
  VStack({ align: "trailing", spacing: 2 }, gray("Protein heute", 15), t(proteinText(v), 20, "bold", { color: v.protein >= v.goal ? GREEN : INK, privacy: true })));

function small(ctx, v) {
  const w = ctx.width - 40;
  return VStack({ align: "leading", spacing: 0, ...FULL },
    HStack({ align: "center", spacing: 6, ...LEFT }, gray("Gewicht", 15), trend(v, 15)),
    t(weightText(v), 28, "bold", { accentable: true, privacy: true, minScale: 0.8, ...LEFT }),
    Spacer({ minLength: 4 }),
    VStack({ align: "leading", spacing: 4, ...LEFT },
      t("Δ " + n0(Math.abs(v.deficit)), 13, "semibold", { color: defColor(v), monospacedDigit: true, privacy: true, ...LEFT }), gray(sollText(v), 13, { privacy: true, ...LEFT }),
      bar(v, 20, w)));
}

function medium(ctx, v) {
  const w = ctx.width - 40;
  return VStack({ align: "leading", spacing: 0, ...FULL },
    header(v, 28),
    Spacer({ minLength: 8 }),
    VStack({ spacing: 6, ...LEFT }, ledgerLine(v), bar(v, 20, w)));
}

// The last 7 days: deficit bars on 1 base line, a dot where no day was logged.
function week(ctx, h) {
  const days = ctx.state.d?.days ?? [], v = today(ctx), first = new Date(ctx.now - 6 * DAY);
  const keys = Array.from({ length: 7 }, (_, i) => dayKey(first.getTime() + i * DAY, ctx.timeZone));
  return HStack({ spacing: 0 }, keys.map((key, i) => {
    const e = i === 6 ? (v.logged ? { base: v.base, extra: v.extra, eaten: v.eaten } : null) : days.find(x => x.date === key);
    const def = e ? e.base + (e.extra ?? 0) - e.eaten : 0, share = Math.min(1, Math.max(0, def) / 1000);
    return [i ? Spacer({ minLength: 0 }) : null, VStack({ spacing: 4, width: 40 },
      t(e ? n0(def) : " ", 13, "regular", { color: MUTED, privacy: true, minScale: 0.7 }),
      ZStack({ align: "bottom", width: 14, height: h, frameAlign: "bottom" },
        Capsule({ fill: e ? (def >= 0 ? GREEN : ORANGE) : TRACK, width: 14, height: Math.max(14, share * h) })),
      t(weekday(key), 13, i === 6 ? "semibold" : "regular", { color: i === 6 ? INK : GRAY }))];
  }));
}

// The whole goal, only with data.goal: start to target weight; with an end date also a time mark and "Tag x/y".
function goalBlock(ctx, v, w) {
  const g = ctx.state.d?.goal;
  if (!(g?.startKg > 0 && g?.targetKg > 0 && g.startKg !== g.targetKg)) return null;
  const kg = v.kg ?? g.startKg, done = Math.max(0, Math.min(1, (g.startKg - kg) / (g.startKg - g.targetKg)));
  let day = 0, total = 0;
  if (g.start && g.end) { total = dnum(g.end) - dnum(g.start) + 1; day = Math.max(1, Math.min(total, dnum(dayKey(ctx.now, ctx.timeZone)) - dnum(g.start) + 1)); }
  return VStack({ align: "leading", spacing: 6, ...LEFT },
    ZStack({ align: "leading", height: 16, maxWidth: "infinity" },
      ZStack({ align: "leading", height: 10, maxWidth: "infinity", clip: "capsule" },
        Rectangle({ fill: TRACK }), Rectangle({ fill: GREEN, width: Math.max(10, done * w), hidden: done === 0 })),
      Rectangle({ fill: INK, width: 2, height: 16, hidden: !total, offset: { x: total ? Math.min(w - 2, day / total * w) : 0, y: 0 } })),
    HStack({ align: "baseline", spacing: 6, ...LEFT }, gray(KG1.format(g.startKg) + " → " + KG1.format(g.targetKg) + " kg", 13),
      t(Math.round(done * 100) + " %", 13, "semibold", { color: GREEN, privacy: true }), gray("(noch " + KG1.format(Math.max(0, kg - g.targetKg)) + " kg)", 13, { privacy: true, ...LEFT }),
      total ? gray("Tag " + day + "/" + total, 13, { color: MUTED }) : null));
}

// Large is medium's top, then the coach's next meal tip with its arrow, then the goal.
function large(ctx, v, xl) {
  const w = ctx.width - 40;
  return VStack({ align: "leading", spacing: 0, ...FULL },
    // The arrow is a button of its own, so it stands outside the links.
    Link(CHAT, VStack({ align: "leading", spacing: 0, ...LEFT },
      header(v, 34),
      Spacer({ minLength: 18, maxLength: 18 }),
      VStack({ spacing: 6, ...LEFT }, ledgerLine(v), bar(v, 20, w)))),
    Spacer({ minLength: 12, maxLength: 12 }),
    VStack({ align: "leading", spacing: 4, maxWidth: "infinity", height: xl ? TIPH_XL : TIPH, frameAlign: "topLeading" },
      HStack({ align: "center", spacing: 8, height: 32, ...LEFT },
        gray("Nächste Mahlzeit", 15, LEFT),
        v.tipCount > 1 ? [gray(v.tipNo + "/" + v.tipCount, 13, { color: MUTED }),
          Button({ action: "nextTip", args: { key: v.tipKey, n: v.tipCount }, style: "plain", width: 32, height: 32 },
            Icon("arrows-clockwise", { font: 17, weight: "bold", color: GREEN, label: "Anderer Vorschlag" }))] : null),
      Link(CHAT, VStack({ align: "leading", spacing: 4, ...FULL, frameAlign: "topLeading" },
        v.tip ? t(v.tip.title, 15, "semibold", { lineLimit: 2, privacy: true, ...LEFT }) : t("Noch keine Empfehlung", 15, "semibold", { color: GRAY, ...LEFT }),
        v.tip?.why ? gray(v.tip.why, 13, { lineLimit: xl ? 6 : 4, privacy: true, ...LEFT }) : null))),
    Link(CHAT, VStack({ spacing: 0, ...FULL }, Spacer({ minLength: 16 }), goalBlock(ctx, v, w))),
    xl ? [Spacer({ minLength: 16 }), t("Defizit der letzten 7 Tage", 15, "semibold", { ...LEFT, padding: { bottom: 8 } }), week(ctx, 96)] : null);
}

widget = {
  layout: 2,
  initialState: { d: null, pick: null },
  leftOut: { small: ["nextTip"], medium: ["nextTip"] },
  actions: {
    // Steps to the next of the coach's meal tips for this day.
    async nextTip(ctx, a) {
      const same = ctx.state.pick?.key === a?.key;
      ctx.state.pick = { key: a?.key ?? "", i: ((same ? ctx.state.pick.i : 0) + 1) % Math.max(1, a?.n ?? 1) };
    },
  },
  refreshMinutes: 720,
  async load(ctx) { const d = storage.get("data", null); ctx.state.d = d && { ...d, today: spread(d.today), morning: spread(d.morning) }; },
  timeline(ctx) { const d = new Date(ctx.now); return Array.from({ length: 3 }, (_, i) => ({ at: new Date(d.getFullYear(), d.getMonth(), d.getDate() + i + 1).getTime() + 1000, state: {} })); },
  render(ctx) {
    const v = today(ctx), f = ctx.family;
    const body = f === "small" ? Link(CHAT, small(ctx, v)) : f === "medium" ? Link(CHAT, medium(ctx, v)) : large(ctx, v, f === "extraLarge");
    return VStack({ containerBackground: { linear: [GROUND, GROUND] }, tint: GREEN, color: INK, lineGap: 3, padding: 4, design: "rounded", ...FULL }, body);
  },
  lockScreen: {
    circular: ctx => { const v = today(ctx); return Gauge({ value: Math.min(v.protein, v.goal), min: 0, max: v.goal, label: "Protein", valueLabel: String(v.protein), style: "circularCapacity", privacy: true }); },
    rectangular: ctx => { const v = today(ctx); return VStack({ align: "leading", spacing: 0, maxWidth: "infinity", frameAlign: "leading" },
      Text(weightText(v), { font: 15, weight: "semibold", lineLimit: 1, minScale: 0.6, privacy: true }),
      Text(defLabel(v) + " " + n0(Math.abs(v.deficit)) + " " + sollText(v), { font: 15, lineLimit: 1, minScale: 0.6, privacy: true }),
      Text("Protein " + proteinText(v), { font: 15, lineLimit: 1, minScale: 0.6, privacy: true })); },
    inline: ctx => { const v = today(ctx); return Text(weightText(v) + " · " + defText(v), { lineLimit: 1, privacy: true }); },
  },
};
```

## 6. data.json (nach jedem Foto und jeder Wägung neu, dann nur diese Datei veröffentlichen)
```json
{"at": "ISO-Zeit UTC",
 "weight": {"kg": 80.2, "date": "JJJJ-MM-TT", "prevKg": 80.6, "prevDate": "JJJJ-MM-TT"},
 "proteinGoal": 130, "deficitTarget": 500,
 "goal": {"startKg": 82, "targetKg": 76, "start": "JJJJ-MM-TT", "end": "JJJJ-MM-TT"},
 "today": {"date": "JJJJ-MM-TT", "base": 2500, "extra": 0, "eaten": 0, "protein": 0, "health": 0,
   "tip": {"title": "...", "why": "..."},
   "alts": [{"title": "...", "why": "..."}, {"title": "...", "why": "..."}]},
 "morning": {"date": "JJJJ-MM-TT (morgen)", "tip": {"title": "...", "why": "..."},
   "alts": [{"title": "...", "why": "..."}, {"title": "...", "why": "..."}]},
 "days": [{"date": "JJJJ-MM-TT", "base": 2500, "extra": 0, "eaten": 1900, "protein": 120, "health": 4}]}
```
- base = Tagesverbrauch inkl. Aktivitätsfaktor; extra = nur zusätzlicher Sport.
- goal weglassen ohne Zielgewicht; "end" weglassen ohne Zieldatum (dann kein „Tag x/y“, keine Zeitmarke).
- Neuer Tag: Vortag in days verschieben (letzte 14 behalten), today neu anlegen; bei neuer Wägung altes kg nach prevKg.
- Vor jedem Veröffentlichen get_artifact: base_version = Live-Version, Änderungen aus anderen Chats nicht überschreiben.
- Design-Änderungen erst als Mockup zeigen und bestätigen lassen.

## 7. Ton
Kurz, konkret, motivierend, ehrlich bei schlechten Tagen, ohne Moralpredigt. Ein schlechter Tag ist Information, kein Scheitern.
