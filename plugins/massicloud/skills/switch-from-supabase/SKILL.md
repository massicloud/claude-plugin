---
name: switch-from-supabase
description: Change an app from supabase-js to MassiCloud - what to replace, what works differently and what doesn't exist. Use when the person wants to move an app or a project from Supabase to MassiCloud.
---

# From Supabase to MassiCloud

## 1. The data

The person does this in the portal, because it needs their database password: https://app.massicloud.work/databases/migrate. Never ask for that password or a service key in the chat. The first copy belongs in a development stage. Guide: https://docs.massicloud.work/concepts/migration/

Tables, rows, access rules, functions, triggers and users come over. Buckets keep their names, unless the person changes one in the migration: then change it in the code too.

## 2. The code

Find everything first: `@supabase/`, `supabase.`, `SUPABASE_`. Tell the person what has no replacement **before** you change code. Work on a branch.

| supabase-js | MassiCloud |
|---|---|
| `createClient(url, key)` | `createClient({ url, key, stage })` from `@massicloud/client` |
| `auth.signInWithPassword({ email, password })` | `auth.signIn({ email, password })` |
| `auth.signInWithOtp({ email })` | `auth.signInWithEmail({ email })` |
| `auth.verifyOtp({ email, token, type })` | `auth.verifyEmailCode({ email, code })` |
| `auth.signInWithOAuth({ provider })` | `auth.signInWithProvider({ provider, redirectTo })`, then `auth.handleRedirect()` on that page |
| `auth.resetPasswordForEmail(email)` | `auth.requestPasswordReset(email)`, then `auth.confirmPasswordReset({ token, new_password })` |
| `data.session`, `data.user` after signing in | `data` is the session, `data.user` the user |
| `from().select()`, filters, `order`, `range`, `upsert` | The same |
| `storage.from(b).remove([a, b])` | `remove(key)`, one at a time |
| `createSignedUrl(...)`, `data.signedUrl` | `createSignedUrl(...)`, `data.url` |

Read `node_modules/@massicloud/client/dist/index.d.ts` before you use a call that isn't in this table.

## 3. What works differently

- **Realtime on tables** (`postgres_changes`) doesn't exist. Publish a message from the server after the write, and subscribe to that channel.
- **Edge Functions and cron jobs** don't exist: they need a server of the person's own.
- **Rules on files** don't come over. In a private bucket, each user reaches only their own files.
- Sign-in providers other than Google, and sign-in by phone, don't exist.
- Everyone signs in once more. 2FA is set up again.

## 4. Check it

Run the app against the development stage: sign up, sign in, read, write, upload. Check with a second user that nobody sees someone else's rows. Then follow "The day you switch" in the guide.
