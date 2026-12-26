---
name: massicloud-sdk
description: Write JavaScript or TypeScript with the MassiCloud SDK, @massicloud/client - queries, sign-in, files, realtime and chat. Use when code imports @massicloud/client or an app needs MassiCloud as its backend.
---

# The MassiCloud SDK

```ts
import { createClient } from '@massicloud/client'

export const massi = createClient({
  url:   'https://api.massicloud.work/v1/my-project', // ends with the project's slug
  key:   import.meta.env.VITE_MASSI_KEY,              // the anon key, mc_anon_...
  stage: 'production',                                 // required
  // db: 'main',                                       // the default
})
```

- Keys come from the portal: the project's **Settings**, **API Keys**. Ask the person to put them in their environment file. Never ask them to paste a key in the chat.
- The **service key** (`mc_service_...`) passes every access rule. Server only, never in a browser or mobile app, with `auth: { persistSession: false }`.
- Take the stage from the environment too, so that a test never writes to production. Keys are the same in every stage.
- Every call returns `{ data, error }` and doesn't throw. Check `error`; `error.code` is stable, `error.message` is for people.

## Data

```ts
const { data, error, count } = await massi.from<Todo>('todos')
  .select('id, title', { count: 'exact' })
  .eq('done', false).order('created_at', { ascending: false }).range(0, 19)

await massi.from('todos').insert({ title: 'Hello' }).single()
await massi.from('todos').update({ done: true }).eq('id', id)
await massi.from('todos').delete().eq('id', id)
await massi.from('users').upsert({ email, name }, { onConflict: 'email' })
await massi.db('analytics').from('events').select()   // another database of the stage
```

`update` and `delete` without a filter touch every row. Filters are joined with AND.

## Sign-in

```ts
await massi.auth.signUp({ email, password })
await massi.auth.signIn({ email, password })          // not signInWithPassword
await massi.auth.signInWithEmail({ email })           // sends a code
await massi.auth.verifyEmailCode({ email, code })
await massi.auth.signInWithProvider({ provider: 'google', redirectTo })
await massi.auth.handleRedirect()                     // on the redirectTo page
await massi.auth.signOut()
const { data: { user } } = await massi.auth.getUser()
```

`error.code === 'mfa_required'`: ask for the code, then `massi.auth.mfa.verify({ code })`. `email_not_verified`: ask for the code from the email.

## Files

```ts
const bucket = massi.storage.from('avatars')
await bucket.upload(`users/${user.id}/photo.png`, file)   // needs a signed-in user
const { data: blob } = await bucket.download(key)
const { data: link } = await bucket.createSignedUrl(key, 3600)  // link.url
await bucket.remove(key)                                   // one key at a time
```

## Realtime

Channels carry messages, not table changes. Only a server with the service key publishes; clients subscribe.

```ts
const sub = massi.channel('orders:42').subscribe({ onMessage: (m) => render(m.data) })
sub.unsubscribe()
```

For chat between users, use `massi.chat(id)`: https://docs.massicloud.work/sdk/javascript/realtime/chat/

Anything else: read https://docs.massicloud.work/sdk/javascript/overview/ or the types in `node_modules/@massicloud/client/dist/index.d.ts`. Don't assume that a method of supabase-js exists.
