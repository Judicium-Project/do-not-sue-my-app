# Supabase

## Row-level security on every table

Enable RLS on every table in an exposed schema. Tables without RLS can be read and written by anyone with the public anon key.

```sql
alter table public.profiles enable row level security;
```

Run the same statement for every table. Check the state:

```sql
select schemaname, tablename, rowsecurity
from pg_tables
where schemaname = 'public'
order by tablename;
```

Every row with `rowsecurity = false` in the public schema is a problem to fix or a decision to make.

## Owner-only policies

Use policies scoped to the signed-in user:

```sql
create policy "users read own profile"
on public.profiles
for select
to authenticated
using (auth.uid() = user_id);

create policy "users update own profile"
on public.profiles
for update
to authenticated
using (auth.uid() = user_id)
with check (auth.uid() = user_id);
```

Add insert and delete policies only where needed. Do not write `using (true)` policies on user data.

## Service role key

The service role key bypasses RLS. Keep it on the server only. Never place it in client code, in a public repo, or in a `NEXT_PUBLIC_` or `VITE_` variable.

## Storage buckets

Private buckets for user uploads. Add policies that scope reads and writes to the owner's path, for example `auth.uid()::text = (storage.foldername(name))[1]`.

## Checks

- every table has RLS enabled
- every policy is scoped to the owner or a defined role
- no policy uses `true` on user data
- the service role key is not in the client bundle (search the built output)
- test with the anon key from a logged-out session that reads of other users' rows return nothing

Read the current Supabase documentation for any function or setting name you are not sure about, and do not guess names.
