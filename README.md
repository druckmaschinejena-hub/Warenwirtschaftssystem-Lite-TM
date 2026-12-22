# Warenwirtschaft Textildruck – T&M Druck Jena

Webanwendung für Lager, Wareneingang, Produkte und Aufträge im Textildruck. Mehrere Personen arbeiten gleichzeitig, Änderungen erscheinen live. Betrieb: T&M Druck Jena.

## Aufbau

Es gibt keinen Build-Schritt und keinen eigenen Server.

```
index.html (Browser) ──HTTPS / Realtime──► Supabase (Auth, Postgres), Region West EU (Irland)
```

| Pfad | Inhalt |
|---|---|
| `index.html` | Komplette Oberfläche (HTML, CSS, JavaScript) |
| `supabase/01_tabellen.sql` | Tabellen, Indizes, Grundkonfiguration |
| `supabase/02_funktionen.sql` | Geschäftslogik |
| `supabase/03_rechte.sql` | Trigger, RLS, Rechte, Realtime |
| `supabase/04_zweifaktor.sql` | Zwei-Faktor-Pflicht in der Datenbank |
| `supabase/pruefung.sql` | Kontrollabfrage, jede Zeile soll `ok = true` sein |

Bibliotheken (per CDN mit Integritätsprüfung): supabase-js 2.121.0, ExcelJS 4.4.0.

## Grundregeln

1. **Die App schreibt nie direkt in Tabellen.** Angemeldete Nutzer dürfen nur lesen; jede Änderung läuft über eine Datenbankfunktion (`rpc`).
2. **Bestände ändert nur `_move()`.** Sie bucht Bestand und Journal in einem Schritt.
3. **Berechtigungen prüft die Datenbank**, nicht die Oberfläche. Jede neue von außen aufrufbare `SECURITY DEFINER`-Funktion braucht `is_member()` oder `is_admin()`.

## Datenmodell

| Tabelle | Inhalt |
|---|---|
| `items` | Artikel mit Kategorie, Variante/Größe, Bestand, Mindestbestand |
| `products`, `product_parts` | Produkte und ihr Materialbedarf |
| `jobs` | Aufträge |
| `stock_movements` | Journal aller Buchungen |
| `purchases` | Bestellungen |
| `profiles` | Benutzer, Rolle, Freischaltung |
| `app_config` | `roll_width_cm` (30), `waste_pct` (5) |

- Kategorien: Textil, Flockfolie, Flexfolie, DTF-Motiv, Sonstiges. Folien werden in Metern geführt, alles andere in Stück (nur ganze Zahlen).
- Textilgrößen: 152, 164, S, M, L, XL, XXL.
- Auftragsstatus: `neu` → `prod` → `fertig` → `geliefert`, jeweils ein Schritt vor oder zurück. `storniert` nur aus `neu`.
- Material wird beim **Anlegen** des Auftrags abgebucht, beim Storno zurückgebucht.
- Folienbedarf in Metern: `Stück × Höhe × Breite × (100 + waste_pct) / (roll_width_cm × 10000)`

## Funktionen

| Bereich | Funktionen |
|---|---|
| Lager | `create_item`, `adjust_stock`, `set_stock`*, `admin_update_item`*, `delete_item`*, `delete_textile_model`*, `archive_textile_model`* |
| Produkte | `save_product`, `archive_product`, `admin_delete_product`* |
| Aufträge | `book_order`, `set_job_status`, `cancel_order`, `archive_job` |
| Einkauf | `place_order`, `mark_arrived`, `cancel_purchase`, `archive_purchase`, `receive_goods` |
| Benutzer | `profile_directory`, `is_member`, `is_admin` |

\* nur für Admins. Funktionen mit `_` am Anfang sind intern.

## Einrichtung

### Datenbank (leeres Supabase-Projekt)
1. Im SQL Editor `01`, `02` und `03` nacheinander ausführen.
2. Unter Authentication die freie Registrierung abschalten und TOTP als zweiten Faktor zulassen.
3. Benutzer im Dashboard anlegen. Neue Konten sind inaktiv.
4. Ersten Admin freischalten:
   ```sql
   update public.profiles set role = 'admin', is_active = true where email = 'ADRESSE';
   ```
5. In der App anmelden und Zwei-Faktor einrichten.
6. Wenn **alle aktiven** Benutzer Zwei-Faktor haben: `04` ausführen, danach `pruefung.sql`.

Weitere Benutzer werden in der Tabelle `profiles` freigeschaltet (`is_active`, `role`). Mindestens ein aktiver Admin muss bleiben.

### App
In `index.html` die Projekt-URL und den Publishable Key in `supabase.createClient(...)` eintragen, die URL auch in der Content-Security-Policy (`connect-src`). Danach die Prüfsummen neu berechnen (siehe unten).

Der Publishable Key darf öffentlich sein. **Secret-Key, `service_role`-Key und Datenbankpasswort gehören nie ins Repository.**

### Hosting (geplant: GitHub Pages)
1. Im Repository unter Settings → Pages den Branch `main`, Ordner `/`, wählen.
2. Die entstehende Adresse in Supabase unter Authentication → URL Configuration als Site URL eintragen.

GitHub Pages ist im kostenlosen GitHub-Tarif nur für öffentliche Repositories verfügbar.

## Zwei-Faktor aktivieren und prüfen

Bis `04_zweifaktor.sql` ausgeführt ist, verlangt nur die Oberfläche den zweiten Faktor. Direkte API-Aufrufe kommen mit E-Mail und Passwort durch.

1. Alle aktiven Benutzer melden sich in der App an und richten Zwei-Faktor ein. Fehlt er bei jemandem, bricht das Skript ohne Änderung ab.
2. `supabase/04_zweifaktor.sql` im SQL Editor ausführen.
3. `supabase/pruefung.sql` ausführen: alle Zeilen sollen `ok = true` zeigen.

Wer `02_funktionen.sql` später erneut ausführt, überschreibt `is_member()` und `is_admin()` und muss danach `04` wiederholen.

<details>
<summary>04_zweifaktor.sql (Update 9b)</summary>

```sql
-- Update 9b – ERST ausführen, wenn sich alle aktiven Benutzer in V9 mit Zwei-Faktor angemeldet haben.
-- Ab dann verlangt die Datenbank selbst Zwei-Faktor (aal2), auch bei direkten API-Aufrufen.
begin;
do $$ declare fehlt text; begin
  select string_agg(p.name, ', ') into fehlt from public.profiles p
  where p.is_active and not exists (select 1 from auth.mfa_factors f where f.user_id = p.id and f.factor_type = 'totp' and f.status = 'verified');
  if fehlt is not null then raise exception 'Abbruch, Zwei-Faktor fehlt noch bei: %', fehlt; end if;
end $$;

create or replace function public.is_member() returns boolean language sql stable security definer set search_path = '' as $$
  select (select auth.jwt() ->> 'aal') = 'aal2'
     and exists (select 1 from public.profiles p where p.id = (select auth.uid()) and p.is_active)
$$;
create or replace function public.is_admin() returns boolean language sql stable security definer set search_path = '' as $$
  select (select auth.jwt() ->> 'aal') = 'aal2'
     and exists (select 1 from public.profiles p where p.id = (select auth.uid()) and p.role = 'admin' and p.is_active)
$$;
commit;
```

</details>

<details>
<summary>pruefung.sql (Kontrollabfrage)</summary>

```sql
-- Prüfung: alle Zeilen sollen ok = true sein (nach 9a; die Zeile "zweifaktor" erst nach 9b).
select * from (values
 ('anon ohne Tabellenrechte', not exists (select 1 from information_schema.role_table_grants where table_schema='public' and grantee='anon')),
 ('anon ohne Funktionsrechte', not exists (select 1 from pg_proc p where p.pronamespace='public'::regnamespace and has_function_privilege('anon', p.oid, 'execute'))),
 ('kein Schreibrecht auf items', not exists (select 1 from information_schema.role_table_grants where table_schema='public' and table_name='items' and grantee='authenticated' and privilege_type in ('INSERT','UPDATE','DELETE'))),
 ('kein Löschrecht auf products', not exists (select 1 from information_schema.role_table_grants where table_schema='public' and table_name='products' and grantee='authenticated' and privilege_type='DELETE')),
 ('profiles ohne E-Mail lesbar', not exists (select 1 from information_schema.column_privileges where table_schema='public' and table_name='profiles' and grantee='authenticated' and column_name in ('email','created_at'))),
 ('profiles ohne read_all', not exists (select 1 from pg_policies where tablename='profiles' and policyname='read_all')),
 ('neue Benutzer inaktiv', (select prosrc from pg_proc where proname='handle_new_user') like '%false%' and (select prosrc from pg_proc where proname='handle_new_user') not like '%admin%'),
 ('alle Tabellen mit RLS', not exists (select 1 from pg_class c where c.relnamespace='public'::regnamespace and c.relkind='r' and not c.relrowsecurity)),
 ('zweifaktor (nach 9b)', (select prosrc from pg_proc where proname='is_member') like '%aal2%')
) t(pruefung, ok);
```

</details>

## Code ändern

Die Content-Security-Policy erlaubt nur Skripte mit passender Prüfsumme. **Nach jeder Änderung an einem `<script>`-Block** muss dessen `sha256-…` im `<meta>`-Tag ersetzt werden, sonst startet er nicht:

```bash
python3 -c "
import re,hashlib,base64
h=open('index.html',encoding='utf-8',newline='').read().replace('\r\n','\n')
for s in re.findall(r'<script>(.*?)</script>',h,re.S):
    print('sha256-'+base64.b64encode(hashlib.sha256(s.encode()).digest()).decode())
"
```

Bei einem Versionswechsel einer Bibliothek zusätzlich die URL in der Policy und das `integrity`-Attribut anpassen.

Datenbankänderungen zuerst in einem Testprojekt ausprobieren und als SQL-Datei im Repository ablegen. Die App und die Datenbank haben keine Versionsprüfung: beide zusammen aktualisieren.

## Daten und Backup

Die Betriebsdaten liegen ausschließlich in der Supabase-Datenbank, nicht im Repository.

- Der kostenlose Tarif hat keine automatischen Backups und pausiert Projekte nach etwa einer Woche ohne Aktivität.
- Der Excel-Export (Reiter „Speichern“) enthält Lagerbestand, Bestellungen, Aufträge und das Journal des laufenden Quartals. **Er ist keine Datensicherung.**
- Vollständige Sicherung: [`supabase db dump`](https://supabase.com/docs/reference/cli/supabase-db-dump), Schema und Daten getrennt. Die Dateien nie ins Repository legen.
- Ein fester Sicherungsrhythmus ist noch offen.

## Bekannte Einschränkungen

- In der Produktivdatenbank war `04_zweifaktor.sql` am 22.12.2026 noch nicht eingespielt.
- Die Folienformel rechnet nach Fläche und kann den realen Verbrauch unterschätzen.
- Aufträge lassen sich nicht bearbeiten; ein Auftrag hat genau ein Produkt.
- Keine Migrationshistorie in Supabase und keine automatischen Tests.
- In der Produktivdatenbank gibt es zwei identische Indizes auf `purchases`; die SQL-Dateien legen nur einen an.
