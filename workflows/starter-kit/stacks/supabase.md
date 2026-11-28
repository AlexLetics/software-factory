# Stack-Pack: Supabase (Postgres, Auth, Storage)

Gilt, wenn `docs/stack.md` unter „Stack-Packs" `supabase` nennt.

## Datenbank
- Schema-Änderungen **nur als Migrations-Datei** in `supabase/migrations/<zeitstempel>_<name>.sql`. Nie SQL von Hand gegen eine echte Datenbank ausführen. Die Factory hat keinen Zugriff auf Produktionsdaten und braucht ihn nicht.
- **Row Level Security auf jeder neuen Tabelle**, Policies für select, insert, update, delete. Standardmuster für Nutzerdaten: `auth.uid() = user_id`.
- Indizes auf Spalten, nach denen gefiltert oder sortiert wird. Fremdschlüssel mit bewusstem `ON DELETE`.
- Listen-Abfragen immer mit `.limit()`. Keine N+1-Abfragen, Joins über Supabase-Selects.

## Zugriff aus der App
- Client über `@supabase/supabase-js` bzw. `@supabase/ssr`. Schlüssel nur aus Umgebungsvariablen (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`), nie im Code.
- Der Service-Role-Key gehört nie in Client-Code.

## Tests in der Factory
- **Echtes Supabase im Job gibt es über `factory-db`** (Docker im Container per Sysbox). Es ist derselbe lokale
  Stack wie beim Menschen (`supabase start` mit `supabase/config.toml` und allen Migrationen des Branches),
  ohne Produktionsdaten und ohne echte Schlüssel. Auth-Hooks, Zeilenrechte gegen `anon`/`authenticated` und die
  Löschkaskade von `auth.users` sind damit prüfbar und **müssen geprüft werden**, wenn die Änderung sie berührt.
- Ablauf: `factory-db start` → Tests, die das lokale Supabase brauchen → `factory-db stop`. Oder in einem Schritt:
  `factory-db run -- <befehl>`. Fehlende `env(...)`-Werte aus `config.toml` (Hook-Secrets, Captcha …) setzt
  `factory-db` als Wegwerf-Testwerte und legt sie in `/work/db.env` ab, falls ein Test denselben Wert braucht.
  Beim Start wartet der Job, bis die anderen Factory-Läufe fertig sind
  (Datenbank-Modus: immer nur ein Job mit Datenbank, mit mehr Speicher). Die Wartezeit zählt nicht gegen das
  Zeitlimit. Den Modus **so kurz wie möglich halten** und immer mit `factory-db stop` freigeben.
- In `.factory/setup.json` gehören die Datenbanktests als **eigener Check** mit `factory-db run -- …`
  (z. B. `"test-db": "factory-db run -- npm run test -w <paket>"`), damit `factory-verify` sie auf dem gepushten
  Commit wirklich ausführt. Nicht mehr per Filter aus den Checks ausschließen.
- Meldet `factory-db start` „nicht eingerichtet“ (Exit 3), läuft der Server ohne Datenbank-Modus: Dann wie bisher
  Supabase-Client mocken, Migrationen als Datei prüfen und im PR deutlich vermerken, was ungeprüft blieb.
- Im PR vermerken, welche Migrationen beim Merge angewendet werden müssen.

## Login
- Supabase Auth. Nach dem Signup ein Profil per Trigger anlegen, wenn das Datenmodell Profile vorsieht.
