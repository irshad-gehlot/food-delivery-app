# Authentication Setup — Supabase Auth (free tier)

Supabase is used **only for authentication**. All application data lives in MongoDB Atlas.

## Part A — Create a Supabase account
1. Go to https://supabase.com and click **Start your project**.
2. Sign up with GitHub or email, and verify your email if asked.
3. If prompted, create an **Organization** (name it anything; plan: **Free**).

## Part B — Create the project
1. Click **New project**.
2. Fill in:
   - **Name:** `food-delivery-app`
   - **Database password:** click *Generate a password* and save it in a password manager (we won't use it, but it is required).
   - **Region:** the closest to you (e.g., Mumbai / `ap-south-1`).
   - **Plan:** Free.
3. Click **Create new project** and wait 1–2 minutes.

## Part C — Configure authentication
1. Left sidebar → **Authentication** → **Providers** → make sure **Email** is enabled.
2. For development, under Email settings, turn **Confirm email** OFF (easier testing). Turn it ON before going live.
3. **Authentication → URL Configuration:**
   - **Site URL:** `http://localhost:3000`
   - **Redirect URLs:** add `http://localhost:3000/**` (add your Vercel URL later).

## Part D — Get the API keys
1. Left sidebar → **Project Settings** (gear icon) → **API** (or **API Keys**).
2. Copy these values:
   - **Project URL** → `NEXT_PUBLIC_SUPABASE_URL`
   - **anon / public key** (or *publishable key*) → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - **service_role key** (or *secret key*) → `SUPABASE_SERVICE_ROLE_KEY` — **secret: server only, never expose in the browser or commit to git**.
3. Put them in `.env.local` at the project root:
   ```
   NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=...
   SUPABASE_SERVICE_ROLE_KEY=...
   ```
4. Confirm `.env.local` is listed in `.gitignore` (Next.js adds it by default).

## Part E — Verify
Authentication → **Users** → **Add user** → create a test user. It should appear in the list.

## Part F — MongoDB Atlas (you said you'll handle this)
1. Create the account at https://www.mongodb.com/cloud/atlas and a free **M0** cluster.
2. **Database Access** → add a database user with a password.
3. **Network Access** → allow your IP (and `0.0.0.0/0` temporarily for Vercel; tighten later).
4. **Connect → Drivers** → copy the connection string into `.env.local`:
   ```
   MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/food-delivery?retryWrites=true&w=majority
   ```

## Part G — Cloudinary (image hosting)
1. Sign up free at https://cloudinary.com.
2. Dashboard → copy **Cloud name**, **API Key**, **API Secret**.
3. Add to `.env.local` (secret stays server-side):
   ```
   CLOUDINARY_CLOUD_NAME=...
   CLOUDINARY_API_KEY=...
   CLOUDINARY_API_SECRET=...
   ```

Share the values securely (never in chat or git) when scaffolding begins.
