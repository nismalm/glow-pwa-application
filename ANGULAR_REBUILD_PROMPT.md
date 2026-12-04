# Angular Rebuild Prompt — Glow (Daily Progress Tracker PWA)

Paste this entire prompt to rebuild the Glow app in Angular from scratch and deploy it live on Vercel.

---

## What you are building

**Glow** is a personal daily progress tracker PWA. It is a mobile-first single-page app (max-width 448px, centered) with 4 tabs: Dashboard, Water, Exercise, My Space. It uses Firebase (Firestore + Auth + FCM) for real-time data. The design is clean, minimal, warm — think Notion meets a wellness journal.

Do not use Angular Material. Do not use Bootstrap. Use only Tailwind CSS for all styling.

Use **Angular 17+** with standalone components throughout. No NgModules. Use Angular signals (`signal`, `computed`, `effect`) for reactive state in services. Use `@angular/animations` for all transitions. Use `inject()` in constructors.

---

## Step 1 — Scaffold

```bash
npm install -g @angular/cli
ng new glow --standalone --routing --style=css --skip-tests
cd glow
```

Install all dependencies:

```bash
npm install firebase date-fns lucide-angular @angular/pwa
npm install -D tailwindcss postcss autoprefixer @fontsource/inter
npx tailwindcss init
ng add @angular/pwa
```

---

## Step 2 — Tailwind config

**`tailwind.config.js`:**

```js
module.exports = {
  content: ['./src/**/*.{html,ts}'],
  theme: {
    extend: {
      colors: {
        bg: '#f5f3ef',
        card: '#ffffff',
        line: '#ececec',
        ink: { DEFAULT: '#1a1a1a', soft: '#6b6b6b', mute: '#a0a0a0' },
        accent: { DEFAULT: '#cdde3f', deep: '#a8b92f' },
        coral: '#ff7a6b',
        lilac: '#b8a4ff',
        sky: '#5ec8ff',
        water: { DEFAULT: '#2aa7ff', deep: '#1989e8' },
        ok: '#3ec97a',
        amber: '#ffb347',
      },
      fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
      boxShadow: {
        card: '0 2px 16px 0 rgba(0,0,0,0.07)',
        float: '0 8px 32px 0 rgba(0,0,0,0.12)',
      },
    },
  },
  plugins: [],
}
```

**`src/styles.css`:**

```css
@import '@fontsource/inter/400.css';
@import '@fontsource/inter/500.css';
@import '@fontsource/inter/600.css';
@import '@fontsource/inter/700.css';
@import '@fontsource/inter/800.css';
@import '@fontsource/inter/900.css';

@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --bg: #f5f3ef;
    --card: #ffffff;
    --ink: #1a1a1a;
    --ink-soft: #6b6b6b;
    --ink-mute: #a0a0a0;
    --line: #ececec;
    --accent: #cdde3f;
    --accent-deep: #a8b92f;
    --coral: #ff7a6b;
    --lilac: #b8a4ff;
    --sky: #5ec8ff;
    --water: #2aa7ff;
    --ok: #3ec97a;
  }

  * { -webkit-tap-highlight-color: transparent; box-sizing: border-box; }
  html { height: 100%; }
  body {
    position: fixed; top: 0; right: 0; bottom: 0; left: 0;
    overflow: hidden; margin: 0; padding: 0;
    background-color: #f5f3ef;
    font-family: 'Inter', system-ui, sans-serif;
    -webkit-font-smoothing: antialiased;
  }
  app-root { height: 100%; display: block; overflow: hidden; }
}
```

In `angular.json`, add `"src/styles.css"` to the styles array.

---

## Step 3 — Environment variables

**`src/environments/environment.ts`** and **`environment.prod.ts`**:

```ts
export const environment = {
  production: false, // true in prod
  firebase: {
    apiKey: 'REPLACE_WITH_YOUR_FIREBASE_API_KEY',
    authDomain: 'REPLACE_WITH_YOUR_AUTH_DOMAIN',
    projectId: 'REPLACE_WITH_YOUR_PROJECT_ID',
    storageBucket: 'REPLACE_WITH_YOUR_STORAGE_BUCKET',
    messagingSenderId: 'REPLACE_WITH_YOUR_MESSAGING_SENDER_ID',
    appId: 'REPLACE_WITH_YOUR_APP_ID',
  },
  vapidKey: 'REPLACE_WITH_YOUR_VAPID_KEY',
}
```

In **`environment.prod.ts`** use the same values but set `production: true` and replace `authDomain` at runtime with `window.location.hostname` (same behavior as the original — needed for iOS Safari ITP). You can handle this in `firebase.service.ts` by checking `!environment.production ? environment.firebase.authDomain : window.location.hostname`.

---

## Step 4 — Type models

**`src/app/models/models.ts`:**

```ts
export interface WaterLog { glasses: number; goal: number; completedAt?: Date }

export interface ExerciseLog {
  didWorkout: boolean; types: string[]; durationMin: number;
  intensity: 1|2|3|4|5; notes: string;
}

export type RitualId = 'study'|'read'|'meditate'|'gratitude'|'skincare'|'call'
export type Rituals = Record<RitualId, boolean>
export const DEFAULT_RITUALS: Rituals = {
  study: false, read: false, meditate: false,
  gratitude: false, skincare: false, call: false,
}

export interface DailyLog {
  date: string; water: WaterLog; exercise: ExerciseLog|null;
  rituals: Rituals; mood: 1|2|3|4|5|null;
}

export interface Streak { count: number; lastCompletedDate: string; best: number }

export interface WeekDay {
  day: string; water: number; exerciseMin: number;
  ritualsCompleted: number; mood: number|null; intensity: number|null;
}

export interface WeightEntry { date: string; kg: number }

export interface Task {
  id: string; title: string; dueAt: Date;
  color: 'coral'|'lilac'|'sky'|'accent';
  repeat: 'none'|'daily'|'weekly'; done: boolean;
}
```

---

## Step 5 — Firebase service

**`src/app/services/firebase.service.ts`** (providedIn: 'root'):

Initialize Firebase app, Auth (with `indexedDBLocalPersistence` + `browserLocalPersistence`), Firestore (with `persistentLocalCache` + `persistentMultipleTabManager`), and Messaging (check `isSupported()` first).

The `authDomain` must be `window.location.hostname` on deployed environments (not localhost) so Firebase's `/__/auth/iframe` is same-origin. iOS Safari ITP blocks cross-origin iframe storage.

Export `app`, `auth`, `db`, `messagingPromise` as readonly properties of the service.

---

## Step 6 — Auth service

**`src/app/services/auth.service.ts`** (providedIn: 'root'):

```ts
// Signals: user = signal<User|null>(null), loading = signal(true)
// Computed: clientId, displayName, avatarInitial

// On iOS (detect via navigator.userAgent or maxTouchPoints), use signInWithRedirect.
// On desktop, use signInWithPopup.
// On app init: call getRedirectResult() first (catches iOS redirect), then onAuthStateChanged.

// Methods: signInGoogle(), logout(), consumeRedirectResult()
```

Use `onAuthStateChanged` from Firebase Auth, update the `user` signal on each change.

---

## Step 7 — Store services (Signal-based)

Create one `@Injectable({ providedIn: 'root' })` service per domain. Use `signal()` for state, `computed()` for derived values, and regular methods for actions.

### WaterService
```ts
glasses = signal(0)
goal = signal(12)
hydrate(data: {glasses: number, goal: number})
increment()   // clamp to 20, call writeDaily, call goalHitService if === goal
decrement()   // clamp to 0, call writeDaily
setGlasses(n: number)
```

### ExerciseService
```ts
log = signal<ExerciseLog>({ didWorkout: false, types: [], durationMin: 0, intensity: 3, notes: '' })
hydrate(log: ExerciseLog | null)
setLog(log: ExerciseLog)   // updates signal and calls writeDaily
```

### RitualsService
```ts
rituals = signal<Rituals>({ ...DEFAULT_RITUALS })
dates = signal<Record<string, Rituals>>({})
hydrate(date: string, rituals: Rituals)
toggle(id: RitualId)   // toggles, calls writeDaily
completedCount = computed(() => Object.values(this.rituals()).filter(Boolean).length)
completedCountForDate(date: string): number
```

### MoodService
```ts
mood = signal<1|2|3|4|5|null>(null)
hydrate(mood: 1|2|3|4|5|null)
setMood(mood: 1|2|3|4|5)   // updates signal, calls writeDaily
```

### StreakService
```ts
count = signal(0); best = signal(0); lastCompletedDate = signal('')
hydrate(streak: Streak)
```

### WeightService
```ts
entries = signal<WeightEntry[]>([])
loaded = signal(false)
joinedDate = signal<string|null>(null)
setJoinedDate(d: string)
hydrateEntries(entries: WeightEntry[])
logWeight(kg: number)   // optimistic update keyed by date, calls writeWeight
todayEntry(): WeightEntry|null
isWeighInDay(): boolean   // every 7 days from joinedDate
```

### TasksService
```ts
tasks = signal<Task[]>([])
hydrate(tasks: Task[])
addTask(task: Task)   // optimistic add, calls writeTask
toggle(id: string)    // toggles done, calls toggleTask
tasksForDate(dateStr: string): Task[]
```

---

## Step 8 — Firestore sync service

**`src/app/services/firestore-sync.service.ts`** (providedIn: 'root'):

This service is the heart of the app. Initialize it once in the root component. It sets up all Firestore listeners and write bridges.

Implement everything from the original React `FirestoreSync` component:

1. **Midnight reset** — schedule a `setTimeout` to update `today` string at midnight so listeners re-subscribe.

2. **Profile init** — on first login, write user doc with `displayName`, `joinedDate`, `timezone`, `waterGoal: 12`, `preferences: { reminders: false, theme: 'light' }`. On existing users, read `joinedDate` and call `WeightService.setJoinedDate`.

3. **FCM silent registration** — if `Notification.permission === 'granted'`, get FCM token and save to `users/{uid}.fcmTokens` with `arrayUnion`.

4. **Daily log listener** — `onSnapshot` on `users/{uid}/dailyLogs/{today}`. Hydrates: WaterService, ExerciseService, RitualsService, MoodService.

5. **Streak listener** — `onSnapshot` on `users/{uid}/streaks/current`. Hydrates StreakService.

6. **Tasks listener** — `onSnapshot` on collection `users/{uid}/tasks`. Converts Firestore Timestamps to JS Dates. Hydrates TasksService.

7. **Weights listener** — `onSnapshot` on collection `users/{uid}/weights`. Doc id is the authoritative date (format `YYYY-MM-DD`). Coerce kg to Number. Filter invalid entries. Sort client-side by date. Hydrate WeightService.

8. **Write bridge — daily log** — debounced 500ms merge write to `users/{uid}/dailyLogs/{today}` with `serverTimestamp()`.

9. **Write bridge — streak** — run Firestore transaction when water goal is hit. Logic: if `lastCompletedDate === yesterday`, increment count, else reset to 1. Update `best` if new count exceeds it.

10. **Write bridge — tasks** — `setDoc` with merge for new tasks, `setDoc` with `{ done }` for toggles.

11. **Write bridge — weight** — `setDoc` with merge to `users/{uid}/weights/{date}`, includes `updatedAt: serverTimestamp()`.

12. **Listener error recovery** — on any listener error, wait 3s then re-subscribe (increment a `listenerKey` signal).

Unsubscribe all listeners on logout.

---

## Step 9 — Week data service

**`src/app/services/week-data.service.ts`** (providedIn: 'root'):

Query `users/{uid}/dailyLogs` where `date >= weekStart AND date <= today`, `orderBy date asc`. Return an observable or signal of `WeekDay[]` (7 entries, oldest first). Fill missing days with zeros. Day 6 (index) is today.

---

## Step 10 — Notifications service

**`src/app/services/notifications.service.ts`** (providedIn: 'root'):

```ts
async requestPermission(): Promise<boolean>
async getFCMToken(): Promise<string|null>
  // Register SW at '/firebase-messaging-sw.js' with scope '/firebase-cloud-messaging-push-scope'
  // Get token with vapidKey
scheduleNotification(title: string, dueAt: Date): void
  // Only for reminders within 2 hours; uses native Notification API
```

---

## Step 11 — Routing

**`src/app/app.routes.ts`:**

```ts
export const routes: Routes = [
  { path: '', loadComponent: () => import('./screens/dashboard/dashboard.component') },
  { path: 'water', loadComponent: () => import('./screens/water/water.component') },
  { path: 'exercise', loadComponent: () => import('./screens/exercise/exercise.component') },
  { path: 'myspace', loadComponent: () => import('./screens/myspace/myspace.component') },
  { path: '**', redirectTo: '' },
]
```

---

## Step 12 — Root app component

**`src/app/app.component.ts`** (standalone):

- Inject `AuthService`, `FirestoreSync`.
- Template: if `auth.loading()` show loading spinner. If `!auth.user()` show sign-in screen. Otherwise show the main layout.
- Main layout: `<div class="flex flex-col h-full max-w-md mx-auto bg-bg relative overflow-hidden">` with `<main class="flex-1 overflow-y-auto pt-6 pb-[116px]">` containing `<router-outlet>` and a `<app-tab-bar>` below.
- On init, call `authService.init()` which runs `consumeRedirectResult()` then subscribes to `onAuthStateChanged`.

**Loading screen:** centered spinner — `w-10 h-10 rounded-full border-4 border-accent border-t-transparent animate-spin` on a `bg-bg h-full flex items-center justify-center` div.

**Sign-in screen:**

```html
<div class="min-h-screen bg-bg flex flex-col items-center justify-center px-6">
  <!-- App icon: w-16 h-16 rounded-[20px] bg gradient #cdde3f→#a8b92f, text ✨, size text-3xl -->
  <!-- Title: text-[38px] font-black text-ink -->
  <!-- Subtitle: "Your daily progress, beautifully." text-ink-soft text-[15px] -->

  <div class="w-full max-w-sm bg-card rounded-[24px] p-6 shadow-card border border-black/[0.04]">
    <!-- "Welcome 👋" heading -->
    <!-- Google sign-in button: full width, flex row, Google SVG icon + "Continue with Google" -->
    <!-- On iOS: signInWithRedirect; on desktop: signInWithPopup -->
    <!-- Error message in coral if sign-in fails -->
  </div>

  <p class="text-[11px] text-ink-mute mt-6 text-center max-w-xs">
    Your data is stored privately and only accessible to you.
  </p>
</div>
```

The Google SVG icon paths (exact colors): path fill #4285F4 (G), #34A853 (check), #FBBC05 (left), #EA4335 (top).

---

## Step 13 — Tab bar component

**`src/app/components/tab-bar/tab-bar.component.ts`** (standalone):

```html
<nav class="fixed bottom-0 left-0 right-0 max-w-md mx-auto flex items-stretch backdrop-blur-xl bg-white/80 border-t border-line z-50"
     style="height: calc(72px + env(safe-area-inset-bottom)); padding-bottom: env(safe-area-inset-bottom);">
  <!-- 4 tabs: Home (/), Water (/water), Exercise (/exercise), My Space (/myspace) -->
  <!-- Each tab: flex-1, flex-col, items-center, justify-center, gap-1 -->
  <!-- Active tab: text-ink; inactive: text-ink-mute -->
  <!-- Active pill behind icon: w-12 h-8 rounded-full bg-accent -->
  <!-- Icons from lucide-angular: Home, Droplets, Dumbbell, Sparkles; size 20 -->
  <!-- Label: text-[11px] font-medium -->
</nav>
```

Use `RouterLinkActive` with `[routerLinkActiveOptions]="{ exact: true }"` for the home tab.

---

## Step 14 — Week strip component

**`src/app/components/week-strip/week-strip.component.ts`** (standalone):

Inputs: `isDoneFn: (offset: number) => boolean`, `selectedOffset: number` (default 0), output `selectOffset: EventEmitter<number>`.

Shows last 7 days, oldest left (offset -6) to today (offset 0). Layout:

```html
<div class="grid grid-cols-7 gap-1 bg-card rounded-[20px] p-2.5 shadow-card border border-black/[.03] mb-4">
  <!-- For each day: -->
  <!-- Day letter (EEEEE format): text-[10px] font-bold uppercase, text-ink if selected else text-ink-mute -->
  <!-- Circle w-7 h-7 rounded-full border-2: -->
  <!--   today+selected: bg-accent border-accent text-[#1a2a00] -->
  <!--   past+selected: bg-ink border-ink text-white -->
  <!--   past+done (not selected): bg-ink/60 border-ink/60 text-white, show ✓ -->
  <!--   default: border-line text-ink-soft, show date number -->
</div>
```

---

## Step 15 — Dashboard screen

**`src/app/screens/dashboard/dashboard.component.ts`** (standalone):

Inject: WaterService, ExerciseService, RitualsService, StreakService, AuthService, WeightService, WeekDataService, Router.

Template sections (in order):

### 1. Greeting header
- Detect hour: `< 12` "Good morning", `< 17` "Good afternoon", else "Good evening"
- `Hi, {displayName} ✨` — text-[28px] font-black
- Date string: `Wednesday, July 23 · Let's make today count` — text-[14px] text-ink-soft
- Avatar circle top-right: `w-11 h-11 rounded-full`, gradient `#ffd3c9 → #ffb0a0`, letter in `#7a2e21`, font-black
- Logout button below avatar: text-[10px] font-semibold text-ink-mute, on click call `authService.logout()`

### 2. Daily quote card
Background: `linear-gradient(135deg, #111 0%, #2a2a2a 100%)`, rounded-[22px], p-[18px].
Decorative circle: absolute -right-5 -top-5 w-[120px] h-[120px] rounded-full bg-accent opacity-25.
Quote text: white text-[15px] leading-snug font-medium, `"{quote}"`.
Attribution: `— A love note from today`, text-white/70 text-[12px].

The `getDailyQuote()` function rotates through these 30 quotes by day-of-year:
> "You are doing something incredible, one small step at a time. 💛",
> "Every small win counts. You're building something beautiful. ✨",
> "Progress, not perfection. You're doing amazing. 🌱",
> "Today is a fresh start. Make it yours. ☀️",
> "Small steps every day. That's how mountains are moved. 💪",
> "You showed up today. That's already a win. 🎉",
> "Be gentle with yourself. You're doing your best. 🌸",
> "One sip, one step, one breath at a time. You've got this. 💧",
> "Your consistency is your superpower. Keep going. 🔥",
> "Rest is productive too. Honor what your body needs. 🧘",
> "You're not just surviving — you're thriving. ✨",
> "Celebrate the little things. They become the big things. 🎊",
> "Today you're one step closer to who you're becoming. 💫",
> "You are worthy of every good thing heading your way. 💖",
> "The fact that you're trying makes you extraordinary. 🌟",
> "Breathe. You're right where you need to be. 🍃",
> "Strong body, calm mind, grateful heart. That's you. 💚",
> "Every healthy choice is an act of self-love. 🌺",
> "You don't have to be perfect. You just have to show up. ✨",
> "Hydrate, move, rest, repeat. You've got this formula down. 💧",
> "Your future self is cheering you on right now. 🙌",
> "Today's effort is tomorrow's strength. Keep building. 🏗️",
> "Slow progress is still progress. Don't stop. 🌊",
> "You are the author of your own wellness story. 📖",
> "Start where you are. Use what you have. Do what you can. ✨",
> "Even the smallest habit, done consistently, changes everything. 🌿",
> "You're doing better than you think. Believe it. 💛",
> "Kindness to yourself is where all growth begins. 🌸",
> "Drink water. Take walks. Rest well. Repeat forever. 💙",
> "On the hard days, showing up is the whole achievement. 🥇"

### 3. Stat grid (2x2)
Each card: `bg-card rounded-[20px] p-4 shadow-card border border-black/[0.03] relative overflow-hidden`.
Blob: `absolute -right-2.5 -bottom-2.5 w-[70px] h-[70px] rounded-full opacity-50`.

| Card | Value | Trend | Blob gradient |
|---|---|---|---|
| WATER | `{glasses} / {goal}` | "N glasses to go" or "✓ Goal hit!" | `radial-gradient(circle at 30% 30%, #bfe5ff, #5ec8ff)` |
| MOVEMENT | `{durationMin} min` or "Rest day" | "▲ Great session!" or "🛌 Recovery counts" | `radial-gradient(circle at 30% 30%, #ffd8d1, #ff9a86)` |
| MY SPACE | `{completed} / 6` | "N more to go" or "✓ All done!" | `radial-gradient(circle at 30% 30%, #e3d9ff, #b8a4ff)` |
| STREAK | `{count} day(s)` | "▲ Personal best!" or "Best: N days" | `radial-gradient(circle at 30% 30%, #e6f5a6, #cdde3f)` |

Label: text-[12px] text-ink-soft font-semibold. Value: text-[26px] font-black. Trend: text-[11px] text-ok font-semibold.

### 4. Weekly bar chart

Use `ng2-charts` (wraps Chart.js) or build a custom SVG bar chart. Show 7-day grouped bar chart. 3 datasets: Water (glasses, `#2aa7ff`), Exercise (minutes, `#ff7a6b`), My Space (rituals count, `#b8a4ff`). X-axis: 3-letter day names. Y-axis: numbers. Replace today's data (index 6) with live store values. Show a legend below with color dots. Card wrapper: `bg-card rounded-[22px] p-[18px] shadow-card border border-black/[0.03] mb-3.5`. Height: 160px.

### 5. Weight section (WeightComponent)

Show after the weekly chart. Two sub-sections:

**Weigh-in prompt** (only when no entry for today AND `loaded === true`):
- Card with `🏋️` icon, "Time to weigh in!" heading
- Text: "Log your weight anytime — though logging every 7 days is where the real trends show up."
- Input row: number input with "kg" suffix, Save button (bg-ink text-white rounded-2xl)
- Validate: 20 to 300 kg
- On save: call `weightService.logWeight(value)`

**Weight history line chart** (when `entries.length > 0`):
- Use ng2-charts LineChart or SVG custom chart
- Show all entries, x-axis: `MMM d` format
- Line: stroke `#a8b92f`, strokeWidth 2.5, dots filled `#a8b92f`
- Below title show: latest kg, and total change with color: negative = text-ok (green), positive = text-coral, zero = text-ink-mute
- Height: 140px

### 6. Today's rings

Four SVG rings using a 36x36 viewBox, r=15, circumference=94.25. One each for Water, Exercise, My Space, Overall (average of the three). Colors: `#2aa7ff`, `#ff7a6b`, `#b8a4ff`, `#a8b92f`. Each has % text in center (font-extrabold text-[13px]) and label below (text-[11px] text-ink-soft).

### 7. CTA banner

Gradient card `linear-gradient(135deg, #cdde3f 0%, #a8b92f 100%)` rounded-[22px] p-[18px] flex row items-center justify-between.
- If glasses < goal: "N glasses to go! 💧" or "One last glass! 💧", subtitle mentions streak. Black "Open" button navigating to /water.
- If goal met: "Water goal smashed! 🎉", subtitle praises streak. 🌟 emoji.
- Text colors: `#1a2a00` and `#1a2a00/80`.

---

## Step 16 — Water screen

**`src/app/screens/water/water.component.ts`** (standalone):

Inject: WaterService, StreakService, WeekDataService.

Local state: `selectedOffset = 0` (0 = today, negative = past day). When offset !== 0, show read-only view for that past day.

Layout:
```
h1 "Stay Hydrated" text-[22px] font-black mb-4
<app-week-strip> with isDone callback and selectedOffset
[If past day selected: "📅 Viewing Monday, Jul 21" label + "Back to today" button]
<app-water-hero> with glasses, goal, showConfetti, readOnly
[If today: Remove / Add buttons]
Daily goal card with streak badge
```

**Confetti:** when glasses goes from < goal to === goal (today only), show confetti for 2 seconds. Implement as 30 colored squares scattered with CSS animations (keyframes: y up, fade out, rotate). Colors: `#cdde3f`, `#ff7a6b`, `#b8a4ff`, `#5ec8ff`, `#ffb347`. Use `@angular/animations` or CSS keyframes.

### WaterHeroComponent (standalone)

Inputs: `glasses`, `goal`, `showConfetti`, `readOnly`, output `setGlasses: EventEmitter<number>`.

Sections:
1. **Header row**: "Progress" label (text-[11px] font-bold text-ink-mute uppercase), percentage (text-[44px] font-black, animate scale 1→1.08→1 on change), goal/glasses count. Badge (top-right): pill with label+color depending on progress (see below).
2. **BodyFigure**: SVG female silhouette, 120px × 260px display. Water fills from bottom as percentage of goal. Overflow turns fill lime-green.
3. **Vertical slider** (today only): positioned absolute right-1.5 top-1.5 bottom-1.5, 10px wide, lets user drag to set glasses count.
4. **Glass grid**: `GOAL` number of small rectangles in a 5-column grid. Filled = bg-accent, empty = bg-[#f1efe9].
5. **Motivator**: "Let's hydrate ✨" / "Keep sipping 💧" / etc. based on progress.

Badge logic:
- 0 glasses: "Let's begin" bg-[#f1efe9] text-ink-soft
- < half goal: "Great start" bg-blue-50 text-water
- < goal: "Keep going!" bg-ok/10 text-ok
- === goal: "✓ Goal hit" bg-ok/10 text-ok
- > goal: "🔥 Legend" bg-accent/20 text-[#6a7400]

### BodyFigure SVG

The exact female body silhouette SVG path (copy verbatim, it is long):

ViewBox: `-50 -40 734 1538`

Female body path `d` value (copy exactly from source — it is ~4000 characters):
```
m 373.53,205.88 c -0.45333,0.42667 -0.81,0.91667 -1.07,1.47 -3.29333,7.06 -7.28,13.70667 -11.96,19.94 -2.14,2.84667 -4.41,5.19333 -6.81,7.04 -0.36158,0.27621 -0.53584,0.73316 -0.45,1.18 0.43333,2.3 0.96,4.58667 1.58,6.86 7,25.46 37.78,29.15 59.68,31.39 6.10667,0.62 12.19667,1.61 18.27,2.97 7.96,1.77333 14.17,3.97667 18.63,6.61 14.63,8.62 23.15,23.99 26.24,40.5 3.70667,19.74 5.03,39.49 3.97,59.25 -0.0526,0.96072 0.11501,1.92175 0.49,2.81 1.62,3.77333 3.20667,7.65 4.76,11.63 6.18,15.8 10.13333,32.57333 11.86,50.32 1.18,12.12 1.68,23.92667 1.5,35.42 -0.02,1.29333 0.40333,2.43333 1.27,3.42 17.89,20.25 33.57,44.36 41.14,69.73 2.5,8.36667 5.17333,17.90333 8.02,28.61 4.34,16.3 12.18,33.04 22.68,47.08 3.98,5.31333 7.70667,10.38667 11.18,15.22 0.59333,0.83333 1.35333,1.58333 2.28,2.25 0.28,0.2 0.59,0.3 0.93,0.3 4.22667,-0.0133 8.26333,1.50667 12.11,4.56 6.02,4.78 12.17,10.11667 18.45,16.01 1.51,1.42 3.29,2.63 5.25,3.29 9.2,3.11 19.48,8.17 17.09,19.99 -0.32,1.61 -1.49,2.31 -3.05,2.48 -4.18667,0.46 -8.50667,-0.5 -12.96,-2.88 -4.75333,-2.53333 -8.58667,-4.99667 -11.5,-7.39 -0.55333,-0.45333 -1.12667,-0.48 -1.72,-0.08 l -0.24,0.16 c -0.30375,0.208 -0.35544,0.63562 -0.11,0.91 5.52667,6.25333 9.60333,12.61667 12.23,19.09 4.1,10.08667 7.07333,20.87333 8.92,32.36 0.56667,3.52 0.71667,7.10333 0.45,10.75 -0.34667,4.75333 -3.07,6.62333 -8.17,5.61 -0.77333,-0.16 -1.02333,0.13 -0.75,0.87 0.75333,2.03333 1.44333,4.07 2.07,6.11 1.56,5.04667 -0.2,8.07 -5.28,9.07 -3.49,0.69 -5.42,-2.17 -7.04,-4.75 -0.35421,-0.55015 -1.1808,-0.475 -1.43,0.13 -1.26667,3.16 -3.75333,4.66 -7.46,4.5 -2.69,-0.11 -4.64,-2.56 -5.81,-4.72 -1.54,-2.84667 -3.06,-5.96667 -4.56,-9.36 -0.72,-1.63333 -1.17,-1.56 -1.35,0.22 -0.04,0.44667 -0.04,0.88667 0,1.32 0.0506,0.45209 -0.0911,0.90266 -0.39,1.24 -6.1,6.88 -17.12,-14.55 -18.83,-18.14 -5.52,-11.58 -10.07333,-23.92333 -13.66,-37.03 -2.86,-10.44 -5.67667,-21.13333 -8.45,-32.08 -1.38,-5.43 -3.45,-10.62 -6.82,-15.28 -15.64,-21.66 -32.51,-41.59 -48.94,-62.08 -10.83333,-13.5 -19.95333,-26.60333 -27.36,-39.31 -4.35333,-7.44667 -7.92667,-14.98 -10.72,-22.6 -2.62,-7.14 -4.03667,-14.75667 -4.25,-22.85 -0.06,-2.17 -1.76,-6 -3.08,-8.08 -1.58667,-2.49333 -2.99,-5.05667 -4.21,-7.69 -7.74667,-16.80667 -13.65,-34.53333 -17.71,-53.18 -1.79333,-8.22 -2.94,-15.92 -3.44,-23.1 -0.02,-0.26 -0.0933,-0.50333 -0.22,-0.73 -0.27333,-0.50667 -0.47333,-0.48 -0.6,0.08 -1.26667,5.63333 -3.42667,10.71333 -6.48,15.24 -1.95,2.89 -4.68,5.3 -7.05,7.94 -1.00667,1.12667 -1.63667,2.41333 -1.89,3.86 -0.28667,1.63333 -0.44,3.18667 -0.46,4.66 -0.32667,32.01333 -1.04333,63.59667 -2.15,94.75 -0.1,2.86 0.11,5.76 0.63,8.7 0.94,5.33 4.48,9.32 7.59,13.42 28.13,37.13 39.68,83.8 42.02,130.13 1.55333,30.82667 0.26333,61.91 -3.87,93.25 -3.72667,28.26 -8.91333,56.45333 -15.56,84.58 -6.84667,28.98667 -14.71333,57.40667 -23.6,85.26 -1.72,5.39333 -3.00667,10.55333 -3.86,15.48 -2.69333,15.53333 -4.80333,30.7733 -6.33,45.72 -0.42667,4.1533 -0.60333,7.9733 -0.53,11.46 0.0667,3.3133 0.56667,6.8767 1.5,10.69 5.34,21.8067 9.62333,42.4733 12.85,62 1.64667,9.9467 2.82333,20.4633 3.53,31.55 1.09333,17.08 -0.91667,33.71 -6.03,49.89 -4.02,12.69 -10.84,31.49 -15.29,47.24 -5.78,20.44 -10.58667,41.91 -14.42,64.41 -0.91333,5.3467 -1.38,10.3533 -1.4,15.02 -0.0267,5.0533 -0.14333,10.22 -0.35,15.5 -0.12,3.09 0.5,6 1.74,8.88 2.88,6.73 5.31,15.28 2.81,22.38 -2.82,8 4.32,16.54 8.4,22.9 3.28,5.1067 5.71,10.0833 7.29,14.93 1.9,5.85 8.39,13.01 13.6,16.02 5.4,3.11 7.35,6.81 7,13.31 -0.24,4.33 -3.01,4.97 -6.62,5.27 -7.24,0.5933 -14.49333,1.0133 -21.76,1.26 h -26.32 c -6.06667,-0.1867 -12.12,-0.4867 -18.16,-0.9 -3.61333,-0.2533 -5.87,-0.5367 -6.77,-0.85 -6.82,-2.36 -6.74,-17.36 -6.44,-23.15 0.40667,-8.0133 1.49333,-15.8467 3.26,-23.5 1.32,-5.74 2.15,-11.64 2.97,-17.44 0.64,-4.61 0.34,-9.01 0.02,-13.63 -0.32667,-4.6333 -0.007,-9.1933 0.96,-13.68 0.27333,-1.26 0.40667,-2.6733 0.4,-4.24 -0.12,-20.3133 -0.66333,-40.95 -1.63,-61.91 -0.51333,-11.08 -1.24333,-21.3933 -2.19,-30.94 -0.24667,-2.4467 -0.48333,-4.12 -0.71,-5.02 -2.64,-10.4267 -4.75,-19.4267 -6.33,-27 -5.83,-28 -8.22,-56.65 -5.12,-86.07 0.81,-7.69 2.63,-17.18 3.77,-25.59 0.82,-6.0933 1.79667,-12.4767 2.93,-19.15 1.72667,-10.1533 2.95333,-19.9667 3.68,-29.44 0.24667,-3.2667 0.18667,-7.8433 -0.18,-13.73 -0.8,-12.77 -0.72,-25.5 -0.94,-38.64 -0.08,-4.77 0.66,-9.26 -0.1,-14.08 -1.01,-6.35 -1.99,-12.68 -2.63,-19.09 -1.76,-17.5 -3.09333,-31.96333 -4,-43.39 -2.92,-36.9 -4.94333,-71.84333 -6.07,-104.83 -0.62,-18.13333 -0.83,-32.25333 -0.63,-42.36 0.23,-11.76 0.52,-22.64 2.96,-33.39 0.3,-1.31 1.07,-2.44 1.58,-3.7 0.21633,-0.51724 -0.21543,-1.07235 -0.77,-0.99 -5.92,0.89333 -11.68667,0.89 -17.3,-0.01 -0.50066,-0.0855 -0.88038,0.44258 -0.64,0.89 1.22,2.32667 2.01,4.64 2.37,6.94 0.99333,6.25333 1.60667,12.63 1.84,19.13 0.87,24.2 0.11,49.22 -1.04,73.76 -1.77333,37.8 -4.43667,76.32667 -7.99,115.58 -0.87333,9.67333 -2.03333,19.13333 -3.48,28.38 -0.55333,3.52667 -0.79667,7.11333 -0.73,10.76 0.2,11.4933 0.0733,23.2633 -0.38,35.31 -0.37,9.95 -1.13,19.25 -0.15,28.95 0.70667,7.04 1.66,14.1833 2.86,21.43 1.86,11.23 3.05,20.33 4.64,30.47 1.44,9.1533 2.34667,15.75 2.72,19.79 1.86,19.88 1.4,39.8167 -1.38,59.81 -2,14.42 -4.83333,28.62 -8.5,42.6 -1.35333,5.1667 -2.25667,9.95 -2.71,14.35 -0.58,5.6133 -1.02,11.07 -1.32,16.37 -1.40667,25.2467 -2.17333,50.6367 -2.3,76.17 -0.007,1.0667 0.1,2.0967 0.32,3.09 0.94,4.1867 1.30667,7.6833 1.1,10.49 -0.4,5.5 -0.49667,10.37 -0.29,14.61 0.18,3.78 1.45333,11.2467 3.82,22.4 2.32,10.94 3.14,21.2167 2.46,30.83 -0.23,3.23 -0.99,6.23 -2.37,9.18 -1.12,2.4067 -3.07,3.7633 -5.85,4.07 -6.41333,0.72 -12.86333,1.1733 -19.35,1.36 h -32.5 c -6.38667,-0.3133 -12.76333,-0.75 -19.13,-1.31 -2.99,-0.26 -5.8,-0.23 -6.38,-3.95 -0.89,-5.79 0.46,-11.19 5.65,-14.03 3.87333,-2.1133 7.71,-5.6967 11.51,-10.75 1.39333,-1.8467 2.39,-3.6933 2.99,-5.54 2.15,-6.58 6.15,-14.18 10.8,-20.3 3.01333,-3.9733 4.75333,-8.46 5.22,-13.46 0.14667,-1.5867 -0.03,-3.33 -0.53,-5.23 -2.08,-7.87 0.88,-16.6 4.1,-23.94 0.75,-1.74 0.92,-4.92 0.84,-6.79 -0.22,-5.6333 -0.35667,-11.2933 -0.41,-16.98 -0.0333,-4.0267 -0.50667,-8.5367 -1.42,-13.53 -4.55,-24.93 -9.62,-49.15 -17.21,-73.21 -3.40667,-10.7933 -7.04667,-21.86 -10.92,-33.2 -6.66667,-19.4867 -9.09333,-39.4767 -7.28,-59.97 1.06667,-11.9667 2.67667,-23.9133 4.83,-35.84 3.06667,-17.02 6.78333,-34.3733 11.15,-52.06 1.02,-4.14 1.58,-7.7567 1.68,-10.85 0.11333,-3.6133 -0.0567,-7.4867 -0.51,-11.62 -1.76667,-16.2533 -4.03333,-32.40667 -6.8,-48.46 -0.41333,-2.42 -0.96667,-4.71 -1.66,-6.87 -9.93333,-30.95333 -19.14,-64.33 -27.62,-100.13 -1.60667,-6.76 -3.05667,-13.43 -4.35,-20.01 -3.02667,-15.4 -5.79667,-32.35667 -8.31,-50.87 -4.47333,-32.97333 -6.08,-64.13333 -4.82,-93.48 1.96,-45.94 12.04,-90.97 37.47,-128.29 2.24,-3.3 4.7,-6.4 7.12,-9.46 4.15,-5.26 5.95,-10.32 5.77,-16.87 -0.93333,-32.91333 -1.63667,-65.25667 -2.11,-97.03 -0.03,-1.94 -0.52,-3.58 -0.98,-5.42 -0.33333,-1.32 -0.91,-2.49333 -1.73,-3.52 -2.11,-2.64 -4.96,-4.81 -6.7,-7.55 -2.83333,-4.43333 -4.92333,-9.26 -6.27,-14.48 -0.44667,-1.74 -0.80333,-1.72333 -1.07,0.05 -0.21,1.4 -0.01,2.99 -0.19,4.42 -3.26,25.04 -10.27667,49.07667 -21.05,72.11 -2.51,5.36 -6.73,10.25 -7.04,16.61 -0.88,17.8 -8.25,33.44 -17.63,48.71 -6.92667,11.28 -14.61,22.25333 -23.05,32.92 -2.86667,3.61333 -5.78667,7.31667 -8.76,11.11 -0.48667,0.62 -1.03,1.17667 -1.63,1.67 -0.61333,0.50667 -1.13,1.1 -1.55,1.78 -0.54667,0.9 -1.16333,1.77 -1.85,2.61 -12.59,15.4 -25.29,30.72 -36.86,46.89 -5.45,7.62 -7.87,18.03 -9.84,26.83 -3.593333,16.11333 -8.14,31.19333 -13.64,45.24 -2.493333,6.38667 -5.346667,12.43 -8.56,18.13 -1.8,3.2 -10.72,18.37 -15.54,12.26 -0.68,-0.86 -0.25,-2.07 -0.49,-3.02 -0.326667,-1.25333 -0.753333,-1.28667 -1.28,-0.1 -1.83,4.14 -5.34,14.31 -10.67,14.48 -3.546667,0.10667 -5.953333,-1.43333 -7.22,-4.62 -0.209662,-0.51969 -0.897493,-0.62508 -1.24,-0.19 -0.76,0.94667 -1.49,1.90333 -2.19,2.87 -2.2,3.05 -6.34,2.41 -9.1,0.4 -3.57,-2.59 -0.63,-10.37 0.9,-13.45 0.236418,-0.45407 -0.157897,-0.97982 -0.66,-0.88 -2.81,0.51 -6.84,0.27 -7.75,-3 -1.3,-4.73 -0.81,-9.94 0.05,-14.85 1.773333,-10.17333 4.316667,-19.64333 7.63,-28.41 3.18,-8.41333 7.573333,-15.49667 13.18,-21.25 0.322884,-0.3286 0.340328,-0.84758 0.04,-1.19 -0.293333,-0.34 -0.703333,-0.50667 -1.23,-0.5 -0.278815,6e-5 -0.546543,0.0916 -0.76,0.26 -4.246667,3.34667 -9.05,6.25667 -14.41,8.73 -1.546667,0.70667 -3.236667,1.18333 -5.07,1.43 -3.24,0.44 -7.32,1.02 -8.34,-3.06 v -5.04 c 1.89,-8.36 10.71,-11.9 18.05,-14.48 1.214197,-0.42225 2.32994,-1.08557 3.28,-1.95 4.853333,-4.38 9.59,-8.60667 14.21,-12.68 4.72,-4.16 11.45,-9.69 17.55,-8.89 0.42,0.0533 0.796667,-0.0467 1.13,-0.3 0.92,-0.7 1.69,-1.49333 2.31,-2.38 2.833333,-4.10667 5.91,-8.36 9.23,-12.76 3.766667,-4.99333 6.703333,-9.25 8.81,-12.77 6.546667,-10.92667 11.606667,-22.59667 15.18,-35.01 2.026667,-7.06667 3.946667,-14.08667 5.76,-21.06 5.72,-22.05333 15.62667,-42.48333 29.72,-61.29 4.66,-6.22 9.65667,-12.45667 14.99,-18.71 0.39308,-0.46353 0.60294,-1.054 0.59,-1.66 -0.28,-12.94667 0.27,-25.82667 1.65,-38.64 2.22667,-20.61333 7.64667,-40.31667 16.26,-59.11 0.53333,-1.15333 0.76,-2.34333 0.68,-3.57 -1.06,-16.84667 -0.0433,-35.03667 3.05,-54.57 3.2,-20.24 13.06,-40.07 33.4,-47.77 5.15333,-1.95333 10.72667,-3.49333 16.72,-4.62 1.53333,-0.28667 7.27,-1.04667 17.21,-2.28 7.33333,-0.90667 14.61333,-2.13667 21.84,-3.69 9.63333,-1.85333 18.05333,-5.90667 25.26,-12.16 0.35333,-0.30667 0.64,-0.65667 0.86,-1.05 0.61333,-0.13333 1.14,-0.47333 1.58,-1.02 4.60667,-5.78667 7.37667,-12.60667 8.31,-20.46 0.0467,-0.42667 -0.10333,-0.76 -0.45,-1 -3.21333,-2.21333 -6.00333,-5.19 -8.37,-8.93 -0.12667,-0.20667 -0.29667,-0.25333 -0.51,-0.14 -0.12,0.0667 -0.20333,0.13667 -0.25,0.21 -0.11333,-0.71333 -0.36667,-1.38 -0.76,-2 -6.65333,-10.54 -11.87,-21.78 -15.65,-33.72 -0.14124,-0.44693 -0.52604,-0.77342 -0.99,-0.84 -4.45,-0.65 -6.81,-5.29 -8.11,-9.16 -2.44667,-7.28667 -3.74667,-15 -3.9,-23.14 -0.0333,-1.54 0.38667,-2.85667 1.26,-3.95 0.24667,-0.30667 0.56333,-0.44667 0.95,-0.42 0.94667,0.08 1.88667,0.10333 2.82,0.07 5.42,-0.17 7.25,-5.92 8.02,-10.27 1.31,-7.45 2.25,-14.74 4.33,-22.04 0.17452,-0.60386 0.64526,-1.07836 1.25,-1.26 10.82,-3.22 21.32,-7.26333 31.5,-12.13 8.3,-3.96 16.2,-9.09 23.95,-14.33 4.34667,-2.933333 9.10667,-4.106667 14.28,-3.52 10.03,1.15 20.04,4.55 29.47,7.81 0.67736,0.236152 1.23278,0.741083 1.54,1.4 1.14667,2.5 1.93667,5.07333 2.37,7.72 1.68,10.24 3.37667,19.77333 5.09,28.6 0.87,4.45 3.85,17.51 9.55,17.9 1.3,0.0933 2.66,0.0167 4.08,-0.23 0.42,-0.0733 0.81,0.007 1.17,0.24 1.26,0.8 1.89,1.95333 1.89,3.46 0.03,6.92 -2.08,32.36 -11.81,33.17 -0.47681,0.0359 -0.88461,0.36051 -1.03,0.82 -1.62,5.23333 -3.67333,10.6 -6.16,16.1 -0.06,0.13333 -0.0233,0.23 0.11,0.29 z
```

Hair: `HAIR_WRAP_PATH = 'M 226,212 C 215,168 213,120 223,86 C 233,52 256,26 281,12 C 295,5 304,0 313,-2 C 322,0 331,5 345,12 C 370,26 393,52 403,86 C 413,120 411,168 400,212 C 392,238 366,254 313,257 C 260,254 234,238 226,212 Z'`

Bun ellipse: `cx=313 cy=-16 rx=40 ry=36 fill=#2e1a0a`.

Base fill: `#dce8fa`. Overflow fill top: `#cdde3f`, bottom: `#a8b92f`. Normal fill top: `#5ec8ff`, bottom: `#1989e8`.

Water fill uses CSS `clip-path: inset(${(1 - pct) * 100}% 0% 0% 0%)` with `transition: clip-path 0.55s cubic-bezier(0.34,1.56,0.64,1)` on a full-viewBox rect inside the clip group.

---

## Step 17 — Exercise screen

**`src/app/screens/exercise/exercise.component.ts`** (standalone):

Inject: ExerciseService, WeekDataService.

Local state: `selectedOffset = 0`.

Layout:
```
h1 "Exercise" font-black
<app-week-strip>
[Past day view if selectedOffset !== 0]
<app-workout-form> [today only]
<app-exercise-chart>
```

**Past day view:** read-only card showing whether they worked out, duration, and intensity level. Says "Recovery is part of progress" for rest days.

**WorkoutFormComponent** (standalone):

Use Angular Reactive Forms (`FormBuilder`). Fields:
- `didWorkout: boolean` (toggle two buttons: "Yes, I did! 💪" / "Rest day")
- `types: string[]` (chip multi-select, required if didWorkout)
- `durationMin: number` (range 5-180, step 5, custom styled slider)
- `intensity: 1-5` (5 buttons with emoji + label)
- `notes: string` (textarea, max 280)

Workout types (id, label):
```
walk: 🚶 Walk, yoga: 🧘 Yoga, strength: 💪 Strength, run: 🏃 Run,
dance: 🩰 Dance, cycle: 🚴 Cycle, home: 🏠 Home workout, crossfit: 🏋️ Crossfit
```

Intensity levels (value, emoji, label):
```
1: 😌 Easy, 2: 🙂 Light, 3: 😤 Good, 4: 🥵 Tough, 5: 🔥 Max
```

Custom slider styling (inject CSS or use host styles):
```css
input[type=range] { -webkit-appearance: none; width: 100%; background: transparent; }
input[type=range]::-webkit-slider-runnable-track {
  height: 10px; border-radius: 999px;
  background: linear-gradient(90deg, #cdde3f VAR%, #ececec VAR%);
}
input[type=range]::-webkit-slider-thumb {
  -webkit-appearance: none; width: 26px; height: 26px;
  border-radius: 50%; background: #111; margin-top: -8px;
  cursor: pointer; box-shadow: 0 4px 10px rgba(0,0,0,.2);
}
```
Interpolate the percentage into the gradient dynamically (via `[style]` binding).

Save button disabled when form is `invalid` or `pristine`. On valid submit: call `exerciseService.setLog(...)`. Show "Saved ✨" after success.

**ExerciseChartComponent:** area chart, 7-day exercise minutes. Use ng2-charts AreaChart. Gradient fill from `#ff7a6b` (0.7 opacity) to transparent. Line: `#ff7a6b`. Dots: r=4 filled. Height 140px.

---

## Step 18 — My Space screen

**`src/app/screens/myspace/myspace.component.ts`** (standalone):

Inject: RitualsService, MoodService, TasksService.

Local state: `selectedDate = new Date()`.

Layout (in order):
```
h1 "My Space ✨"
<app-rituals-header>
<app-rituals-list>
<app-calendar [selectedDate] (dateSelect)>
<app-task-list [selectedDate]>
<app-mood-picker>
<app-mood-chart>
<app-notification-toggle>
```

### RitualsHeaderComponent

Dark card (`linear-gradient(135deg, #1a1a1a 0%, #2d2a3e 100%)`), rounded-3xl p-5 mb-4.
Decorative lilac circle top-right.
Shows: "Daily Rituals" label (white/40), big count like `3 / 6` (white font-black text-[30px], the `/6` is white/30 text-[22px] font-light), motivator text (white/55), animated progress bar (bg-white/10, fill bg-lilac, transition width).

Motivator messages:
- 6/6: "All rituals complete! 🌟"
- 4-5: "Almost there, keep going ✨"
- 2-3: "Good start, keep flowing 🌊"
- 0-1: "Start your rituals 🌅"

### RitualsListComponent

Six rituals in a card with dividers between rows:
```
meditate: 🧘 Meditate
study:    📚 Learning
gratitude:🙏 Gratitude
read:     😌 Stay calm
skincare: ✨ Skincare
call:     👫 Connect with friends
```

Each row: full-width button, flex row, checkbox circle + emoji + label + "Done" badge.

Checkbox: `w-6 h-6 rounded-full border-2`. When done: `bg-ok (#3ec97a) border-ok` with SVG checkmark (white path). Animate with `@angular/animations` (fadeIn/scale).
Label: when done, apply `text-ink-mute line-through`.
"Done" badge: `text-ok text-[12px] font-bold`, animate slide in from right.

Trigger haptic feedback (navigator.vibrate(10)) on toggle.

### CalendarComponent

Input: `selectedDate: Date`. Output: `dateSelect: EventEmitter<Date>`.

Month nav with ChevronLeft/ChevronRight (lucide-angular). 7-column grid of days. Day buttons:
- Today (not selected): `bg-ink text-card`
- Selected: `bg-accent text-ink`
- Out of month: `text-ink-mute/40`
- Default: `text-ink`

Dot indicators below each day number (4px circles):
- Coral dot if day has tasks
- Lilac dot if day has completed rituals

Legend at bottom: coral = Reminder, lilac = Rituals done.

### TaskListComponent

Input: `selectedDate: Date`. Inject TasksService.

Header row: date label + "+ Add reminder" button.

If no tasks for date: empty state card with 🔔 icon.
If tasks: list in card with dividers. Each task shows:
- Color dot (coral/lilac/sky/accent colored circle w-2.5 h-2.5)
- Title (line-through + text-ink-mute if done)
- Time + repeat label below
- Bell icon right

"+ Add reminder" opens `AddReminderModalComponent`.

### AddReminderModalComponent

Full-screen modal with backdrop blur. Slide in with Spring animation (scale 0.95 → 1, y 12 → 0).

Fields: Title (text input), Time (time input), Color picker (4 options: coral/lilac/sky/accent), Repeat (Once/Daily/Weekly). Save button in sticky footer.

On save: create Task object with `id: task_${Date.now()}`, call `tasksService.addTask()`, request notification permission, schedule local notification if within 2 hours.

### MoodPickerComponent

5 mood buttons in a row. Each: flex-col, emoji + label. Selected: `border-2 border-lilac bg-lilac/10`. Unselected: `border-transparent bg-bg`.

Moods: 😔 Low, 😐 Meh, 🙂 Okay, 😊 Good, 😄 Great.

### MoodChartComponent

Area chart (ng2-charts or SVG), 7-day mood data (1-5 scale). Y domain 1-5, ticks at 1,3,5 formatted as emoji. Line: `#b8a4ff`. Fill gradient from lilac/45 to transparent. Connect nulls: false. Height 120px.

### NotificationToggleComponent

Inject: AuthService, NotificationsService, Firestore.

Read user's `preferences.reminders` from Firestore. Show toggle switch. On enable: call `getFCMToken()`, save to Firestore. On disable: update `preferences.reminders: false`.

Shows Bell or BellOff icon (lucide-angular). If permission denied: show "Blocked in browser settings". Toggle: `w-12 h-7 rounded-full`, bg-accent when enabled, bg-ink-mute/30 when not. Sliding white thumb inside.

---

## Step 19 — PWA configuration

In `angular.json`, the `@angular/pwa` schematic adds a `ngsw-config.json`. Update it:

```json
{
  "index": "/index.html",
  "assetGroups": [
    { "name": "app", "installMode": "prefetch", "resources": { "files": ["/favicon.ico", "/index.html", "/*.css", "/*.js"] } },
    { "name": "assets", "installMode": "lazy", "updateMode": "prefetch", "resources": { "files": ["/icons/**"] } }
  ],
  "navigationUrls": ["/**", "!/__/auth/**", "!/__/firebase/**", "!/api/**"]
}
```

**`src/manifest.webmanifest`:**

```json
{
  "name": "Glow — Daily Progress",
  "short_name": "Glow",
  "description": "Your daily progress, beautifully.",
  "id": "/",
  "start_url": "/",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#f5f3ef",
  "theme_color": "#cdde3f",
  "icons": [
    { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any" },
    { "src": "icons/icon-512-maskable.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

**`src/firebase-messaging-sw.js`** (in `src/` root, add to `assets` in angular.json):

```js
importScripts('https://www.gstatic.com/firebasejs/10.14.1/firebase-app-compat.js')
importScripts('https://www.gstatic.com/firebasejs/10.14.1/firebase-messaging-compat.js')

firebase.initializeApp({
  apiKey: 'REPLACE',
  authDomain: 'REPLACE',
  projectId: 'REPLACE',
  storageBucket: 'REPLACE',
  messagingSenderId: 'REPLACE',
  appId: 'REPLACE',
})

const messaging = firebase.messaging()

messaging.onBackgroundMessage((payload) => {
  const title = payload.notification?.title ?? 'Glow'
  const body = payload.notification?.body ?? 'Time to log your progress!'
  self.registration.showNotification(title, {
    body, icon: '/icons/icon-192.png', badge: '/icons/icon-192.png', data: { url: '/' },
  })
})

self.addEventListener('notificationclick', (event) => {
  event.notification.close()
  const url = event.notification.data?.url ?? '/'
  event.waitUntil(clients.openWindow(url))
})
```

In `angular.json` assets array, add `"src/firebase-messaging-sw.js"` and the `icons/` folder.

**`index.html`:**

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover,user-scalable=no" />
    <meta name="theme-color" content="#cdde3f" />
    <link rel="icon" type="image/png" sizes="192x192" href="icons/icon-192.png" />
    <meta name="mobile-web-app-capable" content="yes" />
    <meta name="apple-mobile-web-app-capable" content="yes" />
    <meta name="apple-mobile-web-app-status-bar-style" content="default" />
    <meta name="apple-mobile-web-app-title" content="Glow" />
    <link rel="apple-touch-icon" href="icons/icon-192.png" />
    <meta name="description" content="Your daily progress, beautifully." />
    <title>Glow</title>
  </head>
  <body>
    <app-root></app-root>
  </body>
</html>
```

---

## Step 20 — App icons

Create/place these in `src/icons/`:
- `icon-192.png` (192x192)
- `icon-512.png` (512x512)
- `icon-512-maskable.png` (512x512, with safe zone)
- `icon.svg`

For a placeholder: create a lime-green rounded square with ✨. Or use any icon generator tool.

---

## Step 21 — Vercel deployment

**`vercel.json`** in root:

```json
{
  "rewrites": [
    {
      "source": "/__/auth/:path*",
      "destination": "https://YOUR_PROJECT_ID.firebaseapp.com/__/auth/:path*"
    },
    {
      "source": "/__/firebase/:path*",
      "destination": "https://YOUR_PROJECT_ID.firebaseapp.com/__/firebase/:path*"
    },
    {
      "source": "/((?!firebase-messaging-sw.js|ngsw.json|ngsw-worker.js|manifest.webmanifest|icons/.*).*)",
      "destination": "/index.html"
    }
  ],
  "headers": [
    {
      "source": "/firebase-messaging-sw.js",
      "headers": [
        { "key": "Service-Worker-Allowed", "value": "/firebase-cloud-messaging-push-scope" },
        { "key": "Cache-Control", "value": "no-cache" }
      ]
    },
    {
      "source": "/ngsw-worker.js",
      "headers": [{ "key": "Cache-Control", "value": "no-cache" }]
    }
  ]
}
```

Replace `YOUR_PROJECT_ID` with your actual Firebase project ID.

**Build output directory** for Vercel: `dist/glow/browser` (Angular 17 outputs here).

Configure in Vercel dashboard or `vercel.json`:
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist/glow/browser",
  "installCommand": "npm install"
}
```

**Add environment variables** in Vercel dashboard (Settings > Environment Variables):
- These are baked into the build since Angular uses `environment.ts` files. For a secure approach, use Angular's `fileReplacements` in `angular.json` so `environment.prod.ts` is used in production, and populate it from the repo (Firebase config is safe to expose in client-side code — security is enforced by Firestore rules, not API key secrecy).

**Firebase Console setup:**
1. Authentication: enable Google sign-in provider. Add your Vercel domain (`your-app.vercel.app`) to Authorized Domains under Authentication > Settings.
2. Firestore: create database. Set security rules (users can only read/write their own documents).
3. Cloud Messaging: generate VAPID key pair. Use the public key as `vapidKey`.

**Firestore security rules:**

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

---

## Step 22 — GitHub Actions daily reminder (optional)

Create `.github/workflows/daily-reminder.yml`:

```yaml
name: Daily reminder
on:
  schedule:
    - cron: '0 14 * * *'  # 10 PM IST = 14:00 UTC
  workflow_dispatch:

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Send FCM push to all users
        run: |
          # Fetch all user docs from Firestore and send FCM to each fcmToken
          # Use Firebase Admin SDK in a small Node.js script or use gcloud CLI
          echo "Send notifications here"
```

For full implementation, write a small `scripts/send-reminders.js` using the Firebase Admin SDK that reads all `users` docs and sends FCM messages to their tokens. Use `GOOGLE_APPLICATION_CREDENTIALS` secret in GitHub.

---

## Step 23 — Deploy

```bash
# Build
npm run build

# Deploy to Vercel
npx vercel --prod

# Or connect GitHub repo to Vercel and push
git init && git add . && git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/glow-angular.git
git push -u origin main
# Then import repo in vercel.com
```

After deploy: add the live domain to Firebase Auth authorized domains.

---

## Complete feature checklist

- [x] Google Sign-in (popup on desktop, redirect on iOS)
- [x] Firestore real-time sync (daily logs, streak, tasks, weights)
- [x] Water tracking: glass grid, vertical slider, body figure SVG, confetti, week strip
- [x] Exercise: workout form (type chips, duration slider, intensity picker, notes), week chart
- [x] Rituals: 6 items with animated checkbox, progress header
- [x] Mood: 5-level picker, weekly mood chart
- [x] Weight: weigh-in prompt, line chart history
- [x] Tasks: calendar view, add reminder modal, color tags, repeat types
- [x] FCM push notifications: permission toggle, background message handler
- [x] Streak: Firestore transaction, increments on water goal hit
- [x] PWA: installable, offline cache, service worker, iOS meta tags
- [x] Midnight date rollover without page reload
- [x] Haptic feedback (navigator.vibrate)
- [x] Responsive: max-width 448px centered, tab bar with safe-area padding
- [x] Vercel deployment with Firebase auth proxy rewrites

---

## Notes

- The `authDomain` must equal `window.location.hostname` in production (not `xxx.firebaseapp.com`) because iOS Safari ITP blocks cross-origin iframe storage. The `/__/auth/*` rewrite in `vercel.json` proxies Firebase's auth iframe so it is same-origin.
- FCM service worker must be registered at a **separate scope** (`/firebase-cloud-messaging-push-scope`) to avoid conflict with Angular's own service worker (`ngsw-worker.js`) which controls `/`.
- Firestore weights: use the **document ID** (which is the date string) as the authoritative date, not the `date` field inside the doc. This prevents corruption from manual console edits.
- Multi-tab Firestore cache (`persistentMultipleTabManager`) is required because a PWA user commonly has the site open in Safari AND the installed PWA simultaneously.
- Debounce daily log writes by 500ms to batch rapid water/exercise/rituals changes into one Firestore write.
