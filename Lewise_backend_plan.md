# Lewise backend plan — step by step

7 November 2026 · Ashok

This is the complete, beginner-friendly plan for the Lewise backend. You will build a Node.js + Express API that stores data in **MongoDB on your own computer** (viewed with **MongoDB Compass**), sends messages and runs daily jobs with **n8n Cloud** during its 14-day free trial, and then moves n8n to your computer by importing the exported workflow files. At the end you move the database to **MongoDB Atlas** and put everything online.

Every phase has the same parts: **Goal**, **Steps** (every command and every file, in order), **Check** (how you know it worked) and **If something goes wrong**. Do not start a phase until the previous one's check passes.

---

## How the parts fit together

```
 Website (React, port 5173)
        │  /api/...   (Vite forwards to port 4000)
        ▼
 API — Node.js + Express (port 4000)  ◄── the only program that touches the database
        │                    │
        │ reads/writes       │ "something happened" (webhooks)
        ▼                    ▼
 MongoDB (port 27017)     n8n  ──► Telegram · Email · WhatsApp · SMS
 viewed with Compass         │
                             └── scheduled jobs ask the API for lists (rent due, reports …)
```

- **MongoDB** stores the data. **Compass** is only a window to look at it.
- The **API** is code you write. It checks logins, prices and who may change what, then reads and writes MongoDB.
- **n8n** never touches the database. The API tells n8n what happened ("visit booked"), and n8n sends the messages. For daily jobs, n8n asks the API for a ready-made list.
- This means moving from local MongoDB to Atlas, or from n8n Cloud to your own n8n, only changes **one line** in `.env`.

## Your timeline

| Phase | What you build | Time |
| --- | --- | --- |
| 0 | Install the tools | Day 1 |
| 1 | MongoDB Community Server + Compass on your PC | Day 2 |
| 2 | Backend project: folders, libraries, first route | Days 3–4 |
| 3 | Database models and sample data | Days 5–7 |
| 4 | Login with OTP | Week 2 |
| 5 | Listings, visits, contact form, profile | Week 3 |
| 6 | Bookings, payments, agreement PDF | Week 4 |
| 7 | Owner portal, admin, data for n8n | Week 5 |
| 8 | n8n Cloud free trial: build the automations | Days 1–12 of the trial |
| 9 | Export the workflows, run n8n on your PC | Days 12–14 of the trial |
| 10 | Connect the website to the backend | Week 7 |
| 11 | Move the database to MongoDB Atlas | Week 8 |
| 12 | Security, tests, going live | Week 8–9 |

**Important about the n8n trial:** the n8n Cloud trial lasts **14 days and allows 1,000 workflow runs** ([n8n docs](https://docs.n8n.io/deploy/use-n8n-cloud/start-your-free-trial.md)). Start it only when Phases 0–7 are done, so all 14 days go into building automations.

---

## Phase 0 — Prepare your computer (Day 1)

**Goal:** the tools every later phase needs are installed and working.

### Step 0.1 — Install Node.js 24 LTS

1. Open [nodejs.org](https://nodejs.org) and click the **LTS** download (version 24, "Krypton").
2. Run the `.msi` file. Click **Next** on every screen and keep all the defaults. Leave the "Automatically install the necessary tools" box **unticked** (not needed).
3. When it finishes, **close and reopen** any terminal you have open, so it sees Node.

### Step 0.2 — Install VS Code and its extensions

1. Download from [code.visualstudio.com](https://code.visualstudio.com) and install with the defaults. On the "Select Additional Tasks" screen, tick **Add "Open with Code" action** and **Add to PATH**.
2. Open VS Code → click the **Extensions** icon on the left (four squares) → search and install each:
   - **ESLint** — underlines mistakes in your code.
   - **Prettier - Code formatter** — tidies code when you save.
   - **Thunder Client** — sends test requests to your API (like Postman, inside VS Code).
   - **MongoDB for VS Code** — optional; lets you look at the database from VS Code too.
3. Turn on format-on-save: **File → Preferences → Settings**, search `format on save`, tick it.

### Step 0.3 — Install Git

1. Download from [git-scm.com](https://git-scm.com/download/win) and install with the defaults.
2. In a new terminal, tell Git who you are (once):

```powershell
git config --global user.name "Ashok"
git config --global user.email "ashokkollam74@gmail.com"
```

### Step 0.4 — Open the project in VS Code

1. VS Code → **File → Open Folder** → choose `G:\RENTAL\Lewise`. You will see `Frontend` and `Backend` on the left.
2. Open the built-in terminal: **Terminal → New Terminal** (or Ctrl + `). This plan always means this terminal. It is PowerShell.

### Check

Type each line in the VS Code terminal. Each prints a version number:

```powershell
node -v        # v24.x.x
npm -v         # 11.x or similar
git --version  # git version 2.x
```

### If something goes wrong

| Problem | Fix |
| --- | --- |
| `node is not recognized` | Close VS Code completely and open it again. Still failing: restart Windows. |
| `npm : File ... cannot be loaded because running scripts is disabled` | Run once: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, answer `Y`. |

Docker Desktop is **not** needed yet; you install it in Phase 9.

---

## Phase 1 — MongoDB Community Server and Compass on your PC (Day 2)

**Goal:** a MongoDB database runs on your computer, and you can see it in MongoDB Compass.

Two programs, two jobs:

- **MongoDB Community Server** is the database itself. It runs quietly in the background as a Windows service on port **27017**.
- **MongoDB Compass** is the desktop app you open to look at, add and edit data. Compass without the server has nothing to connect to.

### Words you will meet

| Word | Meaning | Lewise example |
| --- | --- | --- |
| Database | One folder of data for an app | `lewise` |
| Collection | Like a table | `users`, `properties`, `bookings` |
| Document | One record, stored like JSON | one tenant, one PG |
| Field | One value inside a document | `phone`, `rent` |
| `_id` | The unique id MongoDB gives every document | `6730f1c2a8…` |
| Connection string | The address your code uses to reach the database | `mongodb://127.0.0.1:27017/lewise` |

### Step 1.1 — Download MongoDB Community Server

1. Open [mongodb.com/try/download/community](https://www.mongodb.com/try/download/community).
2. Choose **Version:** the current release (9.0), **Platform:** Windows x64, **Package:** msi.
3. Click **Download**.

### Step 1.2 — Install it

1. Run the downloaded `.msi` → **Next** → accept the licence → choose **Complete**.
2. On **Service Configuration**:
   - Keep **Install MongoD as a Service** ticked.
   - Keep **Run service as Network Service user**.
   - Note the **Data Directory** (`C:\Program Files\MongoDB\Server\9.0\data\`) — your data lives here.
3. Keep **Install MongoDB Compass** ticked if the installer shows it. (If it does not, install Compass in Step 1.4.)
4. Click **Install**, allow the Windows permission prompt, then **Finish**.

### Step 1.3 — Make sure the database is running

1. Press the Windows key, type `services`, open **Services**.
2. Find **MongoDB Server (MongoDB)**. Status should say **Running** and Startup Type **Automatic**, so it starts every time Windows starts.
3. If it is not running: right-click → **Start**.

### Step 1.4 — Install MongoDB Compass (if the installer did not)

1. Open [mongodb.com/try/download/compass](https://www.mongodb.com/try/download/compass) → Platform **Windows 64-bit (10+)** → Package **exe** → Download.
2. Run it. Compass opens by itself when done.

### Step 1.5 — Install mongosh (the MongoDB command line)

1. Open [mongodb.com/try/download/shell](https://www.mongodb.com/try/download/shell) → Platform **Windows x64**, Package **msi** → Download → install with defaults.
2. Open a **new** VS Code terminal and run `mongosh`. You see a prompt like `test>`. Type `exit` to leave.

### Step 1.6 — Connect with Compass and create the database

1. Open **MongoDB Compass**.
2. Click **Add new connection**. The URI box already shows `mongodb://localhost:27017`. Change it to `mongodb://127.0.0.1:27017` (more reliable on Windows).
3. Name it `Lewise local`, pick a colour, click **Save & Connect**. On the left you see three built-in databases: `admin`, `config`, `local`.
4. Click the **+** next to **Databases** → Database Name `lewise`, Collection Name `practice` → **Create Database**.

### Step 1.7 — Practise in Compass (10 minutes)

1. Click `lewise` → `practice` → **ADD DATA → Insert document**.
2. Replace the text with this and click **Insert**:

```json
{ "name": "Test tenant", "phone": "9848012345", "role": "tenant", "city": "kurnool" }
```

3. Insert two more documents with different names and `"city": "nandyal"`.
4. In the **Filter** bar at the top type `{ "city": "kurnool" }` → **Find**. Only the Kurnool one shows.
5. Hover over a document → click the **pencil** → change the name → **Update**.
6. Hover → click the **bin** → **Delete** to remove one.

### Step 1.8 — Practise in mongosh (5 minutes)

```javascript
mongosh "mongodb://127.0.0.1:27017/lewise"
db.practice.insertOne({ name: "Ravi", phone: "9848000001", role: "tenant" })
db.practice.find({ role: "tenant" })
db.practice.updateOne({ phone: "9848000001" }, { $set: { city: "vijayawada" } })
db.practice.countDocuments()
db.practice.drop()        // deletes the practice collection
exit
```

### Check

- Services shows **MongoDB Server** as Running.
- Compass connects to `mongodb://127.0.0.1:27017` and shows the `lewise` database.
- Your connection string for the next phase is: `mongodb://127.0.0.1:27017/lewise`

### If something goes wrong

| Problem | Fix |
| --- | --- |
| Compass: `connect ECONNREFUSED 127.0.0.1:27017` | The service is stopped: Services → MongoDB Server → Start. |
| Service fails to start | Make sure the folder `C:\Program Files\MongoDB\Server\9.0\data` exists; reinstall with Complete. |
| `mongosh` not recognized | Close and reopen VS Code; reinstall mongosh. |
| You see an empty `lewise` disappear | MongoDB only keeps a database that has at least one collection. Create one again. |

---

## Phase 2 — Create the backend project (Days 3–4)

**Goal:** an Express server starts on port 4000, connects to your local MongoDB and answers `http://localhost:4000/api/health`.

Port 4000 matters: the frontend's `vite.config.js` already forwards every `/api` request there.

### Step 2.1 — Create package.json

In the VS Code terminal:

```powershell
cd G:\RENTAL\Lewise\Backend
npm init -y
```

This creates `package.json`. Open it in VS Code and **replace everything** in it with:

```json
{
  "name": "lewise-backend",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "engines": { "node": ">=22" },
  "scripts": {
    "dev": "node --watch --env-file=.env src/server.js",
    "start": "node src/server.js",
    "seed": "node --env-file=.env src/scripts/seed.js",
    "seed:fresh": "node --env-file=.env src/scripts/seed.js --fresh"
  }
}
```

What these settings mean:

- `"type": "module"` lets you write `import express from 'express'` (modern JavaScript).
- `npm run dev` starts the server with `--watch` (it restarts by itself when you save a file) and `--env-file=.env` (it reads your secrets). Both are built into Node 24, so you do not need the older `nodemon` and `dotenv` packages.
- `npm run seed` loads sample data (Phase 3).

### Step 2.2 — Install the libraries

Run this one command (it takes a minute and creates the `node_modules` folder and `package-lock.json`):

```powershell
npm install express mongoose zod jsonwebtoken cookie-parser cors helmet morgan express-rate-limit multer stripe razorpay cloudinary pdfkit
```

| Library | What it does in Lewise | First used in |
| --- | --- | --- |
| `express` | The web server: receives requests, sends answers | Phase 2 |
| `mongoose` | Talks to MongoDB; defines the shape of each collection | Phase 2 |
| `helmet` | Adds safe HTTP headers | Phase 2 |
| `cors` | Lets the website (port 5173) call the API (port 4000) | Phase 2 |
| `morgan` | Prints each request in the terminal, for debugging | Phase 2 |
| `cookie-parser` | Reads the login cookie | Phase 2 |
| `zod` | Checks incoming data (phone has 10 digits, email looks right …) | Phase 4 |
| `jsonwebtoken` | Creates and checks the login token | Phase 4 |
| `express-rate-limit` | Stops someone sending 1,000 OTP requests | Phase 4 |
| `multer` | Receives uploaded photos | Phase 5 |
| `stripe` | Takes the token payment (Stripe Checkout) | Phase 6 |
| `razorpay` | The same, if you switch to Razorpay (`PAYMENT_PROVIDER=razorpay`) | Phase 6 |
| `pdfkit` | Draws the agreement PDF | Phase 6 |
| `cloudinary` | Stores photos and PDFs online (optional until Phase 12) | Phase 6 |

Check `package.json` again: npm added a `"dependencies"` section listing them.

### Step 2.3 — Create the folders

```powershell
mkdir src\config, src\middleware, src\models, src\routes, src\services, src\scripts, src\utils
```

The finished project will look like this (you create the files one by one in the next phases):

```
Backend/
  package.json            libraries and scripts
  .env                    your secrets (never shared, never committed)
  .env.example            the same names without values (committed)
  .gitignore              files Git must ignore
  uploads/                photos and PDFs, until Cloudinary is set up (created by itself)
  src/
    server.js             starts everything
    app.js                Express setup and the list of routes
    config/   env.js, db.js
    middleware/ errors.js, validate.js, auth.js, limits.js
    models/   one file per collection + index.js
    routes/   one file per area: auth, properties, bookings, partner …
    services/ otp, n8n, payments, storage, agreement
    scripts/  seed.js
    utils/    http.js
```

To create a file in VS Code: right-click the folder in the left panel → **New File** → type the name → paste the code → **Ctrl + S**.

### Step 2.4 — The secrets files

Create **`.env.example`** in `Backend` with this content (it documents every setting; it has no real secrets):

```bash
# ---- Server ----
PORT=4000
NODE_ENV=development
# Address of this API as other services (n8n, emails) should reach it
API_PUBLIC_URL=http://localhost:4000
# The website's address (CORS)
CLIENT_URL=http://localhost:5173

# ---- Database ----
# Local MongoDB (Phase 1). Later, the Atlas string (Phase 11).
MONGODB_URI=mongodb://127.0.0.1:27017/lewise

# ---- Login ----
# 96 random characters: node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
JWT_SECRET=
# Your own mobile number becomes the admin account when you run the seed
ADMIN_PHONE=

# ---- n8n (Phase 8) ----
# n8n Cloud:   https://YOUR-NAME.app.n8n.cloud/webhook
# Self-hosted: http://localhost:5678/webhook
N8N_WEBHOOK_URL=
N8N_SHARED_SECRET=

# ---- Payments (Phase 6). Leave the keys empty to use the built-in fake payments. ----
# stripe or razorpay
PAYMENT_PROVIDER=stripe
# Stripe test key: Dashboard -> Developers -> API keys (starts with sk_test_)
STRIPE_SECRET_KEY=
# From "stripe listen" on your PC, or Dashboard -> Webhooks when online (starts with whsec_)
STRIPE_WEBHOOK_SECRET=
# Razorpay (only used when PAYMENT_PROVIDER=razorpay)
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=

# ---- Cloudinary (Phase 6). Leave empty to save uploads in the uploads/ folder. ----
CLOUDINARY_URL=
```

Now make your real settings file:

```powershell
copy .env.example .env
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

The second command prints a long random string. Open `.env` and paste it after `JWT_SECRET=`. Put your own mobile number after `ADMIN_PHONE=` (10 digits, no +91). Leave the other empty values empty for now.

Create **`.gitignore`**:

```text
node_modules
.env
uploads
```

### Step 2.5 — Read the settings: `src/config/env.js`

```javascript
// Reads settings from .env once and stops the server with a clear message if one is missing.
const required = ['MONGODB_URI', 'JWT_SECRET', 'CLIENT_URL'];
const missing = required.filter((key) => !process.env[key]);
if (missing.length) {
  console.error(`\nMissing in .env: ${missing.join(', ')}\nCopy .env.example to .env and fill these in.\n`);
  process.exit(1);
}

export const env = {
  port: Number(process.env.PORT || 4000),
  isProd: process.env.NODE_ENV === 'production',
  publicUrl: process.env.API_PUBLIC_URL || `http://localhost:${process.env.PORT || 4000}`,
  clientUrl: process.env.CLIENT_URL,
  mongoUri: process.env.MONGODB_URI,
  jwtSecret: process.env.JWT_SECRET,
  adminPhone: process.env.ADMIN_PHONE || '',
  n8nUrl: (process.env.N8N_WEBHOOK_URL || '').replace(/\/$/, ''),
  n8nSecret: process.env.N8N_SHARED_SECRET || '',
  paymentProvider: process.env.PAYMENT_PROVIDER === 'razorpay' ? 'razorpay' : 'stripe',
  stripeSecretKey: process.env.STRIPE_SECRET_KEY || '',
  stripeWebhookSecret: process.env.STRIPE_WEBHOOK_SECRET || '',
  razorpayKeyId: process.env.RAZORPAY_KEY_ID || '',
  razorpayKeySecret: process.env.RAZORPAY_KEY_SECRET || '',
  razorpayWebhookSecret: process.env.RAZORPAY_WEBHOOK_SECRET || '',
  cloudinary: Boolean(process.env.CLOUDINARY_URL),
};
```

### Step 2.6 — Connect to MongoDB: `src/config/db.js`

```javascript
import mongoose from 'mongoose';

// Ignore filter fields that are not in the schema.
mongoose.set('strictQuery', true);

export async function connectDB(uri) {
  mongoose.connection.on('connected', () => console.log(`MongoDB connected: ${mongoose.connection.name}`));
  mongoose.connection.on('disconnected', () => console.warn('MongoDB disconnected'));
  mongoose.connection.on('error', (err) => console.error('MongoDB error:', err.message));
  await mongoose.connect(uri, { serverSelectionTimeoutMS: 8000 });
}
```

### Step 2.7 — Small helpers: `src/utils/http.js`

```javascript
// A small error type: throw httpError(404, 'Listing not found') anywhere and the error handler answers with it.
export class HttpError extends Error {
  constructor(status, message, details) {
    super(message);
    this.status = status;
    this.details = details;
  }
}
export const httpError = (status, message, details) => new HttpError(status, message, details);

// Turns a title into a URL-safe id: "Sai Sadan Ladies PG" -> "sai-sadan-ladies-pg"
export const slugify = (text) =>
  String(text).toLowerCase().normalize('NFKD').replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '').slice(0, 60);

// Escapes text so it can be used safely inside a search pattern.
export const escapeRegex = (text) => String(text).replace(/[.*+?^${}()|[\]\\]/g, '\\$&');

export const startOfDay = (d = new Date()) => new Date(d.getFullYear(), d.getMonth(), d.getDate());
export const addDays = (d, n) => new Date(d.getTime() + n * 86400000);
export const isoDay = (d) => new Date(d).toISOString().slice(0, 10);
```

### Step 2.8 — Error answers: `src/middleware/errors.js`

```javascript
import multer from 'multer';
import { HttpError } from '../utils/http.js';

export function notFound(req, res) {
  res.status(404).json({ error: `No API route for ${req.method} ${req.originalUrl}` });
}

// One place that turns every error into a clear JSON answer.
// eslint-disable-next-line no-unused-vars
export function errorHandler(err, req, res, next) {
  if (err instanceof HttpError) return res.status(err.status).json({ error: err.message, details: err.details });
  if (err instanceof multer.MulterError) return res.status(400).json({ error: `Upload problem: ${err.message}` });
  if (err?.name === 'ValidationError') {
    const details = Object.values(err.errors).map((e) => ({ field: e.path, message: e.message }));
    return res.status(400).json({ error: 'Please check the highlighted fields.', details });
  }
  if (err?.name === 'CastError') return res.status(400).json({ error: `Invalid ${err.path}.` });
  if (err?.code === 11000) return res.status(409).json({ error: `This ${Object.keys(err.keyValue || {})[0] || 'value'} already exists.` });
  if (err?.type === 'entity.parse.failed') return res.status(400).json({ error: 'The request body is not valid JSON.' });
  console.error(err);
  res.status(500).json({ error: 'Something went wrong on our side. Please try again.' });
}
```

### Step 2.9 — The app: `src/app.js` (first version)

Later phases add routes to this file at the line marked `ROUTES`.

```javascript
import express from 'express';
import cors from 'cors';
import helmet from 'helmet';
import morgan from 'morgan';
import cookieParser from 'cookie-parser';
import { env } from './config/env.js';
import { errorHandler, notFound } from './middleware/errors.js';

const app = express();

app.set('trust proxy', 1);
app.use(helmet({ crossOriginResourcePolicy: { policy: 'cross-origin' } }));
app.use(cors({ origin: env.clientUrl, credentials: true }));
app.use(morgan(env.isProd ? 'combined' : 'dev'));
app.use(express.json({ limit: '1mb' }));
app.use(cookieParser());

app.get('/api/health', (req, res) => res.json({ ok: true, time: new Date().toISOString() }));

// ROUTES — later phases add their app.use(...) lines here

app.use('/api', notFound);
app.use(errorHandler);

export default app;
```

### Step 2.10 — Start everything: `src/server.js`

```javascript
import { env } from './config/env.js';
import { connectDB } from './config/db.js';
import app from './app.js';

try {
  await connectDB(env.mongoUri);
} catch (err) {
  console.error(`\nCould not connect to MongoDB at ${env.mongoUri.replace(/\/\/[^@]*@/, '//***@')}`);
  console.error(`Reason: ${err.message}`);
  console.error('Is the MongoDB service running? (Windows: Services -> MongoDB Server -> Start)\n');
  process.exit(1);
}

app.listen(env.port, () => {
  console.log(`API ready on http://localhost:${env.port}   (try http://localhost:${env.port}/api/health)`);
});
```

### Step 2.11 — Run it

```powershell
npm run dev
```

The terminal shows:

```
MongoDB connected: lewise
API ready on http://localhost:4000   (try http://localhost:4000/api/health)
```

Leave this terminal running. Open a **second** terminal (the **+** in the terminal panel) for other commands.

### Check

1. Open `http://localhost:4000/api/health` in your browser. You see `{"ok":true,"time":"..."}`.
2. Open `http://localhost:4000/api/nothing`. You see `{"error":"No API route for GET /api/nothing"}`.
3. Save your work in Git (in the second terminal):

```powershell
cd G:\RENTAL\Lewise\Backend
git init
git add .
git commit -m "Backend skeleton"
```

### If something goes wrong

| Message | Cause | Fix |
| --- | --- | --- |
| `Missing in .env: JWT_SECRET` | `.env` missing or a value empty | Repeat Step 2.4 |
| `Could not connect to MongoDB` / `ECONNREFUSED` | The MongoDB service is stopped | Services → MongoDB Server → Start |
| `Cannot find package 'express'` | Libraries not installed, or wrong folder | `cd G:\RENTAL\Lewise\Backend` then repeat Step 2.2 |
| `SyntaxError: Cannot use import statement` | `"type": "module"` missing | Repeat Step 2.1 |
| `EADDRINUSE: address already in use :::4000` | The server is already running in another terminal | Press Ctrl + C there, or close that terminal |

---

## Phase 3 — Database models and sample data (Days 5–7)

**Goal:** every collection has a model file, and the 25 sample listings from the frontend are in MongoDB.

A **model** describes one collection: which fields a document has, which are required, and which are indexed (indexed fields are searched fast). Mongoose refuses to save a document that breaks these rules.

### The 15 collections

| Collection | One document is | Created in |
| --- | --- | --- |
| `users` | A tenant, owner or admin | Sign-up (Phase 4) |
| `partners` | An owner's business | Seed / owner sign-up |
| `properties` | One listing | Seed / owner portal |
| `units` | A bed, room, desk or cabin type with its price | Seed / owner portal |
| `cities` | A city with its landmarks | Seed |
| `otps` | A login code waiting to be used (deleted after 5 minutes by itself) | Login |
| `visits` | A booked viewing | Phase 5 |
| `bookings` | One tenant's journey with one place | Phases 5–6 |
| `payments` | Money that moved | Phase 6 |
| `agreements` | A signed agreement and its PDF | Phase 6 |
| `reviews` | A rating | Later |
| `serviceorders` | Movers, cleaning, painting | Phase 6 |
| `conversations` | An owner's chat with a tenant, or a support ticket | Phase 7 |
| `messages` | One message in a conversation | Phase 7 |
| `leads` | A Contact page message | Phase 5 |

Rules that keep the data clean: money is stored as whole rupees; dates are real dates; a full Aadhaar or ID number is **never** stored (only the type and the last 4 characters); the tenant's name and address are **copied into the booking** when they check out, so a later profile change does not change the agreement.

### Step 3.1 — Create the model files

Create each file in `src/models/` exactly as shown.

**`src/models/User.js`**

```javascript
import mongoose from 'mongoose';

const userSchema = new mongoose.Schema(
  {
    role: { type: String, enum: ['tenant', 'partner', 'admin'], default: 'tenant' },
    name: { type: String, trim: true, maxlength: 80 },
    phone: { type: String, required: true, unique: true, match: [/^[6-9]\d{9}$/, 'Enter a 10-digit Indian mobile number'] },
    email: { type: String, trim: true, lowercase: true, maxlength: 120 },
    emailVerified: { type: Boolean, default: false },
    photo: String, // URL shown on the profile
    photoId: String, // where the file is stored, so it can be deleted
    dob: String,
    gender: String,
    occupation: String,
    org: String,
    city: { type: String, default: 'vijayawada' },
    address: { type: String, maxlength: 300 },
    emergencyName: String,
    emergencyPhone: String,
    idType: String, // e.g. "PAN card". Never the full ID number.
    idLast4: { type: String, maxlength: 4 },
    idVerified: { type: Boolean, default: false },
    lang: { type: String, enum: ['en', 'te', 'hi'], default: 'en' },
    partnerId: { type: mongoose.Schema.Types.ObjectId, ref: 'Partner' },
    saved: [{ type: mongoose.Schema.Types.ObjectId, ref: 'Property' }],
  },
  { timestamps: true },
);

userSchema.index({ email: 1 });

// What the website is allowed to see about a user.
userSchema.methods.toPublic = function toPublic() {
  const { _id, __v, photoId, saved, createdAt, updatedAt, ...rest } = this.toObject();
  return { id: _id, ...rest, joined: createdAt };
};

export default mongoose.model('User', userSchema);
```

**`src/models/Partner.js`**

```javascript
import mongoose from 'mongoose';

// An owner's business. One user (role "partner") owns it; team members can be added later.
const partnerSchema = new mongoose.Schema(
  {
    owner: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
    business: { type: String, required: true, trim: true },
    type: { type: String, enum: ['pg', 'hostel', 'startup', 'individual'], required: true },
    plan: { type: String, enum: ['free', 'pro'], default: 'free' },
    phone: String, // shown to tenants after a visit is confirmed
    email: String,
    gstin: String,
    bankLast4: String,
    since: Number, // year they joined, shown on listings
    reply: { type: String, default: 'within a few hours' },
    responseMins: { type: Number, default: 60 },
    notify: {
      whatsappEnquiries: { type: Boolean, default: true },
      smsPayments: { type: Boolean, default: true },
      emailBookings: { type: Boolean, default: true },
      weeklySummary: { type: Boolean, default: true },
    },
    seedKey: { type: String, unique: true, sparse: true }, // links sample data (p-pg, p-hostel ...)
  },
  { timestamps: true },
);

export default mongoose.model('Partner', partnerSchema);
```

**`src/models/Property.js`** — note `location.coordinates` is `[longitude, latitude]`, longitude first. This is how MongoDB stores map points; getting it backwards puts Kurnool in the ocean.

```javascript
import mongoose from 'mongoose';

const propertySchema = new mongoose.Schema(
  {
    slug: { type: String, required: true, unique: true }, // the id used in website URLs
    partner: { type: mongoose.Schema.Types.ObjectId, ref: 'Partner', required: true },
    category: { type: String, enum: ['pg', 'hostel', 'hotel', 'flat', 'house', 'startup'], required: true },
    title: { type: String, required: true, trim: true, maxlength: 100 },
    city: { type: String, required: true },
    locality: { type: String, required: true },
    address: String,
    location: {
      type: { type: String, enum: ['Point'], default: 'Point' },
      coordinates: { type: [Number], required: true }, // [longitude, latitude] — longitude first!
    },
    rent: { type: Number, required: true, min: 0 }, // whole rupees
    unit: { type: String, enum: ['bed', 'room', 'month', 'night', 'seat', 'cabin'], required: true },
    monthly: Number, // hotels: monthly long-stay price
    deposit: { type: Number, default: 0 },
    maintenance: { type: Number, default: 0 },
    electricity: { type: Number, default: 0 },
    token: { type: Number, default: 1000 },
    photos: [String], // image ids or full URLs
    amenities: [String],
    rules: [String],
    facts: { type: mongoose.Schema.Types.Mixed, default: {} },
    vastu: { type: mongoose.Schema.Types.Mixed, default: null },
    about: { type: String, maxlength: 800 },
    owner: { name: String, since: Number, reply: String, avatar: Number }, // display copy of the owner
    status: { type: String, enum: ['review', 'live', 'paused'], default: 'review' },
    verifiedOn: Date,
    featured: { type: Boolean, default: false },
    rating: { type: Number, default: 0 },
    reviewCount: { type: Number, default: 0 },
    views: { type: Number, default: 0 },
  },
  { timestamps: true },
);

propertySchema.index({ city: 1, category: 1, status: 1 });
propertySchema.index({ partner: 1 });
propertySchema.index({ location: '2dsphere' });

// The shape the frontend already uses for a listing (see Frontend/src/data/listings.js).
propertySchema.methods.toListing = function toListing() {
  const p = this.toObject();
  return {
    id: p.slug,
    _id: p._id,
    category: p.category,
    title: p.title,
    city: p.city,
    locality: p.locality,
    address: p.address,
    lat: p.location.coordinates[1],
    lng: p.location.coordinates[0],
    rent: p.rent,
    unit: p.unit,
    monthly: p.monthly,
    deposit: p.deposit,
    maintenance: p.maintenance,
    electricity: p.electricity,
    token: p.token,
    photos: p.photos,
    amenities: p.amenities,
    rules: p.rules,
    facts: p.facts,
    vastu: p.vastu,
    about: p.about,
    owner: p.owner,
    status: p.status,
    verifiedOn: p.verifiedOn ? p.verifiedOn.toISOString().slice(0, 10) : null,
    featured: p.featured,
    rating: p.rating,
    reviews: p.reviewCount,
  };
};

export default mongoose.model('Property', propertySchema);
```

**`src/models/Unit.js`**

```javascript
import mongoose from 'mongoose';

// A type of bed, room, desk or cabin inside a property, with its own price and free count.
const unitSchema = new mongoose.Schema(
  {
    property: { type: mongoose.Schema.Types.ObjectId, ref: 'Property', required: true },
    key: { type: String, required: true }, // e.g. "twin", "deluxe", "cabin"
    name: { type: String, required: true },
    price: { type: Number, required: true, min: 0 },
    unit: { type: String, enum: ['bed', 'room', 'month', 'night', 'seat', 'cabin'], required: true },
    deposit: { type: Number, default: 0 },
    total: { type: Number, default: 1, min: 0 },
    free: { type: Number, default: 1, min: 0 },
  },
  { timestamps: true },
);

unitSchema.index({ property: 1, key: 1 }, { unique: true });

unitSchema.methods.toPublic = function toPublic() {
  const u = this.toObject();
  return { id: u.key, _id: u._id, name: u.name, price: u.price, unit: u.unit, deposit: u.deposit, total: u.total, free: u.free };
};

export default mongoose.model('Unit', unitSchema);
```

**`src/models/City.js`**

```javascript
import mongoose from 'mongoose';

const citySchema = new mongoose.Schema(
  {
    slug: { type: String, required: true, unique: true }, // "kurnool"
    name: { type: String, required: true },
    lat: Number,
    lng: Number,
    zoom: { type: Number, default: 13 },
    active: { type: Boolean, default: true },
    medians: { type: mongoose.Schema.Types.Mixed, default: {} }, // median rent per category
    landmarks: [{ key: String, name: String, lat: Number, lng: Number }],
  },
  { timestamps: true },
);

export default mongoose.model('City', citySchema);
```

**`src/models/Otp.js`**

```javascript
import mongoose from 'mongoose';

// A one-time code waiting to be used. MongoDB deletes it by itself when expiresAt passes (TTL index).
const otpSchema = new mongoose.Schema({
  key: { type: String, required: true }, // "login:9848012345", "email:<userId>", "sign:<bookingId>"
  codeHash: { type: String, required: true },
  attempts: { type: Number, default: 0 },
  expiresAt: { type: Date, required: true },
});

otpSchema.index({ key: 1 });
otpSchema.index({ expiresAt: 1 }, { expireAfterSeconds: 0 });

export default mongoose.model('Otp', otpSchema);
```

**`src/models/Visit.js`**

```javascript
import mongoose from 'mongoose';

const visitSchema = new mongoose.Schema(
  {
    property: { type: mongoose.Schema.Types.ObjectId, ref: 'Property', required: true },
    partner: { type: mongoose.Schema.Types.ObjectId, ref: 'Partner', required: true },
    tenant: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
    booking: { type: mongoose.Schema.Types.ObjectId, ref: 'Booking' },
    day: { type: String, required: true, match: /^\d{4}-\d{2}-\d{2}$/ }, // "2026-11-12"
    slot: { type: String, required: true }, // "4:00 pm"
    status: { type: String, enum: ['requested', 'confirmed', 'done', 'no-show', 'cancelled'], default: 'requested' },
  },
  { timestamps: true },
);

visitSchema.index({ property: 1, day: 1 });
visitSchema.index({ tenant: 1 });

export default mongoose.model('Visit', visitSchema);
```

**`src/models/Booking.js`**

```javascript
import mongoose from 'mongoose';

export const STAGES = ['enquiry', 'visit', 'reserved', 'signed', 'active', 'ended', 'cancelled'];

// One tenant's journey with one property: visit -> token paid -> signed -> moved in.
const bookingSchema = new mongoose.Schema(
  {
    code: { type: String, unique: true }, // short id shown to people, e.g. BK-M3PF17
    property: { type: mongoose.Schema.Types.ObjectId, ref: 'Property', required: true },
    partner: { type: mongoose.Schema.Types.ObjectId, ref: 'Partner', required: true },
    tenant: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
    unit: { type: mongoose.Schema.Types.ObjectId, ref: 'Unit' },
    unitName: String,
    price: Number, // copied from the unit when the tenant chooses it
    unitType: String, // bed / room / month / night / seat / cabin
    deposit: { type: Number, default: 0 },
    maintenance: { type: Number, default: 0 },
    electricity: { type: Number, default: 0 },
    token: { type: Number, default: 0 },
    stage: { type: String, enum: STAGES, default: 'enquiry' },
    channel: { type: String, default: 'Website' },
    start: Date, // move-in date
    tenantSnapshot: { name: String, phone: String, email: String, address: String },
    nudgedAt: Date, // when n8n last reminded about an unpaid token
  },
  { timestamps: true },
);

bookingSchema.index({ tenant: 1, createdAt: -1 });
bookingSchema.index({ partner: 1, stage: 1 });

bookingSchema.pre('save', async function setCode() {
  if (!this.code) this.code = `BK-${Date.now().toString(36).toUpperCase()}`;
});

export default mongoose.model('Booking', bookingSchema);
```

**`src/models/Payment.js`**

```javascript
import mongoose from 'mongoose';

const paymentSchema = new mongoose.Schema(
  {
    booking: { type: mongoose.Schema.Types.ObjectId, ref: 'Booking', required: true },
    tenant: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
    partner: { type: mongoose.Schema.Types.ObjectId, ref: 'Partner', required: true },
    type: { type: String, enum: ['token', 'rent', 'deposit', 'refund', 'service'], required: true },
    amount: { type: Number, required: true }, // whole rupees
    method: String, // upi / card / netbanking
    gateway: { type: String, default: 'razorpay' },
    orderId: { type: String, unique: true, sparse: true },
    paymentId: String,
    status: { type: String, enum: ['created', 'paid', 'failed', 'refunded'], default: 'created' },
    paidAt: Date,
  },
  { timestamps: true },
);

paymentSchema.index({ booking: 1 });
paymentSchema.index({ partner: 1, paidAt: -1 });

export default mongoose.model('Payment', paymentSchema);
```

**`src/models/Agreement.js`**

```javascript
import mongoose from 'mongoose';

const agreementSchema = new mongoose.Schema(
  {
    booking: { type: mongoose.Schema.Types.ObjectId, ref: 'Booking', required: true, unique: true },
    number: { type: String, required: true }, // LW/KUR/2026/M3PF17
    start: { type: Date, required: true },
    end: { type: Date, required: true },
    pdfUrl: String,
    fileId: String,
    sha256: String, // fingerprint of the PDF file
    signedAt: Date,
    eSignRef: String, // the e-sign provider's id, later
  },
  { timestamps: true },
);

agreementSchema.index({ end: 1 });

export default mongoose.model('Agreement', agreementSchema);
```

**`src/models/Review.js`**

```javascript
import mongoose from 'mongoose';

const reviewSchema = new mongoose.Schema(
  {
    property: { type: mongoose.Schema.Types.ObjectId, ref: 'Property', required: true },
    tenant: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
    stars: { type: Number, min: 1, max: 5, required: true },
    text: { type: String, maxlength: 600 },
  },
  { timestamps: true },
);

reviewSchema.index({ property: 1, createdAt: -1 });
reviewSchema.index({ property: 1, tenant: 1 }, { unique: true }); // one review per tenant per place

export default mongoose.model('Review', reviewSchema);
```

**`src/models/ServiceOrder.js`**

```javascript
import mongoose from 'mongoose';

const serviceOrderSchema = new mongoose.Schema(
  {
    service: { type: String, enum: ['movers', 'cleaning', 'painting', 'helpers'], required: true },
    tenant: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
    date: { type: String, required: true },
    price: { type: Number, required: true },
    status: { type: String, enum: ['requested', 'confirmed', 'done', 'cancelled'], default: 'requested' },
  },
  { timestamps: true },
);

serviceOrderSchema.index({ tenant: 1 });

export default mongoose.model('ServiceOrder', serviceOrderSchema);
```

**`src/models/Conversation.js`**

```javascript
import mongoose from 'mongoose';

// A chat between a tenant and an owner ("tenant"), or an owner's ticket to Lewise ("support").
const conversationSchema = new mongoose.Schema(
  {
    kind: { type: String, enum: ['tenant', 'support'], required: true },
    partner: { type: mongoose.Schema.Types.ObjectId, ref: 'Partner', required: true },
    tenant: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
    property: { type: mongoose.Schema.Types.ObjectId, ref: 'Property' },
    subject: String,
    topic: String,
    status: { type: String, enum: ['open', 'resolved'], default: 'open' },
    unreadForPartner: { type: Number, default: 0 },
    lastMessageAt: { type: Date, default: Date.now },
  },
  { timestamps: true },
);

conversationSchema.index({ partner: 1, kind: 1, lastMessageAt: -1 });

export default mongoose.model('Conversation', conversationSchema);
```

**`src/models/Message.js`**

```javascript
import mongoose from 'mongoose';

const messageSchema = new mongoose.Schema(
  {
    conversation: { type: mongoose.Schema.Types.ObjectId, ref: 'Conversation', required: true },
    from: { type: String, enum: ['tenant', 'partner', 'support'], required: true },
    text: { type: String, required: true, maxlength: 2000 },
  },
  { timestamps: true },
);

messageSchema.index({ conversation: 1, createdAt: 1 });

export default mongoose.model('Message', messageSchema);
```

**`src/models/Lead.js`**

```javascript
import mongoose from 'mongoose';

// A message from the Contact page.
const leadSchema = new mongoose.Schema(
  {
    name: { type: String, required: true },
    phone: { type: String, required: true },
    email: String,
    role: String,
    message: { type: String, required: true, maxlength: 2000 },
    status: { type: String, enum: ['new', 'contacted', 'closed'], default: 'new' },
  },
  { timestamps: true },
);

export default mongoose.model('Lead', leadSchema);
```

**`src/models/index.js`** — lets other files import any model from one place:

```javascript
// One import for every model: import { User, Property } from '../models/index.js';
export { default as User } from './User.js';
export { default as Partner } from './Partner.js';
export { default as Property } from './Property.js';
export { default as Unit } from './Unit.js';
export { default as City } from './City.js';
export { default as Otp } from './Otp.js';
export { default as Visit } from './Visit.js';
export { default as Booking, STAGES } from './Booking.js';
export { default as Payment } from './Payment.js';
export { default as Agreement } from './Agreement.js';
export { default as Review } from './Review.js';
export { default as ServiceOrder } from './ServiceOrder.js';
export { default as Conversation } from './Conversation.js';
export { default as Message } from './Message.js';
export { default as Lead } from './Lead.js';
```

### Step 3.2 — The seed script: `src/scripts/seed.js`

The sample listings already live in `Frontend/src/data/listings.js` and the unit prices in `Frontend/src/data/partner.js`. This script reads those two files directly, so the website and the database start with the same data. It creates the 3 cities, the 3 demo owner businesses (plus a sample owner for each flat, house and hotel that has none), every property and its units, and your admin account.

```javascript
// Loads the sample data from the frontend into MongoDB.
//   npm run seed         adds what is missing
//   npm run seed:fresh   empties the collections first, then loads everything again
import mongoose from 'mongoose';
import { connectDB } from '../config/db.js';
import { env } from '../config/env.js';
import { City, Partner, Property, Unit, User } from '../models/index.js';

const fresh = process.argv.includes('--fresh');
const data = (file) => import(new URL(`../../../Frontend/src/data/${file}`, import.meta.url));
const { CITIES, LANDMARKS, LOCALITY_MEDIANS, LISTINGS } = await data('listings.js');
const { PARTNERS, UNIT_TYPES } = await data('partner.js');

await connectDB(env.mongoUri);
if (fresh) {
  for (const model of [City, Partner, Property, Unit, User]) await model.deleteMany({});
  console.log('Emptied cities, partners, properties, units and users.');
}

// 1) Cities with their landmarks
for (const c of CITIES) {
  await City.updateOne(
    { slug: c.id },
    {
      slug: c.id, name: c.name, lat: c.lat, lng: c.lng, zoom: c.zoom, active: true, medians: LOCALITY_MEDIANS[c.id] || {},
      landmarks: LANDMARKS.filter((l) => l.city === c.id).map((l) => ({ key: l.id, name: l.name, lat: l.lat, lng: l.lng })),
    },
    { upsert: true },
  );
}

// 2) Your admin account (ADMIN_PHONE in .env)
if (env.adminPhone) {
  await User.updateOne({ phone: env.adminPhone }, { $set: { role: 'admin' }, $setOnInsert: { name: 'Lewise admin' } }, { upsert: true });
}

// 3) Owners: the three demo businesses, plus one "individual" owner for every flat, house or hotel without one
const digits = (p) => String(p).replace(/\D/g, '').slice(-10);
async function ensurePartner(seedKey, { owner, phone, business, type, plan, since, reply }) {
  let partner = await Partner.findOne({ seedKey });
  if (partner) return partner;
  const user = (await User.findOne({ phone })) || new User({ phone, name: owner });
  partner = await Partner.create({ owner: user._id, business, type, plan, phone: `+91 ${phone}`, since, reply, seedKey });
  user.role = 'partner';
  user.partnerId = partner._id;
  await user.save();
  return partner;
}

const partnerIds = {};
for (const p of Object.values(PARTNERS)) {
  const first = LISTINGS.find((l) => l.partnerId === p.id);
  partnerIds[p.id] = (
    await ensurePartner(p.id, {
      owner: p.owner, phone: digits(p.phone), business: p.business, type: p.type,
      plan: p.plan.startsWith('Pro') ? 'pro' : 'free', since: first?.owner?.since, reply: first?.owner?.reply,
    })
  )._id;
}

let samplePhone = 9000000100; // made-up numbers for sample owners
const DEFAULT_UNIT = { bed: 'Bed', room: 'Room', month: 'Entire place', night: 'Room per night', seat: 'Desk', cabin: 'Cabin' };
let added = 0;
for (const l of LISTINGS) {
  if (await Property.exists({ slug: l.id })) continue;
  let partner = partnerIds[l.partnerId];
  if (!partner) {
    samplePhone += 1;
    partner = (
      await ensurePartner(`owner-${l.id}`, {
        owner: l.owner.name, phone: String(samplePhone), business: l.owner.name,
        type: ['pg', 'hostel', 'startup'].includes(l.category) ? l.category : 'individual', plan: 'free',
        since: l.owner.since, reply: l.owner.reply,
      })
    )._id;
  }
  const property = await Property.create({
    slug: l.id, partner, category: l.category, title: l.title, city: l.city, locality: l.locality, address: l.address,
    location: { type: 'Point', coordinates: [l.lng, l.lat] },
    rent: l.rent, unit: l.unit, monthly: l.monthly, deposit: l.deposit, maintenance: l.maintenance, electricity: l.electricity, token: l.token,
    photos: l.photos, amenities: l.amenities, rules: l.rules, facts: l.facts, vastu: l.vastu, about: l.about, owner: l.owner,
    status: l.status || 'live', verifiedOn: l.verifiedOn ? new Date(l.verifiedOn) : new Date(), featured: Boolean(l.featured),
    rating: l.rating, reviewCount: l.reviews,
  });
  const units = UNIT_TYPES[l.id] || [
    { id: 'main', name: DEFAULT_UNIT[l.unit], price: l.rent, unit: l.unit, deposit: l.deposit,
      total: l.facts?.beds || l.facts?.rooms || l.facts?.seats || 1, free: l.facts?.available ?? 1 },
  ];
  await Unit.insertMany(units.map((u) => ({ property: property._id, key: u.id, name: u.name, price: u.price, unit: u.unit, deposit: u.deposit, total: u.total, free: u.free })));
  added += 1;
}

const counts = {
  cities: await City.countDocuments(), users: await User.countDocuments(), partners: await Partner.countDocuments(),
  properties: await Property.countDocuments(), units: await Unit.countDocuments(),
};
console.log(`Added ${added} listings. The database now has:`, counts);
console.log('Demo owner logins (code 123456 in development):', Object.values(PARTNERS).map((p) => `${p.business}: ${digits(p.phone)}`).join(' · '));
await mongoose.disconnect();
```

### Step 3.3 — Run it

In the second terminal (inside `Backend`):

```powershell
npm run seed
```

You see something like:

```
MongoDB connected: lewise
Added 25 listings. The database now has: { cities: 3, users: 18, partners: 17, properties: 25, units: 35 }
Demo owner logins (code 123456 in development): Sri Sai Stays: 9848021345 · Naidu Hostels & Stays: 9989044120 · Krishna Workspaces: 9000061872
```

Run `npm run seed` again: it adds nothing (it skips what exists). `npm run seed:fresh` empties those collections and loads everything again; use it whenever the sample data gets messy.

### Step 3.4 — Look at it in Compass

1. In Compass, click the **refresh** arrow next to Databases. Open `lewise`. You see `cities`, `partners`, `properties`, `units`, `users`. Delete the old `practice` collection if it is still there (hover → bin icon).
2. Open `properties` → you see 25 documents. Filter `{ "city": "kurnool" }` → 5 documents. Filter `{ "category": "pg", "rent": { "$lte": 6000 } }` → the cheap PGs.
3. Open the **Indexes** tab of `properties`: you see `slug_1`, `city_1_category_1_status_1`, `partner_1` and `location_2dsphere`.
4. Open the **Schema** tab → **Analyze** to see which fields exist and how often.
5. Open `users` → find your own number with role `admin`.

### Check

- Compass shows 25 `properties`, 3 `cities`, and the four indexes on `properties`.
- `git add .` then `git commit -m "Models and seed"`.

### If something goes wrong

| Message | Fix |
| --- | --- |
| `Cannot find module '.../Frontend/src/data/listings.js'` | The `Frontend` and `Backend` folders must sit side by side in `G:\RENTAL\Lewise`. |
| `E11000 duplicate key error` | Something already exists twice; run `npm run seed:fresh`. |
| `ValidationError: phone: Enter a 10-digit Indian mobile number` | `ADMIN_PHONE` in `.env` must be 10 digits starting 6–9, without +91 or spaces. |
| `Can't extract geo keys` | A listing has `lat`/`lng` missing or swapped; check the listing named in the error. |

---

## Phase 4 — Login with OTP (Week 2)

**Goal:** a person can sign up and log in with a mobile number and a 6-digit code, and the API knows who is logged in.

### How it works

1. **Send code** — `POST /api/auth/otp/send` with the phone number. The API makes a random 6-digit code, stores only a scrambled version (a hash) for 5 minutes, and asks n8n to send it. While developing, the code is also printed in your terminal, and `123456` always works.
2. **Verify** — `POST /api/auth/otp/verify` with the phone and code (and name, email, city for sign-up). If correct, the API creates the account if needed and puts a **login token** in a cookie called `lw_token`. The cookie is `httpOnly`: page scripts cannot read it, which blocks most token theft.
3. **Every later request** carries that cookie automatically. `GET /api/auth/me` answers "who am I". `POST /api/auth/logout` clears it.

Three roles share this one login: **tenant**, **partner** (an owner) and **admin** (you).

### Step 4.1 — Input rules: `src/routes/schemas.js`

These check data before your code uses it. For example, `phone` accepts `+91 98480 12345` and turns it into `9848012345`, and refuses `12345`.

```javascript
import { z } from 'zod';

// Reusable rules for incoming data.
export const phone = z
  .string()
  .transform((v) => v.replace(/\D/g, '').slice(-10))
  .refine((v) => /^[6-9]\d{9}$/.test(v), 'Enter a 10-digit Indian mobile number.');
export const code = z.string().regex(/^\d{6}$/, 'The code has 6 digits.');
export const email = z.string().trim().toLowerCase().email('Enter a valid email address.');
export const day = z.string().regex(/^\d{4}-\d{2}-\d{2}$/, 'Use the format YYYY-MM-DD.');
export const objectId = z.string().regex(/^[a-f\d]{24}$/i, 'Invalid id.');
export const lang = z.enum(['en', 'te', 'hi']);
export const cityId = z.string().trim().toLowerCase().min(2).max(40);
```

### Step 4.2 — The checker: `src/middleware/validate.js`

```javascript
// Checks req.body / req.query / req.params against a zod schema.
// The cleaned values are put on req.valid.body, req.valid.query or req.valid.params.
export const validate = (schema, where = 'body') => (req, res, next) => {
  const result = schema.safeParse(req[where] ?? {});
  if (!result.success) {
    return res.status(400).json({
      error: 'Please check the highlighted fields.',
      details: result.error.issues.map((i) => ({ field: i.path.join('.'), message: i.message })),
    });
  }
  req.valid = { ...(req.valid || {}), [where]: result.data };
  next();
};
```

### Step 4.3 — Limits against abuse: `src/middleware/limits.js`

```javascript
import rateLimit from 'express-rate-limit';

const options = (minutes, limit, message) => ({
  windowMs: minutes * 60 * 1000,
  limit,
  standardHeaders: 'draft-7',
  legacyHeaders: false,
  message: { error: message },
});

// Per computer (IP address): 10 login requests a minute.
export const authLimiter = rateLimit(options(1, 10, 'Too many tries. Wait a minute and try again.'));

// Per mobile number: 5 codes every 10 minutes, so nobody can flood someone's phone.
export const phoneLimiter = rateLimit({
  ...options(10, 5, 'Too many codes for this number. Try again in 10 minutes.'),
  keyGenerator: (req) => `phone:${String(req.body?.phone || '').replace(/\D/g, '').slice(-10)}`,
});

// Contact form and service bookings: 20 an hour per computer.
export const formLimiter = rateLimit(options(60, 20, 'Too many messages. Please try again later.'));
```

### Step 4.4 — Login cookie and access rules: `src/middleware/auth.js`

```javascript
import crypto from 'node:crypto';
import jwt from 'jsonwebtoken';
import User from '../models/User.js';
import { env } from '../config/env.js';

export const COOKIE = 'lw_token';
const WEEK = 7 * 24 * 3600 * 1000;

// After a correct OTP: put a signed login token in an httpOnly cookie (page scripts cannot read it).
export function setLoginCookie(res, user) {
  const token = jwt.sign({ sub: user._id.toString(), role: user.role }, env.jwtSecret, { expiresIn: '7d' });
  res.cookie(COOKIE, token, { httpOnly: true, sameSite: 'lax', secure: env.isProd, maxAge: WEEK, path: '/' });
}

export function clearLoginCookie(res) {
  res.clearCookie(COOKIE, { httpOnly: true, sameSite: 'lax', secure: env.isProd, path: '/' });
}

// Only logged-in people may continue. Puts the user document on req.user.
export async function requireAuth(req, res, next) {
  const token = req.cookies?.[COOKIE];
  if (!token) return res.status(401).json({ error: 'Please log in first.' });
  try {
    const payload = jwt.verify(token, env.jwtSecret);
    const user = await User.findById(payload.sub);
    if (!user) return res.status(401).json({ error: 'Account not found. Please log in again.' });
    req.user = user;
    next();
  } catch {
    return res.status(401).json({ error: 'Your session has ended. Please log in again.' });
  }
}

// Only these roles may continue, e.g. requireRole('partner') or requireRole('admin').
export const requireRole = (...roles) => (req, res, next) =>
  roles.includes(req.user?.role) ? next() : res.status(403).json({ error: 'You do not have access to this.' });

// Only n8n may call /api/internal/*: it must send the shared secret in the x-lewise-secret header.
export function requireN8n(req, res, next) {
  const sent = Buffer.from(String(req.get('x-lewise-secret') || ''));
  const expected = Buffer.from(env.n8nSecret);
  const ok = env.n8nSecret && sent.length === expected.length && crypto.timingSafeEqual(sent, expected);
  if (!ok) return res.status(401).json({ error: 'Wrong or missing x-lewise-secret header.' });
  next();
}
```

### Step 4.5 — Talking to n8n: `src/services/n8n.js`

Until Phase 8, `N8N_WEBHOOK_URL` is empty, so this only prints what it would have sent. That lets you see every automation's data in the terminal before n8n exists.

```javascript
import { env } from '../config/env.js';

// Tell n8n that something happened. n8n decides who gets a WhatsApp, SMS, email or Telegram message.
// It never throws: a messaging problem must not break a booking or a payment.
export async function emit(event, data = {}) {
  const body = { event, at: new Date().toISOString(), ...data };
  if (!env.n8nUrl) {
    console.log(`[n8n] ${event} (N8N_WEBHOOK_URL is empty, so nothing was sent)`, JSON.stringify(body));
    return;
  }
  try {
    const res = await fetch(`${env.n8nUrl}/${event}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'x-lewise-secret': env.n8nSecret },
      body: JSON.stringify(body),
      signal: AbortSignal.timeout(8000),
    });
    if (!res.ok) console.warn(`[n8n] ${event} answered ${res.status}. Is the workflow published?`);
  } catch (err) {
    console.warn(`[n8n] ${event} could not be sent: ${err.message}`);
  }
}
```

### Step 4.6 — Making and checking codes: `src/services/otp.js`

```javascript
import crypto from 'node:crypto';
import { Otp } from '../models/index.js';
import { env } from '../config/env.js';
import { httpError } from '../utils/http.js';

const MINUTES = 5;
const MAX_TRIES = 5;
const hash = (code) => crypto.createHmac('sha256', env.jwtSecret).update(String(code)).digest('hex');

// Makes a new 6-digit code for a key such as "login:9848012345" and returns it (to send by SMS / email).
export async function createCode(key) {
  const code = String(crypto.randomInt(100000, 1000000));
  await Otp.deleteMany({ key });
  await Otp.create({ key, codeHash: hash(code), expiresAt: new Date(Date.now() + MINUTES * 60 * 1000) });
  if (!env.isProd) console.log(`[otp] ${key} -> ${code}   (development only: 123456 also works)`);
  return code;
}

// Throws a clear error if the code is wrong, expired or tried too often. Deletes it once used.
export async function checkCode(key, code) {
  if (!env.isProd && String(code) === '123456') {
    await Otp.deleteMany({ key });
    return true;
  }
  const otp = await Otp.findOne({ key });
  if (!otp || otp.expiresAt < new Date()) throw httpError(400, 'This code has expired. Ask for a new one.');
  if (otp.attempts >= MAX_TRIES) throw httpError(429, 'Too many wrong codes. Ask for a new one.');
  const a = Buffer.from(otp.codeHash);
  const b = Buffer.from(hash(code));
  if (a.length !== b.length || !crypto.timingSafeEqual(a, b)) {
    otp.attempts += 1;
    await otp.save();
    throw httpError(400, 'That code is not right.');
  }
  await Otp.deleteOne({ _id: otp._id });
  return true;
}
```

### Step 4.7 — The login routes: `src/routes/auth.js`

```javascript
import { Router } from 'express';
import { z } from 'zod';
import { User } from '../models/index.js';
import { validate } from '../middleware/validate.js';
import { authLimiter, phoneLimiter } from '../middleware/limits.js';
import { clearLoginCookie, requireAuth, setLoginCookie } from '../middleware/auth.js';
import { checkCode, createCode } from '../services/otp.js';
import { emit } from '../services/n8n.js';
import { code, cityId, email, lang, phone } from './schemas.js';

const router = Router();
router.use(authLimiter);

// 1) Send a login or sign-up code by SMS (through n8n).
const sendSchema = z.object({ phone, purpose: z.enum(['login', 'signup']).default('login'), lang: lang.default('en') });
router.post('/otp/send', phoneLimiter, validate(sendSchema), async (req, res) => {
  const { phone: mobile, purpose, lang: language } = req.valid.body;
  const user = await User.findOne({ phone: mobile });
  if (purpose === 'login' && !user) return res.status(404).json({ error: 'No account uses this number yet. Create an account first.' });
  if (purpose === 'signup' && user) return res.status(409).json({ error: 'An account with this number already exists. Log in instead.' });
  const otp = await createCode(`login:${mobile}`);
  emit('send-otp', { phone: mobile, code: otp, lang: user?.lang || language, name: user?.name || '' });
  res.json({ sent: true, expiresInMinutes: 5 });
});

// 2) Check the code. Creates the account on sign-up, then sets the login cookie.
const verifySchema = z.object({
  phone,
  code,
  signup: z
    .object({
      name: z.string().trim().min(2, 'Enter your full name.').max(80),
      email: email.optional().or(z.literal('')),
      city: cityId.default('vijayawada'),
      occupation: z.string().max(40).optional(),
      lang: lang.optional(),
    })
    .optional(),
});
router.post('/otp/verify', validate(verifySchema), async (req, res) => {
  const { phone: mobile, code: otp, signup } = req.valid.body;
  await checkCode(`login:${mobile}`, otp);
  let user = await User.findOne({ phone: mobile });
  if (!user && !signup) return res.status(404).json({ error: 'No account uses this number yet. Create an account first.' });
  if (!user) {
    user = await User.create({ phone: mobile, role: 'tenant', ...signup, email: signup.email || undefined });
    emit('user-signed-up', { name: user.name, phone: user.phone, email: user.email, city: user.city, lang: user.lang });
  }
  setLoginCookie(res, user);
  res.json({ user: user.toPublic() });
});

// 3) Who is logged in? The website calls this when it opens.
router.get('/me', requireAuth, (req, res) => res.json({ user: req.user.toPublic() }));

// 4) Log out.
router.post('/logout', (req, res) => {
  clearLoginCookie(res);
  res.json({ ok: true });
});

export default router;
```

### Step 4.8 — Add the routes to `src/app.js`

At the top, under the other imports:

```javascript
import authRoutes from './routes/auth.js';
```

At the `ROUTES` line:

```javascript
app.use('/api/auth', authRoutes);
```

Save. The server restarts by itself.

### Step 4.9 — Test it with Thunder Client

1. Click the **Thunder Client** icon (lightning) in VS Code → **New Request**.
2. **Sign-up, send code:** method `POST`, URL `http://localhost:4000/api/auth/otp/send`, tab **Body → JSON**:

```json
{ "phone": "9876543210", "purpose": "signup" }
```

Click **Send**. Answer: `{ "sent": true, "expiresInMinutes": 5 }`. The API terminal shows `[otp] login:9876543210 -> 482913` and `[n8n] send-otp ...`.

3. **Sign-up, verify:** `POST http://localhost:4000/api/auth/otp/verify`

```json
{ "phone": "9876543210", "code": "123456", "signup": { "name": "Ravi Teja", "email": "ravi@example.com", "city": "kurnool", "occupation": "Student" } }
```

Answer: `{ "user": { "id": "...", "role": "tenant", "name": "Ravi Teja", ... } }`. Open the response's **Cookies** tab: `lw_token` is there. Thunder Client keeps it and sends it with your next requests to `localhost:4000`.

4. **Who am I:** `GET http://localhost:4000/api/auth/me` → your user. 
5. **Log out:** `POST http://localhost:4000/api/auth/logout` → then `/me` again → `401 Please log in first.`
6. **Log in again:** send code with `"purpose": "login"`, verify **without** the `signup` part.
7. **Owner login:** send + verify with `9848021345` (Sri Sai Stays). `/me` now shows `"role": "partner"`.
8. In Compass, open `users`: Ravi Teja is there. Open `otps`: it is empty, because used codes are deleted.
9. Save these requests: in Thunder Client create a **Collection** called `Lewise` and drag each request into it, so you can re-run them later.

If Thunder Client does not keep the cookie, copy the `lw_token` value from the Cookies tab and add a header `Cookie` with value `lw_token=<paste>` to the request.

### Check

- Sign-up, log-in, `/me` and log-out all behave as above.
- Wrong code `111111` answers `That code is not right.`; the 6th wrong try answers `Too many wrong codes`.
- Logging in with a number that has no account answers `No account uses this number yet.`
- Commit: `git add .` → `git commit -m "OTP login"`.

### Sending real SMS later (India)

Indian rules (TRAI DLT) require registering your business, a 6-letter sender ID (for example `LEWISE`) and the exact OTP message text on a DLT portal (Jio, Airtel, Vi or BSNL) before any app sends SMS. It usually takes about a week and needs a PAN or GST. After approval, an SMS provider such as MSG91 or 2Factor sends the codes; n8n calls it in the `send-otp` workflow (Phase 8). Until then, the code shows in your terminal and in your team's Telegram.

---

## Phase 5 — Listings, visits, contact form and profile (Week 3)

**Goal:** the API serves cities and listings, books visits, saves Contact messages, and lets a tenant edit their profile, upload a photo and save places.

### Step 5.1 — File storage: `src/services/storage.js`

Photos and agreement PDFs are saved in `Backend/uploads/` for now and served at `http://localhost:4000/api/uploads/...`. When you add a Cloudinary key later (Phase 12), the same code stores them online instead.

```javascript
import crypto from 'node:crypto';
import fs from 'node:fs/promises';
import path from 'node:path';
import { v2 as cloudinary } from 'cloudinary';
import { env } from '../config/env.js';

// Where uploads go when CLOUDINARY_URL is empty: Backend/uploads (served at /api/uploads).
export const UPLOAD_DIR = path.resolve('uploads');

// Saves a file and returns { url, id }. Cloudinary when configured, else the local uploads folder.
export async function saveFile(buffer, { folder, filename, kind = 'image' }) {
  if (env.cloudinary) {
    return new Promise((resolve, reject) => {
      const stream = cloudinary.uploader.upload_stream(
        { folder: `lewise/${folder}`, resource_type: kind === 'image' ? 'image' : 'raw' },
        (err, result) => (err ? reject(err) : resolve({ url: result.secure_url, id: `cld:${kind}:${result.public_id}` })),
      );
      stream.end(buffer);
    });
  }
  const dir = path.join(UPLOAD_DIR, folder);
  await fs.mkdir(dir, { recursive: true });
  const safe = `${crypto.randomBytes(12).toString('hex')}-${String(filename).replace(/[^a-zA-Z0-9.-]/g, '_')}`;
  await fs.writeFile(path.join(dir, safe), buffer);
  return { url: `${env.publicUrl}/api/uploads/${folder}/${safe}`, id: `local:${folder}/${safe}` };
}

export async function removeFile(id) {
  if (!id) return;
  try {
    if (id.startsWith('cld:')) {
      const [, kind, ...rest] = id.split(':'); // "cld:image:lewise/avatars/abc"
      await cloudinary.uploader.destroy(rest.join(':'), { resource_type: kind === 'image' ? 'image' : 'raw' });
    } else if (id.startsWith('local:')) {
      await fs.unlink(path.join(UPLOAD_DIR, id.slice(6)));
    }
  } catch (err) {
    console.warn(`[storage] could not delete ${id}: ${err.message}`);
  }
}
```

### Step 5.2 — Cities: `src/routes/cities.js`

```javascript
import { Router } from 'express';
import { City, Property } from '../models/index.js';

const router = Router();

// Cities, their landmarks and how many live places each has (for the city menu and landing page).
router.get('/', async (req, res) => {
  const [cities, counts] = await Promise.all([
    City.find({ active: true }).sort({ name: 1 }).lean(),
    Property.aggregate([{ $match: { status: 'live' } }, { $group: { _id: '$city', n: { $sum: 1 } } }]),
  ]);
  const count = Object.fromEntries(counts.map((c) => [c._id, c.n]));
  res.json({
    items: cities.map((c) => ({
      id: c.slug,
      name: c.name,
      lat: c.lat,
      lng: c.lng,
      zoom: c.zoom,
      medians: c.medians,
      places: count[c.slug] || 0,
      landmarks: c.landmarks.map((l) => ({ id: l.key, city: c.slug, name: l.name, lat: l.lat, lng: l.lng })),
    })),
  });
});

export default router;
```

### Step 5.3 — Listings and search: `src/routes/properties.js`

Search supports every filter the website has: city, category, text, budget, "near a college" (distance from a landmark, using the map index), gender, vastu and sort. Each listing comes back in the same shape as `Frontend/src/data/listings.js`, so the pages need no changes to show it.

```javascript
import { Router } from 'express';
import { z } from 'zod';
import { City, Property, Review, Unit } from '../models/index.js';
import { validate } from '../middleware/validate.js';
import { escapeRegex, httpError } from '../utils/http.js';
import { cityId } from './schemas.js';

const router = Router();

const searchSchema = z.object({
  city: cityId.default('vijayawada'),
  cat: z.enum(['all', 'pg', 'hostel', 'hotel', 'flat', 'house', 'startup']).default('all'),
  q: z.string().trim().max(60).optional(),
  max: z.coerce.number().int().positive().optional(),
  near: z.string().max(30).optional(),
  within: z.coerce.number().min(0.5).max(30).default(3),
  gender: z.string().max(20).optional(),
  vastu: z.string().max(20).optional(),
  sort: z.enum(['recommended', 'low', 'high', 'rating', 'newest']).default('recommended'),
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(50).default(24),
});

const SORTS = {
  recommended: { featured: -1, rating: -1 },
  low: { rent: 1 },
  high: { rent: -1 },
  rating: { rating: -1 },
  newest: { verifiedOn: -1 },
};

// GET /api/properties?city=kurnool&cat=pg&max=8000&near=kmc&within=3&sort=low
router.get('/', validate(searchSchema, 'query'), async (req, res) => {
  const { city, cat, q, max, near, within, gender, vastu, sort, page, limit } = req.valid.query;
  const filter = { city, status: 'live' };
  if (cat !== 'all') filter.category = cat;
  if (q) filter.$or = [{ title: new RegExp(escapeRegex(q), 'i') }, { locality: new RegExp(escapeRegex(q), 'i') }];
  if (max) filter.rent = { $lte: max };
  if (gender && gender !== 'any') filter['facts.gender'] = { $in: [gender, 'Any', null] };
  if (vastu && vastu !== 'any') filter['vastu.entrance'] = vastu;
  if (near) {
    const c = await City.findOne({ slug: city }, { landmarks: 1 }).lean();
    const lm = c?.landmarks.find((l) => l.key === near);
    if (lm) filter.location = { $geoWithin: { $centerSphere: [[lm.lng, lm.lat], within / 6378.1] } }; // km / Earth radius
  }
  const [docs, total] = await Promise.all([
    Property.find(filter).sort(SORTS[sort]).skip((page - 1) * limit).limit(limit),
    Property.countDocuments(filter),
  ]);
  res.json({ items: docs.map((d) => d.toListing()), total, page, pages: Math.ceil(total / limit) });
});

// GET /api/properties/:slug -> one listing with its units and latest reviews
router.get('/:slug', async (req, res) => {
  const property = await Property.findOne({ slug: req.params.slug, status: { $ne: 'review' } });
  if (!property) throw httpError(404, 'This listing was not found.');
  const [units, reviews] = await Promise.all([
    Unit.find({ property: property._id }).sort({ price: 1 }),
    Review.find({ property: property._id }).sort({ createdAt: -1 }).limit(10).populate('tenant', 'name').lean(),
  ]);
  Property.updateOne({ _id: property._id }, { $inc: { views: 1 } }).exec(); // count the view, don't wait
  res.json({
    listing: property.toListing(),
    units: units.map((u) => u.toPublic()),
    reviews: reviews.map((r) => ({ stars: r.stars, text: r.text, name: r.tenant?.name?.split(' ')[0], at: r.createdAt })),
  });
});

export default router;
```

### Step 5.4 — Visits: `src/routes/visits.js`

Booking a visit also starts a **booking** at the stage `visit`, so the owner sees it in their pipeline, and tells n8n so the owner gets a message.

```javascript
import { Router } from 'express';
import { z } from 'zod';
import { Booking, Partner, Property, Visit } from '../models/index.js';
import { requireAuth } from '../middleware/auth.js';
import { validate } from '../middleware/validate.js';
import { emit } from '../services/n8n.js';
import { httpError } from '../utils/http.js';
import { day } from './schemas.js';

const router = Router();

// POST /api/visits  { propertyId: "sri-sai-ladies-pg", day: "2026-11-12", slot: "4:00 pm" }
const schema = z.object({ propertyId: z.string().min(2), day, slot: z.string().min(3).max(20) });
router.post('/', requireAuth, validate(schema), async (req, res) => {
  const { propertyId, day: visitDay, slot } = req.valid.body;
  if (visitDay < new Date().toISOString().slice(0, 10)) throw httpError(400, 'Pick today or a later day.');
  const property = await Property.findOne({ slug: propertyId, status: 'live' });
  if (!property) throw httpError(404, 'This listing was not found.');
  const partner = await Partner.findById(property.partner).populate('owner', 'name phone lang');
  const me = req.user;

  // Re-use the tenant's open booking for this place, or start one at the "visit" stage.
  let booking = await Booking.findOne({ tenant: me._id, property: property._id, stage: { $in: ['enquiry', 'visit'] } });
  if (!booking) {
    booking = new Booking({ tenant: me._id, property: property._id, partner: property.partner, token: property.token });
  }
  booking.stage = 'visit';
  booking.tenantSnapshot = { name: me.name, phone: me.phone, email: me.email, address: me.address };
  await booking.save();

  const visit = await Visit.create({ property: property._id, partner: property.partner, tenant: me._id, booking: booking._id, day: visitDay, slot });

  emit('visit-booked', {
    visitId: visit._id,
    day: visitDay,
    slot,
    property: { title: property.title, address: property.address, lat: property.location.coordinates[1], lng: property.location.coordinates[0] },
    tenant: { name: me.name, phone: me.phone, email: me.email, lang: me.lang },
    owner: { name: partner?.owner?.name || property.owner?.name, phone: partner?.phone || partner?.owner?.phone, lang: partner?.owner?.lang || 'en' },
  });
  res.status(201).json({ visit: { id: visit._id, day: visitDay, slot, status: visit.status }, booking: { id: booking._id, code: booking.code, stage: booking.stage } });
});

export default router;
```

### Step 5.5 — Contact form: `src/routes/contact.js`

```javascript
import { Router } from 'express';
import { z } from 'zod';
import { Lead } from '../models/index.js';
import { formLimiter } from '../middleware/limits.js';
import { validate } from '../middleware/validate.js';
import { emit } from '../services/n8n.js';
import { email, phone } from './schemas.js';

const router = Router();

const schema = z.object({
  name: z.string().trim().min(2, 'Tell us your name.').max(80),
  phone,
  email: email.optional().or(z.literal('')),
  role: z.string().max(40).optional(),
  message: z.string().trim().min(5, 'Add a line or two about what you need.').max(2000),
});

router.post('/', formLimiter, validate(schema), async (req, res) => {
  const lead = await Lead.create({ ...req.valid.body, email: req.valid.body.email || undefined });
  emit('new-lead', { id: lead._id, name: lead.name, phone: lead.phone, email: lead.email, role: lead.role, message: lead.message });
  res.status(201).json({ ok: true });
});

export default router;
```

### Step 5.6 — Profile, photo, email and ID checks, saved places: `src/routes/me.js`

```javascript
import { Router } from 'express';
import multer from 'multer';
import { z } from 'zod';
import { Booking, Property } from '../models/index.js';
import { requireAuth } from '../middleware/auth.js';
import { validate } from '../middleware/validate.js';
import { checkCode, createCode } from '../services/otp.js';
import { emit } from '../services/n8n.js';
import { removeFile, saveFile } from '../services/storage.js';
import { httpError } from '../utils/http.js';
import { cityId, code, email, lang, phone } from './schemas.js';

const router = Router();
router.use(requireAuth);

// Profile photos: images only, up to 5 MB, kept in memory until saved.
export const imageUpload = multer({
  storage: multer.memoryStorage(),
  limits: { fileSize: 5 * 1024 * 1024 },
  fileFilter: (req, file, cb) => cb(null, /^image\/(jpeg|png|webp)$/.test(file.mimetype)),
});

router.get('/profile', (req, res) => res.json({ user: req.user.toPublic() }));

const profileSchema = z
  .object({
    name: z.string().trim().min(2).max(80),
    email: email.or(z.literal('')),
    dob: z.string().max(10),
    gender: z.string().max(20),
    occupation: z.string().max(40),
    org: z.string().max(80),
    city: cityId,
    address: z.string().trim().max(300),
    emergencyName: z.string().max(80),
    emergencyPhone: phone.or(z.literal('')),
    lang,
  })
  .partial()
  .strict(); // any other field (role, phone, idVerified ...) is refused

router.patch('/profile', validate(profileSchema), async (req, res) => {
  const patch = req.valid.body;
  if (patch.email !== undefined && patch.email !== (req.user.email || '')) patch.emailVerified = false;
  req.user.set(patch);
  await req.user.save();
  res.json({ user: req.user.toPublic() });
});

router.post('/photo', imageUpload.single('photo'), async (req, res) => {
  if (!req.file) throw httpError(400, 'Choose a JPG, PNG or WebP photo under 5 MB.');
  const saved = await saveFile(req.file.buffer, { folder: 'avatars', filename: `${req.user._id}.jpg` });
  await removeFile(req.user.photoId);
  req.user.photo = saved.url;
  req.user.photoId = saved.id;
  await req.user.save();
  res.json({ user: req.user.toPublic() });
});

router.delete('/photo', async (req, res) => {
  await removeFile(req.user.photoId);
  req.user.photo = undefined;
  req.user.photoId = undefined;
  await req.user.save();
  res.json({ user: req.user.toPublic() });
});

// Email check: send a code, then confirm it.
router.post('/email/send-code', async (req, res) => {
  if (!req.user.email) throw httpError(400, 'Add an email address first.');
  const otp = await createCode(`email:${req.user._id}`);
  emit('email-code', { email: req.user.email, name: req.user.name, code: otp, lang: req.user.lang });
  res.json({ sent: true });
});
router.post('/email/verify', validate(z.object({ code })), async (req, res) => {
  await checkCode(`email:${req.user._id}`, req.valid.body.code);
  req.user.emailVerified = true;
  await req.user.save();
  res.json({ user: req.user.toPublic() });
});

// ID check (demo): stores only the document type and its last four characters.
const idSchema = z.object({
  idType: z.enum(['Aadhaar (via DigiLocker)', 'PAN card', 'Passport', 'Driving licence']),
  idLast4: z.string().trim().toUpperCase().regex(/^[0-9A-Z]{4}$/, 'Enter exactly 4 letters or digits.'),
});
router.post('/id-verify', validate(idSchema), async (req, res) => {
  req.user.set({ ...req.valid.body, idVerified: true });
  await req.user.save();
  res.json({ user: req.user.toPublic() });
});

// Saved places (the heart button).
router.get('/saved', async (req, res) => {
  const items = await Property.find({ _id: { $in: req.user.saved }, status: 'live' });
  res.json({ items: items.map((p) => p.toListing()) });
});
router.put('/saved/:slug', async (req, res) => {
  const p = await Property.findOne({ slug: req.params.slug }, { _id: 1 });
  if (!p) throw httpError(404, 'This listing was not found.');
  await req.user.updateOne({ $addToSet: { saved: p._id } });
  res.json({ ok: true });
});
router.delete('/saved/:slug', async (req, res) => {
  const p = await Property.findOne({ slug: req.params.slug }, { _id: 1 });
  if (p) await req.user.updateOne({ $pull: { saved: p._id } });
  res.json({ ok: true });
});

// The tenant's bookings, newest first, with the place they belong to.
router.get('/bookings', async (req, res) => {
  const bookings = await Booking.find({ tenant: req.user._id }).sort({ createdAt: -1 }).populate('property');
  res.json({
    items: bookings.map((b) => ({
      id: b._id,
      code: b.code,
      stage: b.stage,
      unitName: b.unitName,
      price: b.price,
      token: b.token,
      start: b.start,
      createdAt: b.createdAt,
      listing: b.property ? b.property.toListing() : null,
    })),
  });
});

export default router;
```

### Step 5.7 — Add them to `src/app.js`

Imports at the top:

```javascript
import { UPLOAD_DIR } from './services/storage.js';
import cityRoutes from './routes/cities.js';
import propertyRoutes from './routes/properties.js';
import visitRoutes from './routes/visits.js';
import contactRoutes from './routes/contact.js';
import meRoutes from './routes/me.js';
```

Just **above** the `app.get('/api/health' ...)` line, serve the uploads folder:

```javascript
app.use('/api/uploads', express.static(UPLOAD_DIR, { maxAge: '7d' }));
```

At the `ROUTES` line, under the auth line:

```javascript
app.use('/api/cities', cityRoutes);
app.use('/api/properties', propertyRoutes);
app.use('/api/visits', visitRoutes);
app.use('/api/contact', contactRoutes);
app.use('/api/me', meRoutes);
```

### Step 5.8 — Test with Thunder Client

Stay logged in as Ravi (the tenant) from Phase 4.

| # | Request | What you should see |
| --- | --- | --- |
| 1 | `GET /api/cities` | 3 cities, each with landmarks and `places` |
| 2 | `GET /api/properties?city=kurnool` | `total: 5` and 5 listings |
| 3 | `GET /api/properties?city=vijayawada&cat=pg&max=7000&sort=low` | Only PGs up to ₹7,000, cheapest first |
| 4 | `GET /api/properties?city=vijayawada&near=pbsc&within=2` | Places within 2 km of PB Siddhartha College |
| 5 | `GET /api/properties/kurnool-2bhk-venkataramana` | The listing, its `units`, `reviews: []` |
| 6 | `POST /api/visits` body `{ "propertyId": "kurnool-2bhk-venkataramana", "day": "2026-12-01", "slot": "4:00 pm" }` | `201` with the visit and a booking code; the terminal prints `[n8n] visit-booked` with owner and tenant details |
| 7 | `POST /api/contact` body `{ "name": "Test", "phone": "9876500000", "message": "Do you have PGs near KMC?" }` | `{ "ok": true }`, and a `leads` collection in Compass |
| 8 | `PATCH /api/me/profile` body `{ "address": "H.No. 4-12, Gandhi Road, Adoni, Kurnool 518301", "lang": "te" }` | The updated user |
| 9 | `POST /api/me/photo`: **Body → Form**, tick **Files**, field name `photo`, choose a JPG | The user with a `photo` URL; open it in the browser |
| 10 | `PUT /api/me/saved/sri-sai-ladies-pg`, then `GET /api/me/saved` | One saved listing |
| 11 | `POST /api/me/id-verify` body `{ "idType": "PAN card", "idLast4": "1234" }` | `idVerified: true` |
| 12 | `PATCH /api/me/profile` body `{ "role": "admin" }` | `400` — the profile route refuses fields it does not allow |

### Check

- All 12 requests answer as shown; Compass shows the new `visits`, `bookings` and `leads` documents.
- Commit: `git commit -am "Listings, visits, profile"` (the `-a` adds changed files; new files still need `git add .` first).

### If something goes wrong

| Problem | Fix |
| --- | --- |
| `401 Please log in first.` | The cookie was lost: verify the OTP again (Phase 4, Step 4.9). |
| Search returns `total: 0` for `near=` | The landmark id must exist in that city (`pbsc` is in Vijayawada, `kmc` in Kurnool). |
| Photo upload answers `Choose a JPG, PNG or WebP photo under 5 MB.` | The field name must be exactly `photo`, and the file must be an image under 5 MB. |

---

## Phase 6 — Bookings, payments and the agreement PDF (Week 4)

**Goal:** a tenant can fill in their details, pay the token, sign with a code and get a real PDF agreement. Payments work in **fake mode** first (no payment account needed), then in **Stripe test mode**. Razorpay stays available as a second option: one line in `.env` (`PAYMENT_PROVIDER=razorpay`) switches to it.

The flow, as the website shows it:

```
POST /api/bookings              "Who is moving in?" — name, email, address, chosen unit
POST /api/payments/token        starts the token payment (Stripe: a Checkout page address)
   (the tenant pays on Stripe's page — Phase 10)
POST /api/payments/verify       asks Stripe if the money really arrived → booking becomes "reserved"
POST /api/bookings/:id/sign/send-code
POST /api/bookings/:id/sign     checks the code, draws the PDF → booking becomes "signed"
```

Prices always come from the database, never from the browser, so nobody can pay ₹1 by editing the page.

### Step 6.1 — The agreement PDF: `src/services/agreement.js`

It has the same sections as the agreement page: number, both parties with addresses, the premises and chosen unit, the term, a payment table with the balance due at move-in, the clauses and signatures. It also computes a SHA-256 fingerprint of the file, so anyone can later prove the PDF was not changed.

```javascript
import crypto from 'node:crypto';
import PDFDocument from 'pdfkit';

// The built-in PDF fonts have no ₹ sign, so amounts are written "Rs. 11,500".
const rs = (n) => `Rs. ${Number(n || 0).toLocaleString('en-IN')}`;
const day = (d) => new Date(d).toLocaleDateString('en-IN', { day: 'numeric', month: 'long', year: 'numeric', timeZone: 'Asia/Kolkata' });
const PER = { bed: 'per bed per month', room: 'per room per month', month: 'per month', night: 'per night', seat: 'per seat per month', cabin: 'per cabin per month' };

export function balanceAtMoveIn(b) {
  const maintenance = b.unitType === 'night' ? 0 : b.maintenance || 0;
  const atMoveIn = (b.price || 0) + (b.deposit || 0) + maintenance;
  return { maintenance, atMoveIn, balance: Math.max(0, atMoveIn - (b.token || 0)) };
}

// Builds the leave-and-licence agreement PDF. Returns { buffer, sha256 }.
export function buildAgreementPdf({ number, booking, property, owner, start, end, payment, signedAt }) {
  return new Promise((resolve, reject) => {
    const doc = new PDFDocument({ size: 'A4', margin: 50, info: { Title: `Agreement ${number}` } });
    const chunks = [];
    doc.on('data', (c) => chunks.push(c));
    doc.on('error', reject);
    doc.on('end', () => {
      const buffer = Buffer.concat(chunks);
      resolve({ buffer, sha256: crypto.createHash('sha256').update(buffer).digest('hex') });
    });

    const t = booking.tenantSnapshot || {};
    const commercial = property.category === 'startup';
    const { maintenance, balance } = balanceAtMoveIn(booking);
    const h = (text) => doc.moveDown(0.8).font('Helvetica-Bold').fontSize(12).fillColor('#0E5A62').text(text).moveDown(0.3).font('Helvetica').fontSize(10).fillColor('#111');
    const row = (k, v) => doc.font('Helvetica-Bold').text(`${k}: `, { continued: true }).font('Helvetica').text(v || '-');

    doc.font('Helvetica-Bold').fontSize(18).fillColor('#0E5A62').text('Lewise');
    doc.fontSize(14).fillColor('#111').text(commercial ? 'Commercial leave and licence agreement' : 'Residential leave and licence agreement');
    doc.font('Helvetica').fontSize(9).fillColor('#555').text(`Agreement no. ${number}   ·   Made on ${day(signedAt || new Date())}   ·   ${property.city}, Andhra Pradesh`);

    h('Parties');
    row('Licensor (owner)', owner?.name);
    row('Owner address', property.address);
    row('Licensee (tenant)', t.name);
    row('Mobile', t.phone ? `+91 ${t.phone}` : '');
    row('Email', t.email);
    row('Permanent address', t.address);

    h('1. The premises');
    row('Type', property.category);
    row('Property', property.title);
    row('Chosen unit', booking.unitName);
    row('Full address', property.address);

    h('2. Term');
    row('Start date', day(start));
    row('End date', day(end));
    row('Lock-in', 'None. 30 days notice from either side.');

    h('3. Payments');
    row('Licence fee (rent)', `${rs(booking.price)} ${PER[booking.unitType] || ''}, due by the 5th`);
    if (maintenance) row('Maintenance', `${rs(maintenance)} per month, with the rent`);
    if (booking.deposit) row('Security deposit (refundable)', `${rs(booking.deposit)}, once at move-in`);
    row('Token already paid', `${rs(booking.token)} on ${day(payment?.paidAt || booking.updatedAt)} (payment ID ${payment?.paymentId || '-'})`);
    doc.font('Helvetica-Bold').text(`Balance to pay at move-in: ${rs(balance)}`).font('Helvetica').fontSize(9).fillColor('#555').text('First rent + deposit + maintenance - token').fontSize(10).fillColor('#111');

    h('4. Terms');
    [
      `The Licensor allows the Licensee to use the premises for ${commercial ? 'office work' : 'residence'} only, for 11 months from the start date. This is a leave and licence and does not create a tenancy.`,
      'The licence fee is paid by the 5th of every month by UPI or bank transfer through Lewise. The Licensor issues a receipt for every payment.',
      booking.deposit ? 'The security deposit carries no interest and is refunded within 7 days of handing back the keys, less only damage recorded at the move-out check.' : 'No security deposit is charged for this stay.',
      property.electricity ? `Electricity is billed on the sub-meter reading, estimated at ${rs(property.electricity)} a month.` : 'Electricity and water are included in the fee.',
      'Either party may end this licence with 30 days written notice through the Lewise app.',
      'The Licensee keeps the premises clean, follows the house rules listed on the listing, and does not sub-let.',
      'Stamp duty is paid by e-stamp at the Andhra Pradesh rate and is shared equally.',
    ].forEach((c, i) => doc.text(`${i + 1}. ${c}`, { paragraphGap: 4 }));

    h('Signatures');
    doc.text(`Licensor: ${owner?.name || '-'}`);
    doc.text(`Licensee: ${t.name || '-'}    Signed with a one-time code on ${day(signedAt || new Date())}`);
    doc.moveDown(1).fontSize(8).fillColor('#777').text('Demo agreement: not legally binding until e-stamp and Aadhaar e-sign are added.');
    doc.end();
  });
}
```

### Step 6.2 — Payments: `src/services/payments.js`

This file holds everything that talks to the payment company, so the rest of the code never changes if you switch.

- **Stripe** (default): the API creates a **Checkout Session**, Stripe's own payment page. The tenant pays there and Stripe sends them back to the Agreement page with a `session_id`. The API then asks Stripe directly whether that session is paid, for the right amount, in rupees.
- **Razorpay** (`PAYMENT_PROVIDER=razorpay`): the same steps with Razorpay's order and signature.
- **Fake mode**: with no keys in `.env` (and not in production), orders are made up and the signature `fake-signature` is accepted. Fake mode switches off by itself in production.

```javascript
import crypto from 'node:crypto';
import Stripe from 'stripe';
import Razorpay from 'razorpay';
import { env } from '../config/env.js';

// Which payment company to use: PAYMENT_PROVIDER=stripe (default) or razorpay in .env.
// With no keys for it (and not in production) payments are simulated ("fake mode"),
// so the whole flow can be built and tested before any account is approved.
export const provider = env.paymentProvider;
const hasKeys = provider === 'stripe' ? Boolean(env.stripeSecretKey) : Boolean(env.razorpayKeyId);
export const fakeMode = !hasKeys && !env.isProd;

const stripe = env.stripeSecretKey ? new Stripe(env.stripeSecretKey) : null;
const razorpay = env.razorpayKeyId ? new Razorpay({ key_id: env.razorpayKeyId, key_secret: env.razorpayKeySecret }) : null;

const same = (a, b) => {
  const x = Buffer.from(String(a));
  const y = Buffer.from(String(b));
  return x.length === y.length && crypto.timingSafeEqual(x, y);
};

// 1) Start a token payment. Returns what the website needs to show the payment page.
//    Stripe: a hosted Checkout page (the website sends the tenant to `url`).
//    Razorpay: an order the website opens in Razorpay's window.
export async function startTokenPayment({ amount, booking, property, user }) {
  if (fakeMode) return { orderId: `order_fake_${crypto.randomBytes(6).toString('hex')}`, fake: true };

  if (provider === 'stripe') {
    if (!stripe) throw new Error('STRIPE_SECRET_KEY is missing in .env');
    const back = `${env.clientUrl}/agreement/${property.slug}?b=${booking._id}`;
    const session = await stripe.checkout.sessions.create({
      mode: 'payment',
      line_items: [
        {
          quantity: 1,
          price_data: {
            currency: 'inr',
            unit_amount: amount * 100, // paise: Rs 3,000 = 300000
            product_data: { name: `Refundable token — ${property.title}`, description: booking.unitName || undefined },
          },
        },
      ],
      customer_email: user.email || undefined,
      client_reference_id: String(booking._id),
      metadata: { bookingId: String(booking._id), bookingCode: booking.code },
      success_url: `${back}&session_id={CHECKOUT_SESSION_ID}`,
      cancel_url: `${env.clientUrl}/checkout/${property.slug}?cancelled=1`,
    });
    return { orderId: session.id, url: session.url };
  }

  if (!razorpay) throw new Error('Razorpay keys are missing in .env');
  const order = await razorpay.orders.create({ amount: amount * 100, currency: 'INR', receipt: booking.code, notes: { booking: booking.code } });
  return { orderId: order.id, amount: order.amount, currency: 'INR', keyId: env.razorpayKeyId };
}

// 2) Check with the payment company that the money really arrived.
//    Always pass the order id and amount from YOUR database, never from the browser.
//    Returns { ok, paymentId, method }.
export async function confirmPayment({ orderId, amount, paymentId, signature }) {
  if (fakeMode) return { ok: signature === 'fake-signature', paymentId, method: 'upi' };

  if (provider === 'stripe') {
    const session = await stripe.checkout.sessions.retrieve(orderId);
    const ok = session.payment_status === 'paid' && session.amount_total === amount * 100 && session.currency === 'inr';
    return { ok, paymentId: typeof session.payment_intent === 'string' ? session.payment_intent : session.payment_intent?.id, method: session.payment_method_types?.[0] || 'card' };
  }

  const expected = crypto.createHmac('sha256', env.razorpayKeySecret).update(`${orderId}|${paymentId}`).digest('hex');
  return { ok: same(expected, signature), paymentId, method: undefined };
}

// 3) Webhooks: the payment company calls the API directly (also when the tenant closed the tab).
//    Checks the signature on the raw body and returns { status: 'paid' | 'failed', orderId, paymentId, method } or null.
export function readWebhook(rawBody, headers) {
  if (provider === 'stripe') {
    if (!stripe || !env.stripeWebhookSecret) return null;
    let event;
    try {
      event = stripe.webhooks.constructEvent(rawBody, headers['stripe-signature'], env.stripeWebhookSecret);
    } catch {
      return null; // bad signature
    }
    const s = event.data.object;
    if (['checkout.session.completed', 'checkout.session.async_payment_succeeded'].includes(event.type) && s.payment_status === 'paid') {
      return { status: 'paid', orderId: s.id, paymentId: s.payment_intent, method: s.payment_method_types?.[0] || 'card' };
    }
    if (['checkout.session.async_payment_failed', 'checkout.session.expired'].includes(event.type)) return { status: 'failed', orderId: s.id };
    return { status: 'ignored' };
  }

  if (!env.razorpayWebhookSecret) return null;
  const expected = crypto.createHmac('sha256', env.razorpayWebhookSecret).update(rawBody).digest('hex');
  if (!same(expected, headers['x-razorpay-signature'])) return null;
  const event = JSON.parse(rawBody.toString('utf8'));
  const p = event.payload?.payment?.entity;
  if (event.event === 'payment.captured') return { status: 'paid', orderId: p.order_id, paymentId: p.id, method: p.method };
  if (event.event === 'payment.failed') return { status: 'failed', orderId: p.order_id };
  return { status: 'ignored' };
}
```

### Step 6.3 — Bookings and signing: `src/routes/bookings.js`

```javascript
import { Router } from 'express';
import { z } from 'zod';
import { Agreement, Booking, Partner, Payment, Property, Unit } from '../models/index.js';
import { requireAuth } from '../middleware/auth.js';
import { validate } from '../middleware/validate.js';
import { balanceAtMoveIn, buildAgreementPdf } from '../services/agreement.js';
import { emit } from '../services/n8n.js';
import { checkCode, createCode } from '../services/otp.js';
import { saveFile } from '../services/storage.js';
import { addDays, httpError } from '../utils/http.js';
import { code, day, email } from './schemas.js';

const router = Router();
router.use(requireAuth);

// Loads a booking that belongs to the logged-in tenant (or 404).
async function myBooking(req, id) {
  const booking = await Booking.findOne({ _id: id, tenant: req.user._id });
  if (!booking) throw httpError(404, 'Booking not found.');
  return booking;
}

// POST /api/bookings — Checkout step 1 ("Who is moving in?").
// Prices are always read from the database, never from the browser.
const startSchema = z.object({
  propertyId: z.string().min(2),
  unitId: z.string().max(40).optional(),
  tenant: z.object({ name: z.string().trim().min(2).max(80), email, address: z.string().trim().min(10).max(300) }),
});
router.post('/', validate(startSchema), async (req, res) => {
  const { propertyId, unitId, tenant } = req.valid.body;
  const property = await Property.findOne({ slug: propertyId, status: 'live' });
  if (!property) throw httpError(404, 'This listing was not found.');
  const unit = unitId
    ? await Unit.findOne({ property: property._id, key: unitId })
    : await Unit.findOne({ property: property._id }).sort({ price: 1 });
  if (!unit) throw httpError(400, 'Choose a room, bed or desk first.');
  if (unit.free < 1) throw httpError(409, `No ${unit.name.toLowerCase()} is free right now.`);

  // Keep the profile up to date with what was typed.
  if (tenant.email !== req.user.email) req.user.emailVerified = false;
  req.user.set({ name: tenant.name, email: tenant.email, address: tenant.address });
  await req.user.save();

  let booking = await Booking.findOne({ tenant: req.user._id, property: property._id, stage: { $in: ['enquiry', 'visit'] } });
  if (!booking) booking = new Booking({ tenant: req.user._id, property: property._id, partner: property.partner });
  booking.set({
    unit: unit._id,
    unitName: unit.name,
    price: unit.price,
    unitType: unit.unit,
    deposit: unit.deposit,
    maintenance: property.maintenance,
    electricity: property.electricity,
    token: property.token,
    tenantSnapshot: { name: tenant.name, phone: req.user.phone, email: tenant.email, address: tenant.address },
  });
  await booking.save();
  res.status(201).json({ booking: { id: booking._id, code: booking.code, stage: booking.stage, ...balanceAtMoveIn(booking), token: booking.token } });
});

// GET /api/bookings/:id — everything the Agreement page shows.
router.get('/:id', async (req, res) => {
  const booking = await myBooking(req, req.params.id);
  const [property, payment, agreement] = await Promise.all([
    Property.findById(booking.property),
    Payment.findOne({ booking: booking._id, type: 'token', status: 'paid' }).lean(),
    Agreement.findOne({ booking: booking._id }).lean(),
  ]);
  res.json({
    booking: { ...booking.toObject(), id: booking._id, ...balanceAtMoveIn(booking) },
    listing: property?.toListing(),
    payment: payment && { method: payment.method, paymentId: payment.paymentId, paidAt: payment.paidAt, amount: payment.amount },
    agreement,
  });
});

// Signing: 1) send a code to the tenant's phone, 2) check it and create the PDF.
router.post('/:id/sign/send-code', async (req, res) => {
  const booking = await myBooking(req, req.params.id);
  if (booking.stage !== 'reserved') throw httpError(400, 'Pay the token before signing.');
  const otp = await createCode(`sign:${booking._id}`);
  emit('send-otp', { phone: req.user.phone, code: otp, lang: req.user.lang, purpose: 'sign' });
  res.json({ sent: true });
});

const signSchema = z.object({ code, start: day });
router.post('/:id/sign', validate(signSchema), async (req, res) => {
  const booking = await myBooking(req, req.params.id);
  if (booking.stage !== 'reserved') throw httpError(400, 'Pay the token before signing.');
  await checkCode(`sign:${booking._id}`, req.valid.body.code);

  const [property, partner, payment] = await Promise.all([
    Property.findById(booking.property),
    Partner.findById(booking.partner).populate('owner', 'name email phone'),
    Payment.findOne({ booking: booking._id, type: 'token', status: 'paid' }),
  ]);
  const start = new Date(`${req.valid.body.start}T00:00:00+05:30`);
  const end = addDays(new Date(start.getFullYear(), start.getMonth() + 11, start.getDate()), -1);
  const number = `LW/${property.city.slice(0, 3).toUpperCase()}/${start.getFullYear()}/${booking.code.replace('BK-', '')}`;
  const signedAt = new Date();
  const owner = { name: partner?.owner?.name || property.owner?.name };

  const pdf = await buildAgreementPdf({ number, booking, property, owner, start, end, payment, signedAt });
  const file = await saveFile(pdf.buffer, { folder: 'agreements', filename: `${booking.code}.pdf`, kind: 'raw' });
  const agreement = await Agreement.create({ booking: booking._id, number, start, end, pdfUrl: file.url, fileId: file.id, sha256: pdf.sha256, signedAt });

  booking.stage = 'signed';
  booking.start = start;
  await booking.save();

  emit('agreement-signed', {
    number,
    pdfUrl: file.url,
    start: req.valid.body.start,
    property: { title: property.title, address: property.address },
    tenant: booking.tenantSnapshot,
    owner: { name: owner.name, email: partner?.email || partner?.owner?.email, phone: partner?.phone || partner?.owner?.phone },
    lang: req.user.lang,
  });
  res.json({ agreement: { number, pdfUrl: file.url, sha256: pdf.sha256, start, end, signedAt: agreement.signedAt } });
});

export default router;
```

### Step 6.4 — Payment routes: `src/routes/payments.js`

```javascript
import { Router } from 'express';
import { z } from 'zod';
import { Booking, Payment, Property, Unit } from '../models/index.js';
import { requireAuth } from '../middleware/auth.js';
import { validate } from '../middleware/validate.js';
import { emit } from '../services/n8n.js';
import { confirmPayment, fakeMode, provider, readWebhook, startTokenPayment } from '../services/payments.js';
import { httpError } from '../utils/http.js';
import { objectId } from './schemas.js';

const router = Router();

// Marks a payment paid (only once), moves the booking to "reserved" and holds one unit.
async function markPaid(payment, { paymentId, method }) {
  if (payment.status === 'paid') return payment;
  payment.set({ status: 'paid', paymentId, method, paidAt: new Date() });
  await payment.save();
  const booking = await Booking.findById(payment.booking).populate('tenant', 'name phone email lang');
  booking.stage = 'reserved';
  await booking.save();
  await Unit.updateOne({ _id: booking.unit, free: { $gt: 0 } }, { $inc: { free: -1 } });
  const property = await Property.findById(booking.property).populate({ path: 'partner', populate: { path: 'owner', select: 'name phone lang' } });
  emit('token-paid', {
    amount: payment.amount,
    paymentId,
    bookingCode: booking.code,
    unitName: booking.unitName,
    property: { title: property.title, address: property.address },
    tenant: { name: booking.tenant.name, phone: booking.tenant.phone, email: booking.tenant.email, lang: booking.tenant.lang },
    owner: { name: property.partner?.owner?.name, phone: property.partner?.phone || property.partner?.owner?.phone },
  });
  return payment;
}

// 1) POST /api/payments/token { bookingId } -> starts the token payment.
router.post('/token', requireAuth, validate(z.object({ bookingId: objectId })), async (req, res) => {
  const booking = await Booking.findOne({ _id: req.valid.body.bookingId, tenant: req.user._id });
  if (!booking) throw httpError(404, 'Booking not found.');
  if (!['enquiry', 'visit'].includes(booking.stage)) throw httpError(400, 'The token for this booking is already paid.');
  if (!booking.unit) throw httpError(400, 'Fill in your details first.');
  const property = await Property.findById(booking.property, { slug: 1, title: 1 });
  const started = await startTokenPayment({ amount: booking.token, booking, property, user: req.user }); // amount from the DATABASE
  await Payment.create({ booking: booking._id, tenant: req.user._id, partner: booking.partner, type: 'token', amount: booking.token, gateway: fakeMode ? 'fake' : provider, orderId: started.orderId });
  res.json({
    provider: fakeMode ? 'fake' : provider,
    fake: fakeMode,
    orderId: started.orderId, // Stripe: the Checkout Session id (cs_test_...)
    url: started.url, // Stripe: send the tenant here
    amount: started.amount, // Razorpay: in paise
    currency: 'INR',
    keyId: started.keyId, // Razorpay only
    prefill: { name: req.user.name, email: req.user.email, contact: req.user.phone },
  });
});

// 2) POST /api/payments/verify — after the payment page.
//    Stripe:   { orderId: "<session_id from the return address>" }
//    Razorpay: { orderId, paymentId, signature }
//    Fake:     { orderId, paymentId: "pay_fake_001", signature: "fake-signature" }
const verifySchema = z.object({
  orderId: z.string().min(5),
  paymentId: z.string().min(5).optional(),
  signature: z.string().min(1).optional(),
});
router.post('/verify', requireAuth, validate(verifySchema), async (req, res) => {
  const payment = await Payment.findOne({ orderId: req.valid.body.orderId, tenant: req.user._id });
  if (!payment) throw httpError(404, 'Payment not found.');
  if (payment.status === 'paid') return res.json({ ok: true, bookingId: payment.booking }); // already done: change nothing

  const result = await confirmPayment({ orderId: payment.orderId, amount: payment.amount, paymentId: req.valid.body.paymentId, signature: req.valid.body.signature });
  if (!result.ok) {
    if (provider !== 'stripe' || fakeMode) {
      payment.status = 'failed';
      await payment.save();
    }
    throw httpError(400, 'The payment could not be verified. No booking was made.');
  }
  await markPaid(payment, result);
  res.json({ ok: true, bookingId: payment.booking });
});

// 3) POST /api/payments/webhook — Stripe or Razorpay calls this directly.
//    app.js gives this route the raw body, because the signature is checked on the exact bytes.
export async function paymentWebhook(req, res) {
  const event = readWebhook(req.body, req.headers);
  if (!event) return res.status(400).json({ error: 'Bad signature' });
  const payment = event.orderId && (await Payment.findOne({ orderId: event.orderId }));
  if (payment && event.status === 'paid') await markPaid(payment, event);
  if (payment && event.status === 'failed' && payment.status === 'created') {
    payment.status = 'failed';
    await payment.save();
  }
  res.json({ received: true });
}

export default router;
```

### Step 6.5 — Move-in services: `src/routes/services.js`

```javascript
import { Router } from 'express';
import { z } from 'zod';
import { ServiceOrder } from '../models/index.js';
import { requireAuth } from '../middleware/auth.js';
import { formLimiter } from '../middleware/limits.js';
import { validate } from '../middleware/validate.js';
import { emit } from '../services/n8n.js';
import { day } from './schemas.js';

const router = Router();
router.use(requireAuth);

// Prices live here (same as Frontend/src/data/content.js), never taken from the browser.
const PRICES = { movers: 2499, cleaning: 1799, painting: 6999, helpers: 499 };

router.post('/orders', formLimiter, validate(z.object({ serviceId: z.enum(['movers', 'cleaning', 'painting', 'helpers']), date: day })), async (req, res) => {
  const { serviceId, date } = req.valid.body;
  const order = await ServiceOrder.create({ service: serviceId, tenant: req.user._id, date, price: PRICES[serviceId] });
  emit('service-booked', { service: serviceId, date, price: order.price, tenant: { name: req.user.name, phone: req.user.phone, email: req.user.email } });
  res.status(201).json({ order });
});

router.get('/orders', async (req, res) => {
  res.json({ items: await ServiceOrder.find({ tenant: req.user._id }).sort({ createdAt: -1 }).lean() });
});

export default router;
```

### Step 6.6 — Add them to `src/app.js`

Imports:

```javascript
import bookingRoutes from './routes/bookings.js';
import paymentRoutes, { paymentWebhook } from './routes/payments.js';
import serviceRoutes from './routes/services.js';
```

The payment webhook must read the raw request, so put this line **above** `app.use(express.json({ limit: '1mb' }));`:

```javascript
app.post('/api/payments/webhook', express.raw({ type: 'application/json' }), paymentWebhook);
```

At the `ROUTES` line:

```javascript
app.use('/api/bookings', bookingRoutes);
app.use('/api/payments', paymentRoutes);
app.use('/api/services', serviceRoutes);
```

### Step 6.7 — Test the whole flow in fake mode

Logged in as Ravi in Thunder Client:

1. `POST /api/bookings`

```json
{ "propertyId": "kurnool-2bhk-venkataramana", "tenant": { "name": "Ravi Teja", "email": "ravi@example.com", "address": "H.No. 4-12, Gandhi Road, Adoni, Kurnool 518301" } }
```

Answer: `booking.id` (copy it), `token: 3000`, `atMoveIn: 35500`, `balance: 32500`.

2. `POST /api/payments/token` body `{ "bookingId": "<the id>" }` → `orderId: "order_fake_..."`, `fake: true`. Copy the orderId.
3. `POST /api/payments/verify`

```json
{ "orderId": "<the orderId>", "paymentId": "pay_fake_001", "signature": "fake-signature", "method": "upi" }
```

Answer `{ "ok": true }`. The terminal prints `[n8n] token-paid`. In Compass the booking's `stage` is now `reserved`, and the unit's `free` went down by 1.

4. `POST /api/bookings/<id>/sign/send-code` → `{ "sent": true }`.
5. `POST /api/bookings/<id>/sign` body `{ "code": "123456", "start": "2026-12-01" }` → `agreement.pdfUrl`. Open that link in your browser: it is your agreement PDF, saved in `Backend/uploads/agreements`.
6. `GET /api/bookings/<id>` → booking, listing, payment and agreement together (what the Agreement page shows).
7. `POST /api/services/orders` body `{ "serviceId": "movers", "date": "2026-11-30" }` → the order, price 2499.
8. Try to cheat: send step 3 again with signature `"wrong"` for a new order → `400 The payment could not be verified.`

### Step 6.8 — Switch to Stripe test mode (when you are ready)

**Read this first.** Stripe accounts are **invite-only in India**: an Indian business cannot open one on the website and must request an invite ([Stripe support](https://support.stripe.com/questions/stripe-accounts-are-invite-only-in-india)). Fake mode keeps working until you have keys. If Stripe does not invite you, set `PAYMENT_PROVIDER=razorpay` and use Step 6.9 instead; nothing else changes.

1. Sign up at [stripe.com](https://stripe.com) (or request the invite). Stay in **Test mode** (the toggle at the top of the Dashboard).
2. **Developers → API keys** → copy the **Secret key** (starts with `sk_test_`). Never put it in the website.
3. In `.env` add:

```
PAYMENT_PROVIDER=stripe
STRIPE_SECRET_KEY=sk_test_...
```

4. Stop the server (Ctrl + C) and run `npm run dev` again (the watcher does not reload `.env`).
5. Start a new booking and call `POST /api/payments/token`. The answer now has `provider: "stripe"`, an `orderId` starting `cs_test_` and a `url`.
6. Open that `url` in your browser: Stripe's payment page. Pay with test card `4242 4242 4242 4242`, any future date, any CVC.
7. Stripe sends you back to `http://localhost:5173/agreement/...&session_id=cs_test_...` (the website page does not exist in API mode yet, so a blank page is fine).
8. `POST /api/payments/verify` with `{ "orderId": "cs_test_..." }` (the same id) → `{ "ok": true }`. The booking becomes `reserved`. Calling verify **before** paying answers `400`.

**Webhooks on your PC (optional now).** Install the Stripe CLI (`winget install Stripe.StripeCli`), then `stripe login` and:

```powershell
stripe listen --forward-to localhost:4000/api/payments/webhook
```

It prints a secret starting `whsec_`; put it in `.env` as `STRIPE_WEBHOOK_SECRET` and restart. Now a payment marks the booking `reserved` even if the tenant closes the tab before coming back.

### Step 6.9 — Or Razorpay test mode

1. Sign up at [razorpay.com](https://razorpay.com). Test mode works before any business documents (KYC).
2. With the Dashboard toggle on **Test Mode**: **Account & Settings → API Keys → Generate Key**.
3. In `.env`: `PAYMENT_PROVIDER=razorpay`, `RAZORPAY_KEY_ID=rzp_test_...`, `RAZORPAY_KEY_SECRET=...`. Restart.
4. The website opens Razorpay's window in Phase 10. Test card: `4111 1111 1111 1111` ([Razorpay steps](https://razorpay.com/docs/payments/server-integration/nodejs/integration-steps/)).

### Check

- The fake-mode flow in 6.7 ends with a PDF you can open, and the booking shows `stage: "signed"` in Compass.
- Commit: `git add .` → `git commit -m "Bookings, payments, agreement"`.

### If something goes wrong

| Message | Fix |
| --- | --- |
| `Choose a room, bed or desk first.` | That listing has no units: run `npm run seed:fresh`. |
| `Pay the token before signing.` | Do steps 2–3 first; the booking must be `reserved`. |
| `The token for this booking is already paid.` | Start a new booking for another listing. |
| `Cannot find package 'stripe'` | Run `npm install stripe` in the Backend folder. |
| `STRIPE_SECRET_KEY is missing` | `PAYMENT_PROVIDER=stripe` but no key: add it, or remove both lines to use fake mode. |
| Verify answers `400` with Stripe | The payment on Stripe's page was not finished, or a different `cs_test_` id was sent. |

---

## Phase 7 — Owner portal, admin and data for n8n (Week 5)

**Goal:** owners can run their business through the API (dashboard numbers, listings, prices, booking pipeline, inbox, settings), you can approve new listings as admin, and n8n has read-only lists to work from.

### Step 7.1 — Owner routes: `src/routes/partner.js`

Every route checks that the logged-in owner only sees and changes **their own** listings and bookings.

```javascript
import { Router } from 'express';
import { z } from 'zod';
import { Booking, Conversation, Message, Partner, Payment, Property, Unit, Visit } from '../models/index.js';
import { requireAuth, requireRole } from '../middleware/auth.js';
import { validate } from '../middleware/validate.js';
import { imageUpload } from './me.js';
import { emit } from '../services/n8n.js';
import { saveFile } from '../services/storage.js';
import { httpError, slugify } from '../utils/http.js';
import { cityId } from './schemas.js';

const router = Router();
router.use(requireAuth, requireRole('partner'));

// Every route below works only on the logged-in owner's own business.
router.use(async (req, res, next) => {
  req.partner = await Partner.findById(req.user.partnerId);
  if (!req.partner) throw httpError(403, 'No business is linked to this account yet.');
  next();
});

async function ownProperty(req, slug) {
  const property = await Property.findOne({ slug, partner: req.partner._id });
  if (!property) throw httpError(404, 'This listing is not one of yours.');
  return property;
}

// ---------- Overview (dashboard numbers) ----------
router.get('/overview', async (req, res) => {
  const pid = req.partner._id;
  const monthStart = new Date(new Date().getFullYear(), new Date().getMonth(), 1);
  const yearAgo = new Date(new Date().getFullYear(), new Date().getMonth() - 11, 1);
  const properties = await Property.find({ partner: pid }, { _id: 1, views: 1 }).lean();
  const ids = properties.map((p) => p._id);

  const [stageCounts, revenueByMonth, units, openChats, upcomingVisits] = await Promise.all([
    Booking.aggregate([{ $match: { partner: pid, createdAt: { $gte: monthStart } } }, { $group: { _id: '$stage', n: { $sum: 1 } } }]),
    Payment.aggregate([
      { $match: { partner: pid, status: 'paid', paidAt: { $gte: yearAgo } } },
      { $group: { _id: { $dateToString: { format: '%Y-%m', date: '$paidAt', timezone: 'Asia/Kolkata' } }, total: { $sum: '$amount' } } },
      { $sort: { _id: 1 } },
    ]),
    Unit.aggregate([{ $match: { property: { $in: ids } } }, { $group: { _id: null, total: { $sum: '$total' }, free: { $sum: '$free' } } }]),
    Conversation.countDocuments({ partner: pid, kind: 'tenant', status: 'open' }),
    Visit.countDocuments({ partner: pid, status: { $in: ['requested', 'confirmed'] }, day: { $gte: new Date().toISOString().slice(0, 10) } }),
  ]);
  const stage = Object.fromEntries(stageCounts.map((s) => [s._id, s.n]));
  const u = units[0] || { total: 0, free: 0 };
  res.json({
    partner: { id: pid, business: req.partner.business, type: req.partner.type, plan: req.partner.plan },
    revenue: revenueByMonth.map((r) => ({ month: r._id, value: r.total })),
    occupancy: u.total ? Math.round(((u.total - u.free) / u.total) * 100) : 0,
    openEnquiries: openChats,
    upcomingVisits,
    funnel: {
      views: properties.reduce((s, p) => s + (p.views || 0), 0),
      enquiries: (stage.enquiry || 0) + (stage.visit || 0) + (stage.reserved || 0) + (stage.signed || 0) + (stage.active || 0),
      visits: (stage.visit || 0) + (stage.reserved || 0) + (stage.signed || 0) + (stage.active || 0),
      reserved: (stage.reserved || 0) + (stage.signed || 0) + (stage.active || 0),
      signed: (stage.signed || 0) + (stage.active || 0),
    },
  });
});

// ---------- Listings ----------
router.get('/properties', async (req, res) => {
  const items = await Property.find({ partner: req.partner._id }).sort({ createdAt: -1 });
  res.json({ items: items.map((p) => ({ ...p.toListing(), views: p.views })) });
});

const newSchema = z.object({
  category: z.enum(['pg', 'hostel', 'hotel', 'flat', 'house', 'startup']),
  title: z.string().trim().min(3).max(100),
  city: cityId,
  locality: z.string().trim().min(2).max(60),
  address: z.string().trim().max(200).optional(),
  lat: z.number().min(-90).max(90),
  lng: z.number().min(-180).max(180),
  rent: z.number().int().positive(),
  unit: z.enum(['bed', 'room', 'month', 'night', 'seat', 'cabin']),
  deposit: z.number().int().min(0).default(0),
  total: z.number().int().min(1).default(1),
  about: z.string().max(800).optional(),
  amenities: z.array(z.string().max(40)).max(30).default([]),
});
router.post('/properties', validate(newSchema), async (req, res) => {
  const b = req.valid.body;
  const property = await Property.create({
    slug: `${slugify(b.title)}-${Date.now().toString(36).slice(-4)}`,
    partner: req.partner._id,
    ...b,
    location: { type: 'Point', coordinates: [b.lng, b.lat] },
    owner: { name: req.user.name, since: req.partner.since, reply: req.partner.reply },
    status: 'review', // goes live after the field team verifies it
  });
  await Unit.create({ property: property._id, key: 'main', name: 'Standard', price: b.rent, unit: b.unit, deposit: b.deposit, total: b.total, free: b.total });
  emit('listing-submitted', { slug: property.slug, title: property.title, city: property.city, locality: property.locality, owner: { name: req.user.name, phone: req.user.phone } });
  res.status(201).json({ listing: property.toListing() });
});

const editSchema = z
  .object({
    title: z.string().trim().min(3).max(100),
    about: z.string().max(800),
    amenities: z.array(z.string().max(40)).max(30),
    rules: z.array(z.string().max(80)).max(20),
    status: z.enum(['live', 'paused']),
    available: z.number().int().min(0),
  })
  .partial()
  .strict();
router.patch('/properties/:slug', validate(editSchema), async (req, res) => {
  const property = await ownProperty(req, req.params.slug);
  const { available, status, ...rest } = req.valid.body;
  if (status && property.status === 'review') throw httpError(400, 'This listing is still being verified.');
  property.set(rest);
  if (status) property.status = status;
  if (available !== undefined) property.set('facts.available', available);
  await property.save();
  res.json({ listing: property.toListing() });
});

router.post('/properties/:slug/photos', imageUpload.array('photos', 8), async (req, res) => {
  const property = await ownProperty(req, req.params.slug);
  if (!req.files?.length) throw httpError(400, 'Choose JPG, PNG or WebP photos under 5 MB each.');
  for (const f of req.files) {
    const saved = await saveFile(f.buffer, { folder: `properties/${property.slug}`, filename: f.originalname });
    property.photos.push(saved.url);
  }
  await property.save();
  res.json({ photos: property.photos });
});

// ---------- Units and prices ----------
router.get('/properties/:slug/units', async (req, res) => {
  const property = await ownProperty(req, req.params.slug);
  const units = await Unit.find({ property: property._id }).sort({ price: 1 });
  res.json({ items: units.map((u) => u.toPublic()) });
});

const unitSchema = z.object({ price: z.number().int().positive(), deposit: z.number().int().min(0), free: z.number().int().min(0), total: z.number().int().min(0) }).partial().strict();
router.patch('/units/:unitId', validate(unitSchema), async (req, res) => {
  const unit = await Unit.findById(req.params.unitId);
  const property = unit && (await Property.findOne({ _id: unit.property, partner: req.partner._id }));
  if (!property) throw httpError(404, 'This unit is not one of yours.');
  unit.set(req.valid.body);
  if (unit.free > unit.total) throw httpError(400, 'Free cannot be more than the total.');
  await unit.save();
  // The card price on the public site = the cheapest unit of the listing's main type.
  const cheapest = await Unit.findOne({ property: property._id, unit: property.unit }).sort({ price: 1 });
  if (cheapest) {
    property.rent = cheapest.price;
    await property.save();
  }
  res.json({ unit: unit.toPublic(), rent: property.rent });
});

// ---------- Bookings pipeline ----------
const NEXT = { enquiry: ['visit', 'cancelled'], visit: ['reserved', 'cancelled'], reserved: ['signed', 'cancelled'], signed: ['active', 'cancelled'], active: ['ended'] };

router.get('/bookings', validate(z.object({ stage: z.string().optional() }), 'query'), async (req, res) => {
  const filter = { partner: req.partner._id };
  if (req.valid.query.stage && req.valid.query.stage !== 'all') filter.stage = req.valid.query.stage;
  const items = await Booking.find(filter).sort({ updatedAt: -1 }).limit(200).populate('property', 'title slug').lean();
  res.json({
    items: items.map((b) => ({
      id: b._id, code: b.code, name: b.tenantSnapshot?.name, phone: b.tenantSnapshot?.phone, listingId: b.property?.slug, listing: b.property?.title,
      unitName: b.unitName, price: b.price, stage: b.stage, channel: b.channel, start: b.start, createdAt: b.createdAt,
    })),
  });
});

router.patch('/bookings/:id', validate(z.object({ stage: z.enum(['visit', 'reserved', 'signed', 'active', 'ended', 'cancelled']) })), async (req, res) => {
  const booking = await Booking.findOne({ _id: req.params.id, partner: req.partner._id });
  if (!booking) throw httpError(404, 'Booking not found.');
  const to = req.valid.body.stage;
  if (!(NEXT[booking.stage] || []).includes(to)) throw httpError(400, `A booking at "${booking.stage}" cannot move to "${to}".`);
  booking.stage = to;
  if (to === 'active' && !booking.start) booking.start = new Date();
  await booking.save();
  emit('booking-stage', { code: booking.code, stage: to, tenant: booking.tenantSnapshot });
  res.json({ id: booking._id, stage: booking.stage });
});

// ---------- Inbox and support tickets ----------
router.get('/conversations', validate(z.object({ kind: z.enum(['tenant', 'support']).default('tenant') }), 'query'), async (req, res) => {
  const items = await Conversation.find({ partner: req.partner._id, kind: req.valid.query.kind })
    .sort({ lastMessageAt: -1 }).limit(100).populate('tenant', 'name').populate('property', 'title slug').lean();
  res.json({ items });
});

router.get('/conversations/:id/messages', async (req, res) => {
  const convo = await Conversation.findOne({ _id: req.params.id, partner: req.partner._id });
  if (!convo) throw httpError(404, 'Conversation not found.');
  convo.unreadForPartner = 0;
  await convo.save();
  res.json({ items: await Message.find({ conversation: convo._id }).sort({ createdAt: 1 }).lean() });
});

router.post('/conversations/:id/messages', validate(z.object({ text: z.string().trim().min(1).max(2000) })), async (req, res) => {
  const convo = await Conversation.findOne({ _id: req.params.id, partner: req.partner._id }).populate('tenant', 'name phone lang');
  if (!convo) throw httpError(404, 'Conversation not found.');
  const msg = await Message.create({ conversation: convo._id, from: 'partner', text: req.valid.body.text });
  convo.lastMessageAt = new Date();
  await convo.save();
  if (convo.kind === 'tenant' && convo.tenant) emit('owner-replied', { text: msg.text, business: req.partner.business, tenant: { name: convo.tenant.name, phone: convo.tenant.phone, lang: convo.tenant.lang } });
  if (convo.kind === 'support') emit('support-message', { ticket: convo._id, business: req.partner.business, text: msg.text });
  res.status(201).json({ message: msg });
});

router.post('/tickets', validate(z.object({ topic: z.string().max(40), subject: z.string().trim().min(3).max(120), text: z.string().trim().min(3).max(2000) })), async (req, res) => {
  const { topic, subject, text } = req.valid.body;
  const convo = await Conversation.create({ kind: 'support', partner: req.partner._id, topic, subject });
  await Message.create({ conversation: convo._id, from: 'partner', text });
  emit('support-ticket', { ticket: convo._id, topic, subject, text, business: req.partner.business, owner: { name: req.user.name, phone: req.user.phone } });
  res.status(201).json({ ticket: convo });
});

// ---------- Settings ----------
const settingsSchema = z
  .object({
    business: z.string().trim().min(2).max(80),
    phone: z.string().max(20),
    email: z.string().email().or(z.literal('')),
    gstin: z.string().max(15),
    notify: z.object({ whatsappEnquiries: z.boolean(), smsPayments: z.boolean(), emailBookings: z.boolean(), weeklySummary: z.boolean() }).partial(),
  })
  .partial()
  .strict();
router.patch('/settings', validate(settingsSchema), async (req, res) => {
  const { notify, ...rest } = req.valid.body;
  req.partner.set(rest);
  if (notify) for (const [k, v] of Object.entries(notify)) req.partner.set(`notify.${k}`, v);
  await req.partner.save();
  res.json({ partner: req.partner });
});

export default router;
```

### Step 7.2 — Admin routes: `src/routes/admin.js`

```javascript
import { Router } from 'express';
import { z } from 'zod';
import { Lead, Property } from '../models/index.js';
import { requireAuth, requireRole } from '../middleware/auth.js';
import { validate } from '../middleware/validate.js';
import { emit } from '../services/n8n.js';
import { httpError } from '../utils/http.js';

const router = Router();
router.use(requireAuth, requireRole('admin'));

// Listings waiting for the field visit.
router.get('/properties', async (req, res) => {
  const status = ['review', 'live', 'paused'].includes(req.query.status) ? req.query.status : 'review';
  const items = await Property.find({ status }).sort({ createdAt: 1 }).populate('partner', 'business phone');
  res.json({ items: items.map((p) => ({ ...p.toListing(), business: p.partner?.business, ownerPhone: p.partner?.phone })) });
});

// Approve after the visit: the listing goes live with today's verified date.
router.patch('/properties/:slug', validate(z.object({ status: z.enum(['live', 'paused', 'review']), featured: z.boolean().optional() })), async (req, res) => {
  const property = await Property.findOne({ slug: req.params.slug });
  if (!property) throw httpError(404, 'Listing not found.');
  property.status = req.valid.body.status;
  if (req.valid.body.featured !== undefined) property.featured = req.valid.body.featured;
  if (property.status === 'live') property.verifiedOn = new Date();
  await property.save();
  if (property.status === 'live') emit('listing-approved', { slug: property.slug, title: property.title });
  res.json({ listing: property.toListing() });
});

router.get('/leads', async (req, res) => {
  res.json({ items: await Lead.find().sort({ createdAt: -1 }).limit(200).lean() });
});

export default router;
```

### Step 7.3 — Lists for n8n: `src/routes/internal.js`

n8n's scheduled workflows call these with the shared secret. Each answers a ready-to-send list, so n8n never needs access to the database.

```javascript
import { Router } from 'express';
import { Agreement, Booking, Partner, Payment, Property, Visit } from '../models/index.js';
import { requireN8n } from '../middleware/auth.js';
import { addDays, isoDay, startOfDay } from '../utils/http.js';

// Read-only lists that n8n's scheduled workflows fetch, already filtered and ready to send.
// Every route needs the x-lewise-secret header (requireN8n).
const router = Router();
router.use(requireN8n);

const ownerOf = (partner) => ({ name: partner?.owner?.name, phone: partner?.phone || partner?.owner?.phone, email: partner?.email || partner?.owner?.email, lang: partner?.owner?.lang || 'en' });
const withOwner = { path: 'partner', populate: { path: 'owner', select: 'name phone email lang' } };

// Visits happening today (for the 9 am reminder).
router.get('/visits-today', async (req, res) => {
  const today = isoDay(new Date(Date.now() + 5.5 * 3600 * 1000)); // date in India
  const visits = await Visit.find({ day: today, status: { $in: ['requested', 'confirmed'] } })
    .populate('tenant', 'name phone email lang').populate('property', 'title address location');
  res.json({
    items: visits.map((v) => ({
      slot: v.slot,
      tenant: { name: v.tenant?.name, phone: v.tenant?.phone, email: v.tenant?.email, lang: v.tenant?.lang },
      property: v.property?.title,
      address: v.property?.address,
      mapUrl: v.property ? `https://www.google.com/maps/dir/?api=1&destination=${v.property.location.coordinates[1]},${v.property.location.coordinates[0]}` : '',
    })),
  });
});

// Rent due in 3 days, or not paid 5+ days after the due day. The due day = the move-in day of the month.
router.get('/rent-due', async (req, res) => {
  const today = startOfDay();
  const active = await Booking.find({ stage: 'active', start: { $ne: null } }).populate('property', 'title').populate(withOwner);
  const items = [];
  for (const b of active) {
    const dueDay = Math.min(new Date(b.start).getDate(), 28);
    let due = new Date(today.getFullYear(), today.getMonth(), dueDay);
    if (due < addDays(today, -10)) due = new Date(today.getFullYear(), today.getMonth() + 1, dueDay);
    const daysToDue = Math.round((due - today) / 86400000);
    const paid = await Payment.exists({ booking: b._id, type: 'rent', status: 'paid', paidAt: { $gte: addDays(due, -10) } });
    if (paid) continue;
    if (daysToDue === 3 || daysToDue <= -5) {
      items.push({ kind: daysToDue === 3 ? 'reminder' : 'overdue', dueOn: isoDay(due), amount: b.price, bookingCode: b.code, property: b.property?.title, tenant: b.tenantSnapshot, owner: ownerOf(b.partner) });
    }
  }
  res.json({ items });
});

// Checkout started 2+ hours ago, token not paid, not reminded in the last day.
router.get('/unpaid-tokens', async (req, res) => {
  const twoHoursAgo = new Date(Date.now() - 2 * 3600 * 1000);
  const dayAgo = new Date(Date.now() - 24 * 3600 * 1000);
  const items = await Booking.find({
    stage: { $in: ['enquiry', 'visit'] },
    unit: { $ne: null },
    updatedAt: { $lte: twoHoursAgo },
    $or: [{ nudgedAt: null }, { nudgedAt: { $lte: dayAgo } }],
  }).populate('property', 'title slug').limit(100);
  await Booking.updateMany({ _id: { $in: items.map((b) => b._id) } }, { nudgedAt: new Date() }, { timestamps: false });
  res.json({ items: items.map((b) => ({ bookingCode: b.code, token: b.token, property: b.property?.title, link: `/checkout/${b.property?.slug}`, tenant: b.tenantSnapshot })) });
});

// Monday report: last 7 days per owner.
router.get('/owner-weekly', async (req, res) => {
  const since = addDays(new Date(), -7);
  const partners = await Partner.find({ 'notify.weeklySummary': { $ne: false } }).populate('owner', 'name phone email lang');
  const items = [];
  for (const p of partners) {
    const [enquiries, visits, tokens, revenue] = await Promise.all([
      Booking.countDocuments({ partner: p._id, createdAt: { $gte: since } }),
      Visit.countDocuments({ partner: p._id, createdAt: { $gte: since } }),
      Payment.countDocuments({ partner: p._id, type: 'token', status: 'paid', paidAt: { $gte: since } }),
      Payment.aggregate([{ $match: { partner: p._id, status: 'paid', paidAt: { $gte: since } } }, { $group: { _id: null, sum: { $sum: '$amount' } } }]),
    ]);
    items.push({ business: p.business, owner: ownerOf(p), enquiries, visits, tokens, revenue: revenue[0]?.sum || 0 });
  }
  res.json({ from: isoDay(since), to: isoDay(new Date()), items });
});

// Payout run (1st and 15th): money each owner is owed since the last run.
router.get('/payouts', async (req, res) => {
  const now = new Date();
  const since = now.getDate() >= 15 ? new Date(now.getFullYear(), now.getMonth(), 1) : new Date(now.getFullYear(), now.getMonth() - 1, 15);
  const rows = await Payment.aggregate([
    { $match: { status: 'paid', type: { $in: ['token', 'rent', 'deposit'] }, paidAt: { $gte: since } } },
    { $group: { _id: '$partner', total: { $sum: '$amount' }, count: { $sum: 1 } } },
  ]);
  const partners = await Partner.find({ _id: { $in: rows.map((r) => r._id) } }).populate('owner', 'name phone email');
  const byId = Object.fromEntries(partners.map((p) => [String(p._id), p]));
  res.json({ since: isoDay(since), items: rows.map((r) => ({ business: byId[r._id]?.business, owner: ownerOf(byId[r._id]), bankLast4: byId[r._id]?.bankLast4, total: r.total, payments: r.count })) });
});

// Tenants who moved in exactly 7 days ago: ask for a review.
router.get('/review-requests', async (req, res) => {
  const from = addDays(startOfDay(), -7);
  const items = await Booking.find({ stage: 'active', start: { $gte: from, $lt: addDays(from, 1) } }).populate('property', 'title slug');
  res.json({ items: items.map((b) => ({ property: b.property?.title, link: `/listing/${b.property?.slug}#reviews`, tenant: b.tenantSnapshot })) });
});

// Agreements ending in exactly 30 days.
router.get('/expiring-agreements', async (req, res) => {
  const from = addDays(startOfDay(), 30);
  const agreements = await Agreement.find({ end: { $gte: from, $lt: addDays(from, 1) } }).populate({ path: 'booking', populate: [{ path: 'property', select: 'title' }, withOwner] });
  res.json({ items: agreements.filter((a) => a.booking?.stage === 'active').map((a) => ({ number: a.number, end: isoDay(a.end), property: a.booking.property?.title, tenant: a.booking.tenantSnapshot, owner: ownerOf(a.booking.partner) })) });
});

// Live listings last verified more than 90 days ago (for the field team).
router.get('/reverify', async (req, res) => {
  const items = await Property.find({ status: 'live', verifiedOn: { $lte: addDays(new Date(), -90) } }, { title: 1, slug: 1, city: 1, locality: 1, verifiedOn: 1 }).lean();
  res.json({ items: items.map((p) => ({ ...p, verifiedOn: isoDay(p.verifiedOn) })) });
});

export default router;
```

### Step 7.4 — Add them to `src/app.js` and set the shared secret

Imports:

```javascript
import partnerRoutes from './routes/partner.js';
import adminRoutes from './routes/admin.js';
import internalRoutes from './routes/internal.js';
```

At the `ROUTES` line:

```javascript
app.use('/api/partner', partnerRoutes);
app.use('/api/admin', adminRoutes);
app.use('/api/internal', internalRoutes);
```

Your `app.js` should now match the complete version in **Appendix A**.

Make a second random string (`node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`) and put it in `.env` after `N8N_SHARED_SECRET=`. Restart the server.

### Step 7.5 — Test

As the owner (log in with `9848021345`):

| Request | What you should see |
| --- | --- |
| `GET /api/partner/overview` | occupancy %, funnel numbers, revenue by month |
| `GET /api/partner/properties` | the 4 Sri Sai Stays listings |
| `GET /api/partner/properties/sri-sai-ladies-pg/units` | 2 units; copy one `_id` |
| `PATCH /api/partner/units/<_id>` body `{ "price": 6800 }` | the new price; `GET /api/properties/sri-sai-ladies-pg` shows it at once |
| `PATCH /api/partner/properties/sri-sai-ladies-pg` body `{ "status": "paused" }` | the listing disappears from search; set `"live"` again |
| `PATCH /api/partner/properties/kurnool-2bhk-venkataramana` body `{ "status": "paused" }` | `404 This listing is not one of yours.` |
| `GET /api/partner/bookings` | bookings for this owner only |
| `POST /api/partner/tickets` body `{ "topic": "Payouts", "subject": "When is my next payout?", "text": "Please confirm the date." }` | the ticket; the terminal prints `[n8n] support-ticket` |

As yourself (log in with your `ADMIN_PHONE`): `GET /api/admin/properties` lists listings waiting for review.

For the n8n lists, add a header `x-lewise-secret` with your secret and call `GET /api/internal/owner-weekly` → one row per owner. Without the header → `401`.

### Check

- The owner tests pass, and an owner cannot touch another owner's listing.
- `/api/internal/*` refuses requests without the secret.
- Commit: `git commit -am "Owner portal, admin, internal"`.

---

## Phase 8 — n8n Cloud free trial: build the automations (trial days 1–12)

**Goal:** every message and daily job of Lewise runs in n8n, tested end to end.

### What the trial gives you

- **14 days**, all Pro features, **1,000 workflow runs** in total ([n8n docs](https://docs.n8n.io/deploy/use-n8n-cloud/start-your-free-trial.md)).
- When it ends, n8n deletes the instance; you have **90 days** to download your workflows from the Cloud console. You will export them yourself on day 12 anyway (Phase 9).
- Each time a workflow runs counts as one run. A schedule that runs every hour uses 336 runs in 14 days, so during the trial no workflow runs more often than every 6 hours.

### Step 8.0 — Get ready before you start the trial (about 1 hour)

Do these first, so no trial day is wasted.

1. **Phases 0–7 are done**, and `npm run dev` runs without errors.
2. **A Telegram bot for your team's alerts** (free, 5 minutes):
   1. In Telegram, open **@BotFather** → send `/newbot` → name `Lewise Alerts` → username such as `lewise_alerts_bot`. BotFather replies with a **token** like `7234567890:AAH...`. Keep it private.
   2. Create a Telegram group "Lewise team", add your bot to it, and send any message in the group.
   3. Open `https://api.telegram.org/bot<your token>/getUpdates` in a browser. Find `"chat":{"id":-100...` — that number (with the minus sign) is your **team chat id**.
3. **A Gmail app password for sending email** (works on n8n Cloud and later on your own n8n):
   1. Google Account → **Security** → turn on **2-Step Verification** if it is off.
   2. Search "App passwords" in your Google Account → create one named `n8n` → copy the 16-letter password.
4. **ngrok, so n8n Cloud can reach the API on your laptop** (needed only for the scheduled workflows, which ask your API for lists):
   1. Sign up free at [ngrok.com](https://ngrok.com). In the dashboard, copy your **authtoken**, then open **Domains** and claim your free fixed domain (yours is `around-entrap-pledge.ngrok-free.dev`).
   2. Install: in the terminal run `winget install ngrok.ngrok` (or download it from the ngrok site).
   3. Connect it once: `ngrok config add-authtoken <your authtoken>`.
   4. Whenever you work on n8n, open a third terminal and run:

```powershell
ngrok http --domain=around-entrap-pledge.ngrok-free.dev 4000
```

   5. Test: open `https://around-entrap-pledge.ngrok-free.dev/api/health`. You see ngrok's warning page once, then `{"ok":true}`. n8n skips that warning page with a header you add in Step 8.6.

Messages to tenants and owners go by **email** during the pilot, and alerts to your team go to **Telegram**. **WhatsApp** (Meta's WhatsApp Business Cloud) and **SMS** need business approval, so they are added to the same workflows later by inserting one node; nothing else changes.

### Step 8.1 — Start the trial

1. Open [n8n.io](https://n8n.io) → **Get started for free** → sign up with your email.
2. Choose your workspace name, for example `lewise`. Your n8n address becomes `https://lewise.app.n8n.cloud`.
3. Open the n8n editor from the Cloud console. Skip the welcome questions.
4. In the Cloud console (Admin panel), set the instance **timezone** to **Asia/Kolkata**, so "9:00" means 9 am in India.

### Step 8.2 — Point the API at n8n

In `Backend/.env`:

```
N8N_WEBHOOK_URL=https://lewise.app.n8n.cloud/webhook
```

Restart `npm run dev`. From now on, the API's `emit(...)` calls go to n8n instead of only printing.

### Step 8.3 — Create the credentials (once)

In n8n: left menu → **Credentials** (or **Overview → Credentials**) → **Create credential**.

| Credential name (type exactly) | Type | Fields |
| --- | --- | --- |
| `Lewise secret` | **Header Auth** | Name: `x-lewise-secret` · Value: your `N8N_SHARED_SECRET` |
| `Lewise Telegram` | **Telegram API** | Access Token: your bot token |
| `Lewise email` | **SMTP** | User: your Gmail address · Password: the 16-letter app password · Host: `smtp.gmail.com` · Port: `465` · SSL/TLS: on |

Write down these three names and where each value came from; credentials are **not** included when you download workflows, so you will create them again in Phase 9.

### Step 8.4 — Your first workflow, click by click: `visit-booked`

This workflow tells your team on Telegram and emails the tenant a confirmation when a visit is booked.

1. **Overview → Create workflow**. Click the title and rename it `visit-booked`.
2. Click **Add first step** → search **Webhook** → choose it. Set:
   - **HTTP Method:** POST
   - **Path:** `visit-booked`
   - **Authentication:** Header Auth → Credential: `Lewise secret`
   - **Respond:** Immediately
3. Close the node. Open it again and click **Listen for test event**.
4. In Thunder Client, send the test call (n8n's **test** URL has `webhook-test` in it):

```
POST https://lewise.app.n8n.cloud/webhook-test/visit-booked
Header  x-lewise-secret: <your secret>
Body (JSON):
{
  "event": "visit-booked", "day": "2026-12-01", "slot": "4:00 pm",
  "property": { "title": "2BHK in Sai Residency", "address": "Flat 302, Sai Residency, Venkataramana Colony, Kurnool 518003", "lat": 15.8196, "lng": 78.0296 },
  "tenant": { "name": "Ravi Teja", "phone": "9876543210", "email": "ravi@example.com", "lang": "en" },
  "owner": { "name": "Ramana Reddy", "phone": "+91 9000000105", "lang": "en" }
}
```

   The Webhook node shows the data. Everything you sent is under `body`.

5. Click **+** after the Webhook → **Telegram** → **Send a text message**. Credential `Lewise Telegram`. **Chat ID:** your team chat id. **Text** (click the field, then **Expression**):

```
New visit booked
{{ $json.body.tenant.name }} ({{ $json.body.tenant.phone }})
{{ $json.body.property.title }}
{{ $json.body.day }} at {{ $json.body.slot }}
Owner: {{ $json.body.owner.name }} {{ $json.body.owner.phone }}
```

6. Click **+** after the Webhook again (a second branch) → **Send Email**. Credential `Lewise email`. **From Email:** your Gmail. **To Email:** `{{ $json.body.tenant.email }}`. **Subject:** `Your visit on {{ $json.body.day }} is booked`. **Email Format:** Text. **Text:**

```
Hello {{ $json.body.tenant.name }},

Your visit to {{ $json.body.property.title }} is booked for {{ $json.body.day }} at {{ $json.body.slot }}.
Address: {{ $json.body.property.address }}
Directions: https://www.google.com/maps/dir/?api=1&destination={{ $json.body.property.lat }},{{ $json.body.property.lng }}

The owner, {{ $json.body.owner.name }}, will confirm on WhatsApp.
Team Lewise
```

7. Click **Execute workflow** (it waits for one more test call), send the Thunder Client request again, and check Telegram and your inbox.
8. Top right: **Publish** (n8n 2.x; older screens show an **Active** switch). The live address is now `.../webhook/visit-booked` (no `-test`).
9. **⋯ → Settings → Error workflow:** choose `error-alerts` after you build it (Step 8.8).
10. Real test: in Thunder Client book a visit through your API (`POST http://localhost:4000/api/visits`, Phase 5 test 6). Telegram and email arrive. In n8n, **Executions** shows the run.

**Messages in the tenant's language.** Every event carries `tenant.lang` (`en`, `te` or `hi`). To answer in Telugu or Hindi, put a **Switch** node before the email (Rules: `{{ $json.body.tenant.lang }}` equals `te` → output 0, `hi` → output 1, fallback → English) and give each output its own Send Email node. Example subject lines, in the same respectful style as the website:

| English | తెలుగు | हिंदी |
| --- | --- | --- |
| Your visit on {day} is booked | {day}న మీ సందర్శన బుక్ అయింది | {day} को आपकी विज़िट बुक हो गई है |
| Your token payment is received | మీ టోకెన్ చెల్లింపు అందింది | आपका टोकन भुगतान मिल गया है |
| Your agreement is signed | మీ ఒప్పందంపై సంతకం పూర్తయింది | आपके अनुबंध पर हस्ताक्षर हो गए हैं |

### Step 8.5 — The other event workflows

Build each one exactly like Step 8.4: a **Webhook** node (POST, the path below, Header Auth `Lewise secret`, Respond Immediately), then the nodes listed. The API already sends each event with the data shown (all under `$json.body`).

| # | Workflow and Webhook path | Sent by the API when | Data you can use | Nodes after the Webhook |
| --- | --- | --- | --- | --- |
| 1 | `send-otp` | Someone asks for a login or signing code | `phone`, `code`, `name`, `lang`, `purpose` | **Telegram** to the team chat: `Code for {{ $json.body.phone }}: {{ $json.body.code }}` (pilot only). After DLT approval, replace it with an **HTTP Request** to your SMS provider. |
| 2 | `visit-booked` | A tenant books a visit | `day`, `slot`, `property{}`, `tenant{}`, `owner{}` | Done in Step 8.4 |
| 3 | `token-paid` | A token payment is verified | `amount`, `paymentId`, `bookingCode`, `unitName`, `property{}`, `tenant{}`, `owner{}` | **Send Email** receipt to the tenant (amount, payment id, booking code) · **Telegram** to the team: "Token ₹{{amount}} — {{tenant.name}} — {{property.title}}" |
| 4 | `agreement-signed` | The tenant signs | `number`, `pdfUrl`, `start`, `property{}`, `tenant{}`, `owner{}` | **HTTP Request** GET `{{ $json.body.pdfUrl }}` with Response Format **File** (needs ngrok's address in `API_PUBLIC_URL` while on your laptop — see the note below) → **Send Email** to the tenant with Attachments = `data` · a second **Send Email** to the owner if `owner.email` is set · **Wait** 1 day → **Send Email**: "Need movers or cleaning?" with a link to `/services` |
| 5 | `new-lead` | Someone sends the Contact form | `name`, `phone`, `email`, `role`, `message` | **Telegram** to the team · **IF** email is not empty → **Send Email** "Thanks, we reply within 2 working hours" |
| 6 | `listing-submitted` | An owner adds a listing | `slug`, `title`, `city`, `locality`, `owner{}` | **Telegram** to the team: "Visit and photograph: {{title}}, {{locality}}, {{city}} — owner {{owner.name}} {{owner.phone}}" |
| 7 | `support-ticket` | An owner opens a support ticket | `ticket`, `topic`, `subject`, `text`, `business`, `owner{}` | **Telegram** to the team |
| 8 | `email-code` | A tenant verifies their email | `email`, `name`, `code`, `lang` | **Send Email**: "Your Lewise code is {{code}}" |
| 9 | `service-booked` | A tenant books movers or cleaning | `service`, `date`, `price`, `tenant{}` | **Telegram** to the team · **Send Email** confirmation to the tenant |
| 10 | `user-signed-up`, `booking-stage`, `owner-replied`, `listing-approved`, `support-message` | Other moments | see Appendix C | Optional: **Telegram** to the team |

**About PDF links while the API runs on your laptop:** n8n Cloud cannot open `http://localhost:4000/...`. While testing workflow 4, set `API_PUBLIC_URL=https://around-entrap-pledge.ngrok-free.dev` in `.env` (and keep ngrok running), so new agreement links point at the ngrok address.

### Step 8.6 — Scheduled workflows (they ask your API for a list, then send)

First build `rent-reminders` click by click:

1. **Create workflow** → name `rent-reminders`.
2. **Add first step → Schedule Trigger** → Trigger Interval **Days**, Days Between Triggers `1`, Trigger at Hour **9am**, Minute `0`.
3. **+ → Edit Fields (Set)** → rename the node `Settings` → **Add field**: name `apiBase`, type String, value `https://around-entrap-pledge.ngrok-free.dev`. (In Phase 9 you change only this value.)
4. **+ → HTTP Request**:
   - Method **GET**, URL (Expression) `{{ $('Settings').item.json.apiBase }}/api/internal/rent-due`
   - Authentication **Generic Credential Type** → **Header Auth** → `Lewise secret`
   - **Send Headers** on → name `ngrok-skip-browser-warning`, value `true`
5. **+ → Split Out** → Field To Split Out: `items`. Now each row is one item, and its fields are top-level (`{{ $json.tenant.name }}`).
6. **+ → IF** → condition `{{ $json.kind }}` is equal to `reminder`.
   - **true** → **Send Email** to `{{ $json.tenant.email }}`, subject `Rent due on {{ $json.dueOn }}`, text: `Hello {{ $json.tenant.name }}, your rent of ₹{{ $json.amount }} for {{ $json.property }} is due on {{ $json.dueOn }}. Booking {{ $json.bookingCode }}.`
   - **false** (overdue) → **Send Email** to the tenant (polite "rent pending" text) **and** **Telegram** to the team: `Overdue: {{ $json.tenant.name }} — {{ $json.property }} — ₹{{ $json.amount }} since {{ $json.dueOn }}`.
7. Click **Execute workflow** to try it now (with no active bookings due, the HTTP node returns `items: []` and nothing is sent — that is correct).
8. **Publish**, and set the error workflow in **Settings**.

Then build the others the same way (Schedule Trigger → Settings → HTTP Request to the path → Split Out `items` → send):

| # | Workflow | Schedule (IST) | API path | Send |
| --- | --- | --- | --- | --- |
| 11 | `visit-reminders` | Daily 8:00 | `/api/internal/visits-today` | Email each tenant: "Your visit to {{property}} is today at {{slot}}. Directions: {{mapUrl}}" |
| 12 | `rent-reminders` | Daily 9:00 | `/api/internal/rent-due` | Built above |
| 13 | `unpaid-token-nudge` | Every 6 hours (trial) | `/api/internal/unpaid-tokens` | Email: "Your place at {{property}} is not held yet. Pay the ₹{{token}} token to hold it." (the API marks each one, so nobody gets it twice in a day) |
| 14 | `owner-weekly-report` | Mondays 8:00 | `/api/internal/owner-weekly` | Email each owner: enquiries, visits, tokens, revenue for the week |
| 15 | `payout-run` | 1st and 15th, 10:00 (Schedule Trigger → **Months**, Trigger at Day of Month 1; add a second trigger rule for day 15) | `/api/internal/payouts` | Telegram to you: one line per owner with total and bank last 4 |
| 16 | `review-requests` | Daily 11:00 | `/api/internal/review-requests` | Email: "How is {{property}}? Rate it here: <your website>{{link}}" |
| 17 | `agreement-expiry` | Daily 10:00 | `/api/internal/expiring-agreements` | Email tenant and owner: "Agreement {{number}} ends on {{end}}. Renew or give notice in the app." |
| 18 | `reverify-listings` | Mondays 9:00 | `/api/internal/reverify` | Telegram to the team: the list of listings to visit again |

**After Split Out, an empty list sends nothing.** That is the normal result while your database has only sample data.

The sample owners have no email address. To test owner emails, add an `email` to one owner's document in the `partners` collection in Compass, and put an **IF** node (`email` is not empty) before every owner **Send Email** node so rows without an email are skipped.

### Step 8.7 — Make test data for the scheduled workflows

To see `rent-reminders` send something, make one booking look due:

1. In Compass, open `bookings`, pick the signed booking from Phase 6 → edit: set `stage` to `active` and `start` to a date 3 days from today but in an earlier month (for example, if today is 7 November, use `2026-10-10`). **Update**.
2. In n8n, open `rent-reminders` → **Execute workflow**. You receive the reminder email.
3. Put the booking back afterwards (or run `npm run seed:fresh` later).

### Step 8.8 — The error alarm: `error-alerts`

1. **Create workflow** `error-alerts` → first step **Error Trigger**.
2. **+ → Telegram** → team chat → text: `n8n failed: {{ $json.workflow.name }} — {{ $json.execution.error.message }}`.
3. **Publish**. Then in **every** other workflow: **⋯ → Settings → Error workflow → error-alerts → Save**.

### Step 8.9 — Keep within 1,000 runs

| Source | Runs in 14 days |
| --- | --- |
| 6 daily schedules (visits, rent, reviews, expiry …) | about 84 |
| `unpaid-token-nudge` every 6 hours | 56 |
| Weekly and payout schedules | about 6 |
| Your tests (events from Thunder Client and the website) | keep under about 600 |

Check usage in the Cloud console. If you run low, switch the schedules off (unpublish) and run them by hand with **Execute workflow**.

### Check

- Workflows 1–9 fire from real actions through your API (check **Executions**).
- Each scheduled workflow runs by hand and on its schedule.
- A broken node (try a wrong URL in one HTTP Request) sends an alert to Telegram.

---

## Phase 9 — Export the workflows and run n8n on your PC (trial days 12–14)

**Goal:** all workflows are saved as JSON files in your project, and n8n runs on your computer with the same workflows.

### Step 9.1 — Download every workflow (day 12, before the trial ends)

1. Create the folder `G:\RENTAL\Lewise\Automations\workflows`.
2. In n8n, open each workflow → **⋯** (top right) → **Download**. Save it as `<workflow-name>.json` in that folder. Repeat for all of them (about 19).
3. Also download the full backup: Cloud console → **Export** → **Download workflows** (keep the file next to the others).
4. Commit them: in `G:\RENTAL\Lewise\Automations` run `git init`, `git add .`, `git commit -m "n8n workflows from the cloud trial"`.

The JSON files hold the nodes, settings and credential **names**, but not the secret values ([n8n docs](https://docs.n8n.io/build/manage-workflows/export-and-import.md)). Do not post them publicly: Webhook paths and team chat ids are inside.

### Step 9.2 — Install Docker Desktop

1. Download from [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) → run the installer → keep **Use WSL 2** ticked → restart Windows when asked.
2. Open Docker Desktop, accept the terms, skip sign-in. Wait until the bottom-left says **Engine running**.
3. In the terminal: `docker --version` prints a version.

### Step 9.3 — Run n8n on your PC

In `G:\RENTAL\Lewise\Automations`, create `docker-compose.yml`:

```yaml
services:
  n8n:
    image: n8nio/n8n
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - GENERIC_TIMEZONE=Asia/Kolkata
      - TZ=Asia/Kolkata
      - N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true
    volumes:
      - n8n_data:/home/node/.n8n
volumes:
  n8n_data:
```

Then:

```powershell
cd G:\RENTAL\Lewise\Automations
docker compose up -d
```

Open `http://localhost:5678` and create your owner account (email + password). Your workflows and credentials are kept in the `n8n_data` volume across restarts ([n8n Docker docs](https://docs.n8n.io/hosting/installation/docker/)).

Without Docker, `npx n8n` also runs n8n on Node 24 for a quick try, but n8n is phasing out the npm install, so Docker is the long-term choice.

### Step 9.4 — Create the credentials again

**Credentials → Create credential** — the three from Step 8.3, with the **same names**: `Lewise secret`, `Lewise Telegram`, `Lewise email`.

### Step 9.5 — Import the workflows

1. **Overview → Create workflow** → **⋯ → Import from File…** → choose `error-alerts.json` first → **Save**.
2. Repeat for every other file.
3. In each imported workflow:
   - Open every node that shows a warning triangle (credential not found) and pick the credential with the same name.
   - In scheduled workflows, open the **Settings** node and change `apiBase` to `http://host.docker.internal:4000` (from inside Docker, your PC's API is at `host.docker.internal`, not `localhost`). Remove the `ngrok-skip-browser-warning` header if you like; it does no harm.
   - **⋯ → Settings → Error workflow → error-alerts**.
   - **Publish**.

### Step 9.6 — Point the API at your own n8n

In `Backend/.env`:

```
N8N_WEBHOOK_URL=http://localhost:5678/webhook
API_PUBLIC_URL=http://localhost:4000
```

Restart `npm run dev`. You can stop ngrok now.

### Check

- Book a visit through the API: the Telegram and email arrive from your own n8n (**Executions** shows the run).
- Run `rent-reminders` by hand: the HTTP Request node reaches `host.docker.internal:4000`.
- The trial ending changes nothing for Lewise.

### If something goes wrong

| Problem | Fix |
| --- | --- |
| `docker compose` not recognized | Docker Desktop is not running; open it and wait for **Engine running**. |
| HTTP Request: `ECONNREFUSED 127.0.0.1:4000` | Use `http://host.docker.internal:4000`, and make sure `npm run dev` is running. |
| API terminal: `[n8n] visit-booked answered 404` | The workflow is not published, or the Webhook path is different. |
| Telegram node error `chat not found` | The bot must be a member of the group; the chat id starts with `-100`. |

n8n on your PC runs only while your PC is on. For the live site, n8n moves to an always-on server in Phase 12 (same import steps).

---

## Phase 10 — Connect the website to the backend (Week 7)

**Goal:** the website reads and writes real data through the API instead of the sample data and the browser's storage.

Work **one page at a time**, test it, commit, then move to the next. Keep both servers running: the API (`Backend` → `npm run dev`) and the website (`Frontend` → `npm run dev`). The website runs on `http://localhost:5173`, and every `/api/...` call it makes goes to port 4000 by itself (that is already set in `vite.config.js`).

### Step 10.1 — Add the API helper: `Frontend/src/lib/backend.js`

Create this **new** file. It holds every call the website makes. The old `src/lib/api.js` stays until all pages use the new one.

```javascript
// Frontend/src/lib/api.js — every call the website makes to the backend.
// Vite forwards /api to http://localhost:4000 (see vite.config.js); in production Netlify forwards it to Render.

export class ApiError extends Error {
  constructor(status, message, details) {
    super(message);
    this.status = status;
    this.details = details;
  }
}

async function http(path, { method = 'GET', body, form } = {}) {
  const res = await fetch(`/api${path}`, {
    method,
    credentials: 'include', // send the login cookie
    headers: form ? undefined : { 'Content-Type': 'application/json' },
    body: form || (body !== undefined ? JSON.stringify(body) : undefined),
  });
  const data = await res.json().catch(() => ({}));
  if (!res.ok) throw new ApiError(res.status, data.error || `Request failed (${res.status})`, data.details);
  return data;
}

const qs = (params) => new URLSearchParams(Object.entries(params).filter(([, v]) => v !== undefined && v !== '' && v !== null)).toString();

export const api = {
  // Login
  sendCode: (phone, purpose = 'login', lang = 'en') => http('/auth/otp/send', { method: 'POST', body: { phone, purpose, lang } }),
  verifyCode: (phone, code, signup) => http('/auth/otp/verify', { method: 'POST', body: { phone, code, signup } }),
  me: () => http('/auth/me'),
  logout: () => http('/auth/logout', { method: 'POST' }),

  // Listings
  cities: () => http('/cities'),
  searchListings: (filters) => http(`/properties?${qs(filters)}`),
  getListing: (slug) => http(`/properties/${slug}`),

  // Tenant
  bookVisit: (payload) => http('/visits', { method: 'POST', body: payload }),
  submitContact: (payload) => http('/contact', { method: 'POST', body: payload }),
  updateProfile: (patch) => http('/me/profile', { method: 'PATCH', body: patch }),
  uploadPhoto: (file) => {
    const form = new FormData();
    form.append('photo', file);
    return http('/me/photo', { method: 'POST', form });
  },
  removePhoto: () => http('/me/photo', { method: 'DELETE' }),
  sendEmailCode: () => http('/me/email/send-code', { method: 'POST' }),
  verifyEmail: (code) => http('/me/email/verify', { method: 'POST', body: { code } }),
  verifyId: (idType, idLast4) => http('/me/id-verify', { method: 'POST', body: { idType, idLast4 } }),
  saved: () => http('/me/saved'),
  save: (slug) => http(`/me/saved/${slug}`, { method: 'PUT' }),
  unsave: (slug) => http(`/me/saved/${slug}`, { method: 'DELETE' }),
  myBookings: () => http('/me/bookings'),

  // Booking, payment, agreement
  startBooking: (payload) => http('/bookings', { method: 'POST', body: payload }),
  getBooking: (id) => http(`/bookings/${id}`),
  payToken: (bookingId) => http('/payments/token', { method: 'POST', body: { bookingId } }),
  verifyPayment: (payload) => http('/payments/verify', { method: 'POST', body: payload }),
  sendSignCode: (id) => http(`/bookings/${id}/sign/send-code`, { method: 'POST' }),
  sign: (id, code, start) => http(`/bookings/${id}/sign`, { method: 'POST', body: { code, start } }),
  bookService: (serviceId, date) => http('/services/orders', { method: 'POST', body: { serviceId, date } }),

  // Owner portal
  partnerOverview: () => http('/partner/overview'),
  partnerListings: () => http('/partner/properties'),
  addListing: (payload) => http('/partner/properties', { method: 'POST', body: payload }),
  editListing: (slug, patch) => http(`/partner/properties/${slug}`, { method: 'PATCH', body: patch }),
  units: (slug) => http(`/partner/properties/${slug}/units`),
  saveUnit: (unitId, patch) => http(`/partner/units/${unitId}`, { method: 'PATCH', body: patch }),
  partnerBookings: (stage = 'all') => http(`/partner/bookings?${qs({ stage })}`),
  moveBooking: (id, stage) => http(`/partner/bookings/${id}`, { method: 'PATCH', body: { stage } }),
  conversations: (kind = 'tenant') => http(`/partner/conversations?${qs({ kind })}`),
  messages: (id) => http(`/partner/conversations/${id}/messages`),
  reply: (id, text) => http(`/partner/conversations/${id}/messages`, { method: 'POST', body: { text } }),
  newTicket: (payload) => http('/partner/tickets', { method: 'POST', body: payload }),
  saveSettings: (patch) => http('/partner/settings', { method: 'PATCH', body: patch }),
};

// Sends the tenant to the payment page and returns what /payments/verify needs.
//   fake mode -> pretends the payment worked (no keys in Backend/.env yet)
//   Stripe    -> goes to Stripe's Checkout page; the tenant comes back to the Agreement page
//                with ?session_id=..., which then calls api.verifyPayment({ orderId: session_id })
//   Razorpay  -> opens Razorpay's window on this page
export async function startPayment(order) {
  if (order.fake) return { orderId: order.orderId, paymentId: `pay_fake_${Date.now()}`, signature: 'fake-signature' };
  if (order.provider === 'stripe') {
    window.location.assign(order.url);
    return null;
  }
  if (!window.Razorpay) {
    await new Promise((resolve, reject) => {
      const s = document.createElement('script');
      s.src = 'https://checkout.razorpay.com/v1/checkout.js';
      s.onload = resolve;
      s.onerror = () => reject(new Error('Could not load Razorpay. Check your internet connection.'));
      document.head.appendChild(s);
    });
  }
  return new Promise((resolve, reject) => {
    const rz = new window.Razorpay({
      key: order.keyId,
      amount: order.amount,
      currency: order.currency,
      order_id: order.orderId,
      name: 'Lewise',
      description: 'Refundable token',
      prefill: order.prefill,
      theme: { color: '#0E5A62' },
      handler: (r) => resolve({ orderId: r.razorpay_order_id, paymentId: r.razorpay_payment_id, signature: r.razorpay_signature }),
      modal: { ondismiss: () => reject(new Error('Payment window closed. No money was taken.')) },
    });
    rz.on('payment.failed', (r) => reject(new Error(r.error?.description || 'Payment failed.')));
    rz.open();
  });
}
```

### Step 10.2 — Show photos from both places

Owner photos will be full URLs (Cloudinary or `/api/uploads`), while the sample photos are Unsplash ids. In `Frontend/src/data/listings.js`, change the `photo` helper to:

```javascript
export const photo = (id, w = 720) => (String(id).startsWith('http') ? id : `${U}${id}?auto=format&fit=crop&w=${w}&q=60`);
```

### Step 10.3 — Login and the session (`AppContext.jsx` and `Auth.jsx`)

1. In `Frontend/src/context/AppContext.jsx`, import the helper and load the logged-in user when the site opens:

```javascript
import { api } from '../lib/backend';

// inside AppProvider, next to the other effects:
const [ready, setReady] = useState(false);
useEffect(() => {
  api.me()
    .then(({ user }) => setUser(user))
    .catch(() => setUser(null))   // 401 = nobody logged in
    .finally(() => setReady(true));
}, []); // eslint-disable-line react-hooks/exhaustive-deps
```

   Change `login` to `login: (u) => setUser(u)` (the API now keeps the accounts), change `logout` to `logout: async () => { await api.logout().catch(() => {}); setUser(null); }`, and add `ready` to the context value so `RequireAuth` can wait for it before sending someone to the login page.

2. In `Frontend/src/pages/Auth.jsx`, add `import { api } from '../lib/backend';`, add `lang` to the `useApp()` line, remove the `hasAccount` checks (the API now answers "no account" or "already exists" itself), and replace the end of `sendCode` and the whole of `verify` with API calls:

```javascript
// sendCode — make it `async`, and after the field checks (`setErrors(err); if (Object.keys(err).length) return;`):
try {
  await api.sendCode(form.phone, signup ? 'signup' : 'login', lang);
  setSent(true);
} catch (e) {
  setErrors({ phone: t(e.message) });
}

// verify
const verify = async (e) => {
  e.preventDefault();
  try {
    const { user: me } = await api.verifyCode(form.phone, otp, signup
      ? { name: form.name.trim(), email: form.email.trim(), city: form.city, occupation: form.occupation, lang }
      : undefined);
    login(me);
    toast(t(signup ? 'Your account is ready' : 'You are logged in'));
    navigate(back || (me.role === 'partner' ? '/partner' : '/'));
  } catch (err) {
    setErrors({ otp: t(err.message) });
  }
};
```

   Owners now log in on the same form with their own number (for example `9848021345`); the "Try a demo account" buttons can be removed.

3. Test: log out, sign up with a new number, refresh the page (you stay logged in), log out.

### Step 10.4 — Listings and search (`Rentals.jsx`, `Home.jsx`, `ListingDetail.jsx`)

1. In `AppContext.jsx`, load the listings of the chosen city from the API instead of `LISTINGS`:

```javascript
const [listings, setListings] = useState([]);
useEffect(() => {
  api.searchListings({ city, limit: 50 }).then((r) => setListings(r.items)).catch(() => setListings([]));
}, [city]);
```

   Keep the existing `getListing(id)` working by looking in `listings` first and, if it is not there, calling `api.getListing(id)` on the listing page.

2. On `ListingDetail.jsx`, load the units with the listing: `api.getListing(id).then(({ listing, units }) => ...)`, and use those `units` instead of `unitsFor(id)`.
3. `Rentals.jsx` can keep using `filterListings` on the loaded list for instant filtering; for larger cities, call `api.searchListings(filters)` whenever the filters change.
4. In `ListingDetail.jsx`, the visit dialog calls `api.bookVisit({ propertyId: l.id, day, slot })` instead of `bookVisit`.
5. In `Contact.jsx`, call `api.submitContact(form)`.

### Step 10.5 — Checkout and payment (`Checkout.jsx`)

Replace `saveDetails` and `pay`:

```javascript
import { api, startPayment } from '../lib/backend';

const [bookingId, setBookingId] = useState(null);

const saveDetails = async (e) => {
  e.preventDefault();
  // ...keep the existing field checks...
  const { booking } = await api.startBooking({ propertyId: l.id, unitId: unit?.id, tenant: { name: form.name.trim(), email: form.email.trim(), address: form.address.trim() } });
  setBookingId(booking.id);
  setStep(1);
};

const pay = async () => {
  setPaying(true);
  try {
    const order = await api.payToken(bookingId);
    const result = await startPayment(order);        // Stripe: goes to Stripe's page and does not come back here
    if (!result) return;
    await api.verifyPayment(result);                   // fake mode and Razorpay
    navigate(`/agreement/${l.id}?b=${bookingId}`);
  } catch (err) {
    toast(t(err.message), 'neutral');
  } finally {
    setPaying(false);
  }
};
```

With Stripe, the tenant pays on Stripe's page and comes back to the Agreement page with `session_id` in the address. The Agreement page finishes the job when it opens:

```javascript
const sessionId = params.get('session_id');
useEffect(() => {
  if (sessionId) api.verifyPayment({ orderId: sessionId }).then(loadBooking).catch((e) => toast(t(e.message), 'neutral'));
}, [sessionId]); // eslint-disable-line react-hooks/exhaustive-deps
```

If the tenant presses Back on Stripe's page, they return to the checkout page with `?cancelled=1`; show "Payment cancelled. No money was taken." Test card: `4242 4242 4242 4242`.

### Step 10.6 — Agreement (`Agreement.jsx`)

1. Load the booking: `api.getBooking(params.get('b'))` gives `booking`, `listing`, `payment` and `agreement`. Pass them to `AgreementDoc` (its fields already match: `tenantSnapshot` has the tenant's name, phone, email and address).
2. **Send code** button: `await api.sendSignCode(bookingId)`.
3. **Sign**: `const { agreement } = await api.sign(bookingId, otp, start)`, then show the signed view.
4. **Download PDF**: `window.open(agreement.pdfUrl)` — the real PDF made by the API.

### Step 10.7 — Profile, saved places and account

| Page action | Call |
| --- | --- |
| Save profile | `api.updateProfile(patch)` → `setUser(user)` |
| Change photo | `api.uploadPhoto(file)` (send the original file; the server limits it to 5 MB) |
| Remove photo | `api.removePhoto()` |
| Verify email | `api.sendEmailCode()`, then `api.verifyEmail(code)` |
| Verify ID | `api.verifyId(idType, idLast4)` |
| Heart button | `api.save(slug)` / `api.unsave(slug)` |
| Account → Bookings / Saved | `api.myBookings()` / `api.saved()` |
| Book movers or cleaning | `api.bookService(serviceId, date)` |

### Step 10.8 — Owner portal (`pages/partner/*`)

| Page | Calls |
| --- | --- |
| Overview | `api.partnerOverview()` |
| Listings | `api.partnerListings()`, `api.editListing(slug, { status })`, `api.addListing(...)` |
| Pricing | `api.units(slug)`, `api.saveUnit(unitId, { price, deposit, free })` |
| Bookings | `api.partnerBookings(stage)`, `api.moveBooking(id, nextStage)` |
| Support | `api.conversations('tenant' or 'support')`, `api.messages(id)`, `api.reply(id, text)`, `api.newTicket(...)` |
| Settings | `api.saveSettings(...)` |

### Step 10.9 — Turn off the sample data

When every page uses `backend.js`, remove the `lw-accounts`, `lw-bookings`, `lw-listing-edits` and `lw-unit-edits` storage from `AppContext.jsx`. Keep `lw-lang` and `lw-city`: they are personal preferences, not data.

### Check

Clear the browser's site data (DevTools → Application → Clear site data), then: sign up → search Kurnool → book a visit → reserve → pay the test token → sign → open the PDF → see the booking on the owner's dashboard (log in as the owner). Telegram and emails arrive from n8n. Everything is in Compass.

---

## Phase 11 — Move the database to MongoDB Atlas (Week 8)

**Goal:** the data lives in MongoDB Atlas (cloud), ready for the live site. Compass connects to Atlas the same way it connected to your PC.

### Step 11.1 — Create the free cluster

1. Sign up at [mongodb.com/cloud/atlas/register](https://www.mongodb.com/cloud/atlas/register).
2. Create a project `lewise`.
3. **Create cluster** → **Free (M0)** → provider **AWS**, region **Mumbai (ap-south-1)** → name `lewise-cluster` → **Create**. The free tier has 512 MB of storage and no backups ([Atlas pricing](https://www.mongodb.com/pricing)).
4. **Database Access → Add New Database User** → username `lewise_app` → **Autogenerate Secure Password** → copy it → role **Read and write to any database** → Add User.
5. **Network Access → Add IP Address → Add Current IP Address** → Confirm.
6. **Clusters → Connect → Drivers** → copy the connection string. Put your password in place of `<db_password>` and add `lewise` after `.net/`:

```
mongodb+srv://lewise_app:YOURPASSWORD@lewise-cluster.xxxxx.mongodb.net/lewise?retryWrites=true&w=majority&appName=lewise-cluster
```

### Step 11.2 — Connect Compass to Atlas

Compass → **Add new connection** → paste the Atlas string → name it `Lewise Atlas` → **Save & Connect**. You now have two connections in Compass: local and Atlas.

### Step 11.3 — Copy your data across

Choose one:

- **A. Only sample and test data so far (simplest):** in `Backend/.env`, put the Atlas string in `MONGODB_URI`, then run `npm run seed`. The listings, cities and owners appear in Atlas. Test users and bookings stay behind on your PC.
- **B. Copy everything, exactly:** install **MongoDB Database Tools** ([mongodb.com/try/download/database-tools](https://www.mongodb.com/try/download/database-tools), Windows msi), open a new terminal, then:

```powershell
mongodump --uri "mongodb://127.0.0.1:27017/lewise" --out G:\RENTAL\Lewise\db-backup
mongorestore --uri "mongodb+srv://lewise_app:YOURPASSWORD@lewise-cluster.xxxxx.mongodb.net" --nsInclude "lewise.*" G:\RENTAL\Lewise\db-backup
```

- **C. One collection at a time with Compass:** in the local connection, open a collection → **Export Data → Export the full collection → JSON**; in the Atlas connection, create the same collection → **Add Data → Import JSON**.

### Step 11.4 — Switch the API

`Backend/.env`: `MONGODB_URI=<the Atlas string>`. Restart `npm run dev`. The terminal says `MongoDB connected: lewise`. Indexes are created by Mongoose on start.

### Check

- `/api/properties?city=kurnool` answers from Atlas (Compass → Atlas → `properties` shows the documents).
- Keep the local database as your practice copy; switch back any time by changing one line.

### If something goes wrong

| Message | Fix |
| --- | --- |
| `querySrv ENOTFOUND` | Typo in the string, or your network blocks it; try a mobile hotspot. |
| `bad auth : authentication failed` | Wrong password; reset it in Database Access (letters and digits only avoids encoding problems). |
| `Could not connect to any servers ... whitelist` | Your IP changed: Network Access → Add Current IP Address. |

---

## Phase 12 — Security, tests and going live (Weeks 8–9)

**Goal:** the site, the API and n8n run online on your own domain, safely, with alerts when something breaks.

### Step 12.1 — Security checklist

- [ ] `.env` is never committed (check `git status` does not list it); production secrets are typed into the hosts' settings.
- [ ] `NODE_ENV=production` online: fake payments and the `123456` code switch off by themselves.
- [ ] A new, long `JWT_SECRET` and `N8N_SHARED_SECRET` for production (not the ones from your laptop).
- [ ] Every route checks its input with zod, so text fields cannot carry database operators.
- [ ] Rate limits are on for login, OTP, the contact form and services.
- [ ] Owners can change only their own listings; tenants see only their own bookings (Phase 7 test).
- [ ] Payments: the amount comes from the database; the API asks Stripe itself whether a session is paid; the webhook signature is checked; a paid payment can never be changed back.
- [ ] Only the ID type and last 4 characters are stored.
- [ ] Atlas Network Access lists only your hosts; the database user has a long password.
- [ ] n8n has a strong owner password and runs on HTTPS; every Webhook uses Header Auth.

### Step 12.2 — Automatic tests

1. `npm install --save-dev vitest supertest mongodb-memory-server`
2. Add to `package.json` scripts: `"test": "vitest run"`.
3. Create `tests/auth.test.js`:

```javascript
import { beforeAll, afterAll, expect, test } from 'vitest';
import request from 'supertest';
import mongoose from 'mongoose';
import { MongoMemoryServer } from 'mongodb-memory-server';

let mongo, app;
beforeAll(async () => {
  mongo = await MongoMemoryServer.create();
  Object.assign(process.env, { MONGODB_URI: mongo.getUri(), JWT_SECRET: 'test-secret', CLIENT_URL: 'http://localhost:5173' });
  await mongoose.connect(mongo.getUri());
  app = (await import('../src/app.js')).default;
});
afterAll(async () => { await mongoose.disconnect(); await mongo.stop(); });

test('sign-up, then /me works with the cookie', async () => {
  const agent = request.agent(app);
  await agent.post('/api/auth/otp/send').send({ phone: '9876543210', purpose: 'signup' }).expect(200);
  await agent.post('/api/auth/otp/verify').send({ phone: '9876543210', code: '123456', signup: { name: 'Test User' } }).expect(200);
  const me = await agent.get('/api/auth/me').expect(200);
  expect(me.body.user.name).toBe('Test User');
});

test('a wrong code is refused', async () => {
  await request(app).post('/api/auth/otp/send').send({ phone: '9876543211', purpose: 'signup' });
  const res = await request(app).post('/api/auth/otp/verify').send({ phone: '9876543211', code: '111111', signup: { name: 'X Y' } });
  expect(res.status).toBe(400);
});
```

4. `npm test`. Add tests the same way for search filters, booking ownership, payment verification (good and tampered signature) and stage changes. Run `npm test` before every deploy.

### Step 12.3 — Backups

- On your PC: `mongodump --uri "<string>" --out G:\RENTAL\Lewise\db-backup\%DATE%` once a week (Windows **Task Scheduler** can run it).
- On Atlas: the free tier has no backups. Before real tenants pay, move to **Flex** (up to $30/month, with backups) or run the weekly `mongodump` against Atlas.

### Step 12.4 — Where each part runs

| Part | Host | Pilot plan | Notes |
| --- | --- | --- | --- |
| Database | MongoDB Atlas | Free M0 → Flex when you need backups | Mumbai region |
| API | [Render](https://render.com/pricing) web service | Free to try; $7/month to stay awake | The free plan sleeps when idle |
| Website | Netlify | Free | Forwards `/api/*` to Render, so cookies work |
| n8n | A small server (VPS) with Docker, or n8n Cloud | VPS roughly ₹500–800/month (approximate); n8n Cloud from €20/month ([n8n pricing](https://n8n.io/pricing/)) | Must be online 24×7 for the schedules |
| Photos and PDFs | Cloudinary | Free plan | Set `CLOUDINARY_URL` |
| Domain | Any registrar | About ₹800/year for `.in` (approximate) | `lewise.in`, `api.lewise.in`, `auto.lewise.in` |

### Step 12.5 — Deploy

1. **GitHub.** Create a private repository and push `Backend`, `Frontend` and `Automations` (one repository with three folders is fine). `.env` stays out.
2. **Cloudinary.** Sign up at [cloudinary.com](https://cloudinary.com) → Dashboard → copy the **API environment variable** (`cloudinary://...`) → it becomes `CLOUDINARY_URL`.
3. **Render (API).** New → **Web Service** → your repository → Root Directory `Backend` → Build Command `npm install` → Start Command `npm start` → add every setting from `.env` under **Environment**, with production values, plus `NODE_ENV=production`, `TZ=Asia/Kolkata`, `CLIENT_URL=https://lewise.in`, `API_PUBLIC_URL=https://api.lewise.in`. Add Render's outbound IP addresses (shown in its settings) to Atlas Network Access.
4. **Netlify (website).** Add new site → from GitHub → Base directory `Frontend` → Build `npm run build` → Publish `Frontend/dist` → environment `VITE_USE_API=true` and `VITE_GOOGLE_MAPS_API_KEY`. Create `Frontend/public/_redirects`:

```
/api/*  https://<your-render-name>.onrender.com/api/:splat  200
/*      /index.html  200
```

5. **n8n.** On the server, install Docker, copy `docker-compose.yml`, add `N8N_HOST=auto.lewise.in`, `N8N_PROTOCOL=https` and `WEBHOOK_URL=https://auto.lewise.in/` to its `environment`, put Caddy in front for free HTTPS, then repeat Phase 9 Steps 9.4–9.5 (credentials and import). In each scheduled workflow's **Settings** node set `apiBase` to `https://api.lewise.in`. In Render set `N8N_WEBHOOK_URL=https://auto.lewise.in/webhook`.
6. **Payments live.** **Stripe** (after your invite and account activation): switch the Dashboard to live mode, put the live secret key (`sk_live_...`) in Render as `STRIPE_SECRET_KEY`, then **Developers → Webhooks → Add endpoint** `https://api.lewise.in/api/payments/webhook` with the events `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `checkout.session.async_payment_failed` and `checkout.session.expired`; copy its signing secret into `STRIPE_WEBHOOK_SECRET`. **Razorpay** instead: after KYC, live keys in Render, `PAYMENT_PROVIDER=razorpay`, and a webhook for `payment.captured` and `payment.failed` with its secret in `RAZORPAY_WEBHOOK_SECRET`.
7. **DNS.** Point `lewise.in` at Netlify, `api.lewise.in` at Render and `auto.lewise.in` at the n8n server. Each gives free HTTPS.

### Step 12.6 — Watch it

- **Uptime:** a free UptimeRobot monitor on `https://api.lewise.in/api/health` every 5 minutes, alerting your Telegram.
- **Errors:** the `error-alerts` workflow; Render's **Logs** tab for the API.
- **Atlas alerts:** storage above 80%, many connections.
- **Adding a city:** add it to `CITIES`, `LANDMARKS` and `LOCALITY_MEDIANS` in the frontend data and run `npm run seed`, or insert one `cities` document in Compass.

### Check

The full flow from Phase 10 works on `https://lewise.in`, tests pass, and the uptime and error alerts reach your phone.

---

## Appendix A — The complete `src/app.js`

After Phase 7 your file matches this:

```javascript
import express from 'express';
import cors from 'cors';
import helmet from 'helmet';
import morgan from 'morgan';
import cookieParser from 'cookie-parser';
import { env } from './config/env.js';
import { errorHandler, notFound } from './middleware/errors.js';
import { UPLOAD_DIR } from './services/storage.js';
import authRoutes from './routes/auth.js';
import cityRoutes from './routes/cities.js';
import propertyRoutes from './routes/properties.js';
import visitRoutes from './routes/visits.js';
import contactRoutes from './routes/contact.js';
import meRoutes from './routes/me.js';
import bookingRoutes from './routes/bookings.js';
import paymentRoutes, { paymentWebhook } from './routes/payments.js';
import serviceRoutes from './routes/services.js';
import partnerRoutes from './routes/partner.js';
import adminRoutes from './routes/admin.js';
import internalRoutes from './routes/internal.js';

const app = express();

app.set('trust proxy', 1); // Render / Netlify sit in front of the API: use the visitor's real IP
app.use(helmet({ crossOriginResourcePolicy: { policy: 'cross-origin' } }));
app.use(cors({ origin: env.clientUrl, credentials: true }));
app.use(morgan(env.isProd ? 'combined' : 'dev'));

// The payment webhook (Stripe or Razorpay) needs the raw bytes, so it is registered before the JSON reader.
app.post('/api/payments/webhook', express.raw({ type: 'application/json' }), paymentWebhook);

app.use(express.json({ limit: '1mb' }));
app.use(cookieParser());

// Uploaded files when Cloudinary is not set up yet.
app.use('/api/uploads', express.static(UPLOAD_DIR, { maxAge: '7d' }));

app.get('/api/health', (req, res) => res.json({ ok: true, time: new Date().toISOString() }));

app.use('/api/auth', authRoutes);
app.use('/api/cities', cityRoutes);
app.use('/api/properties', propertyRoutes);
app.use('/api/visits', visitRoutes);
app.use('/api/contact', contactRoutes);
app.use('/api/me', meRoutes);
app.use('/api/bookings', bookingRoutes);
app.use('/api/payments', paymentRoutes);
app.use('/api/services', serviceRoutes);
app.use('/api/partner', partnerRoutes);
app.use('/api/admin', adminRoutes);
app.use('/api/internal', internalRoutes);

app.use('/api', notFound);
app.use(errorHandler);

export default app;
```

## Appendix B — Every API route

| Method and path | Who | Phase |
| --- | --- | --- |
| `GET /api/health` | Anyone | 2 |
| `POST /api/auth/otp/send`, `POST /api/auth/otp/verify`, `GET /api/auth/me`, `POST /api/auth/logout` | Anyone / logged in | 4 |
| `GET /api/cities` | Anyone | 5 |
| `GET /api/properties`, `GET /api/properties/:slug` | Anyone | 5 |
| `POST /api/visits` | Logged in | 5 |
| `POST /api/contact` | Anyone | 5 |
| `GET/PATCH /api/me/profile`, `POST/DELETE /api/me/photo`, `POST /api/me/email/send-code`, `POST /api/me/email/verify`, `POST /api/me/id-verify` | Logged in | 5 |
| `GET /api/me/saved`, `PUT/DELETE /api/me/saved/:slug`, `GET /api/me/bookings` | Logged in | 5 |
| `POST /api/bookings`, `GET /api/bookings/:id`, `POST /api/bookings/:id/sign/send-code`, `POST /api/bookings/:id/sign` | Logged in (own bookings) | 6 |
| `POST /api/payments/token`, `POST /api/payments/verify` | Logged in | 6 |
| `POST /api/payments/webhook` | Stripe or Razorpay (signed) | 6 / 12 |
| `POST /api/services/orders`, `GET /api/services/orders` | Logged in | 6 |
| `GET /api/partner/overview`, `GET/POST /api/partner/properties`, `PATCH /api/partner/properties/:slug`, `POST /api/partner/properties/:slug/photos` | Owner | 7 |
| `GET /api/partner/properties/:slug/units`, `PATCH /api/partner/units/:unitId` | Owner | 7 |
| `GET /api/partner/bookings`, `PATCH /api/partner/bookings/:id` | Owner | 7 |
| `GET /api/partner/conversations`, `GET/POST /api/partner/conversations/:id/messages`, `POST /api/partner/tickets`, `PATCH /api/partner/settings` | Owner | 7 |
| `GET /api/admin/properties`, `PATCH /api/admin/properties/:slug`, `GET /api/admin/leads` | Admin | 7 |
| `GET /api/internal/visits-today`, `rent-due`, `unpaid-tokens`, `owner-weekly`, `payouts`, `review-requests`, `expiring-agreements`, `reverify` | n8n (secret header) | 7 |

## Appendix C — Events the API sends to n8n

| Event (Webhook path) | Sent when | Main fields |
| --- | --- | --- |
| `send-otp` | Login, sign-up or signing code | `phone`, `code`, `name`, `lang`, `purpose` |
| `user-signed-up` | New account | `name`, `phone`, `email`, `city`, `lang` |
| `visit-booked` | Visit booked | `day`, `slot`, `property`, `tenant`, `owner` |
| `new-lead` | Contact form | `name`, `phone`, `email`, `role`, `message` |
| `email-code` | Email check | `email`, `name`, `code`, `lang` |
| `token-paid` | Token verified | `amount`, `paymentId`, `bookingCode`, `unitName`, `property`, `tenant`, `owner` |
| `agreement-signed` | Agreement signed | `number`, `pdfUrl`, `start`, `property`, `tenant`, `owner`, `lang` |
| `service-booked` | Movers, cleaning … | `service`, `date`, `price`, `tenant` |
| `listing-submitted` | Owner adds a listing | `slug`, `title`, `city`, `locality`, `owner` |
| `listing-approved` | Admin approves a listing | `slug`, `title` |
| `booking-stage` | Owner moves a booking | `code`, `stage`, `tenant` |
| `owner-replied` | Owner replies to a tenant | `text`, `business`, `tenant` |
| `support-ticket`, `support-message` | Owner contacts Lewise | `ticket`, `topic`, `subject`, `text`, `business`, `owner` |

Every event also has `event` (its name) and `at` (the time).

## Appendix D — Daily commands

| To | Run |
| --- | --- |
| Start the API | `cd G:\RENTAL\Lewise\Backend` → `npm run dev` |
| Start the website | `cd G:\RENTAL\Lewise\Frontend` → `npm run dev` |
| Start n8n (after Phase 9) | `cd G:\RENTAL\Lewise\Automations` → `docker compose up -d` |
| Reach the API from n8n Cloud (Phase 8 only) | `ngrok http --domain=around-entrap-pledge.ngrok-free.dev 4000` |
| Reset the sample data | `npm run seed:fresh` |
| Save your work | `git add .` → `git commit -m "what changed"` |

## Sources

Checked on 7 November 2026.

- [n8n — start your free trial (14 days, 1,000 runs, 90 days to download)](https://docs.n8n.io/deploy/use-n8n-cloud/start-your-free-trial.md)
- [n8n — download workflows from n8n Cloud](https://docs.n8n.io/deploy/use-n8n-cloud/download-workflows.md)
- [n8n — export and import workflows](https://docs.n8n.io/build/manage-workflows/export-and-import.md)
- [n8n — Docker install and timezone settings](https://docs.n8n.io/hosting/installation/docker/)
- [n8n — npm install and supported Node.js versions](https://docs.n8n.io/hosting/installation/npm/)
- [n8n — pricing](https://n8n.io/pricing/)
- [Node.js — release lines](https://nodejs.org/en/about/previous-releases)
- [MongoDB — install Community Edition on Windows](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/)
- [MongoDB — Atlas pricing and free tier](https://www.mongodb.com/pricing)
- [Stripe — accounts are invite-only in India](https://support.stripe.com/questions/stripe-accounts-are-invite-only-in-india)
- [Stripe — Checkout](https://docs.stripe.com/payments/checkout)
- [Razorpay — Node.js integration steps](https://razorpay.com/docs/payments/server-integration/nodejs/integration-steps/)
- [Render — pricing](https://render.com/pricing)

