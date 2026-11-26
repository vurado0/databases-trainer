---
title: "Databases – Lab Test 2 (Teil 1): Users/Roles, Privilegien, Trigger"
subtitle: "Zusammenfassung · UAH Bases de Datos 2026/27 · Prüfung Do 10.12.2026"
---

# Databases – LT2 Teil 1: Users/Roles · Privilegien · Trigger

> **Quelle:** Laboratory *Lesson 7 – „Triggers, users and privileges“* (Prof. Josefa Gómez, 36 Folien), `triggers.txt` (Trigger-Functions) und deine Abgabe *Assignment Lesson 7*.
>
> **System:** PostgreSQL + pgAdmin. Englische Fachbegriffe stehen ***kursiv***, weil die Prüfung auf Englisch ist.

**Legende (ohne Farben lesbar):**
**FETT** = Kernbegriff · ***kursiv*** = englischer Prüfungsbegriff · <u>unterstrichen</u> = typische Falle · `code` = Syntax · **⚠ FALLE** / **✔ MERKE** = Kästen

---

## 0. Das Wichtigste zuerst (1-Seiten-Überblick)

| Thema | Kern in einem Satz |
|---|---|
| **PL/pgSQL** | Blockstrukturierte Prozedursprache am Server: `DECLARE … BEGIN … END;` |
| **Trigger** | Objekt an einer **Tabelle**, das **automatisch** ***BEFORE/AFTER*** `INSERT/UPDATE/DELETE` eine **Funktion** ausführt. <u>Nie manuell aufrufbar.</u> |
| **Trigger = 2 Schritte** | ① **Trigger-Funktion** (`RETURNS trigger`, `LANGUAGE plpgsql`) ② `CREATE TRIGGER … EXECUTE PROCEDURE f();` |
| **NEW / OLD** | `NEW` = neue Zeile (INSERT/UPDATE), `OLD` = alte Zeile (UPDATE/DELETE); nur bei `FOR EACH ROW` |
| **Rückgabe** | BEFORE ROW: `RETURN NEW` → Operation läuft; `RETURN NULL` → Zeile wird **übersprungen**. AFTER: Rückgabewert egal |
| **User vs. Role** | In PostgreSQL ist alles eine **Role**. `CREATE USER` = `CREATE ROLE … LOGIN` |
| **Group Role** | Role **ohne** Login, sammelt Rechte → `GRANT gruppe TO user;` |
| **GRANT / REVOKE** | `GRANT priv ON objekt TO {user \| PUBLIC \| role} [WITH GRANT OPTION];` / `REVOKE priv ON objekt FROM …;` |
| **WITH GRANT OPTION** | Empfänger darf das Recht **weitergeben** |
| **Testen** | Als neuer User verbinden (pgAdmin: *Disconnect* → *Properties* → *Username*) oder `SET ROLE` |

---

## 1. PL/pgSQL – Grundlagen

### 1.1 Was ist PL/pgSQL?

- ***Procedural language*** für den **Server** (Postgres).
- Bietet: SQL-Support · Wiederverwendung von Code am Server · **Funktionen und Trigger** erstellen · eigene Typen/Funktionen/Operatoren · **Kontrollstrukturen** zusätzlich zu SQL · einfach zu nutzen.
- Ist eine ***block structured language***.

### 1.2 Aufbau einer Funktion

```sql
CREATE [OR REPLACE] FUNCTION name(parameter)
RETURNS typ AS $$          -- Folien: AS ' ... ' (alte Schreibweise)
DECLARE
    -- Variablen
BEGIN
    -- Anweisungen
    RETURN wert;
END;
$$ LANGUAGE plpgsql;
```

> **✔ MERKE:** In den Folien steht der Body in einfachen Hochkommas `AS ' … ' LANGUAGE 'plpgsql';`. Dann müssen Strings **innen verdoppelt** werden: `''Text''`. Mit `$$ … $$` entfällt das → **in der Prüfung `$$` nehmen**, ist sicherer.

**Verschachtelte Blöcke & Gültigkeitsbereich (Folie 3):**

```sql
CREATE FUNCTION functionName() RETURNS INTEGER AS $$
DECLARE
    amount INTEGER := 30;
BEGIN
    RAISE NOTICE 'The total amount is %', amount;   -- 30
    amount := 50;
    DECLARE
        amount INTEGER := 80;                       -- neue, innere Variable!
    BEGIN
        RAISE NOTICE 'The total amount is %', amount; -- 80
    END;
    RAISE NOTICE 'The total amount is %', amount;   -- 50 (äußere unverändert)
    RETURN amount;
END;
$$ LANGUAGE plpgsql;
```

> **⚠ FALLE:** Die innere Variable **verdeckt** die äußere nur im inneren Block. Nach `END;` gilt wieder die äußere (= 50, <u>nicht</u> 80).

### 1.3 Deklarationen (***Declarations***)

```sql
DECLARE
    user_id  INTEGER;
    amount   NUMERIC(5);
    url      VARCHAR;
    myrow    tableName%ROWTYPE;            -- ganze Zeile einer Tabelle
    myfield  tableName.attributeName%TYPE; -- Typ einer Spalte
    rec      RECORD;                       -- Zeile ohne festes Format
```

| Typ | Bedeutung |
|---|---|
| `%ROWTYPE` | ***row type*** – Struktur = Zeile der Tabelle |
| `%TYPE` | ***attribute type*** – übernimmt Datentyp einer Spalte |
| `RECORD` | ***record without specific format*** – Struktur ergibt sich erst bei Zuweisung |

**Zuweisung (***assignment***):**

```sql
user_id := 20;                                       -- identifier := expression
SELECT * INTO my_rec FROM emp WHERE empname = myname; -- SELECT INTO
```

> **✔ MERKE:** `SELECT … INTO` liefert ohne Treffer `NULL`-Werte und setzt `FOUND = false`; bei mehreren Treffern wird **die erste Zeile** genommen.

### 1.4 Kontrollstrukturen (***Control structures***)

```sql
RETURN expression;                         -- Ergebnis der Funktion

IF bedingung THEN … ELSIF … THEN … ELSE … END IF;

LOOP … END LOOP;                           -- Endlosschleife
EXIT WHEN bedingung;                       -- Schleife verlassen
WHILE bedingung LOOP … END LOOP;
FOR i IN 1..10 LOOP … END LOOP;            -- nur INTEGER
FOR rec IN SELECT … LOOP … END LOOP;       -- durch Abfrageergebnis iterieren
```

### 1.5 Cursor (***Cursors***)

**Wozu:** Speicherüberlauf vermeiden – Ergebnis wird **zeilenweise / in kleinen Portionen** gelesen.

| Schritt | Syntax |
|---|---|
| Deklarieren | `curs1 refcursor;` (ungebunden) · `curs2 CURSOR FOR SELECT * FROM tenk1;` · `curs3 CURSOR (key int) IS SELECT * FROM tenk1 WHERE unique1 = key;` |
| Öffnen | `OPEN curs1 FOR SELECT * FROM foo WHERE key = mykey;` · `OPEN curs2;` · `OPEN curs3(42);` |
| Lesen | `FETCH curs1 INTO rowvar;` · `FETCH curs2 INTO foo, bar, baz;` |
| Schließen | `CLOSE curs1;` |

**Beispiel (Folie 7):**

```sql
CREATE OR REPLACE FUNCTION cursor() RETURNS void AS $$
DECLARE
    curs1 refcursor;
    fila  client%ROWTYPE;   -- Folie: "row" (besser kein Schlüsselwort als Name)
BEGIN
    OPEN curs1 FOR SELECT * FROM client;
    FETCH curs1 INTO fila;
    RAISE NOTICE 'id: %, Name: %, Surname: %', fila.idClient, fila.name, fila.surname;
    WHILE true LOOP
        FETCH curs1 INTO fila;
        IF NOT FOUND THEN EXIT; END IF;     -- Ende erreicht
        RAISE NOTICE 'id: %, Name: %, Surname: %', fila.idClient, fila.name, fila.surname;
    END LOOP;
    CLOSE curs1;
END;
$$ LANGUAGE plpgsql;

SELECT * FROM cursor();
```

> **✔ MERKE:** `FOUND` ist nach `FETCH` `false`, wenn keine Zeile mehr kommt → damit Schleife beenden.

### 1.6 Fehler & Meldungen (***Errors and messages***)

```sql
RAISE level 'format' [, variable [, …]];
```

| Level | Wirkung |
|---|---|
| `INFO`, `NOTICE`, `WARNING` | Nur **Meldung** am Bildschirm, Ausführung läuft weiter |
| `EXCEPTION` | **Fehler werfen und Ausführung abbrechen** (Transaktion → Rollback) |

```sql
RAISE NOTICE 'Calling cs_create_job(%)', v_job_id;
RAISE EXCEPTION 'Inexistent ID --> %', user_id;
```

`%` = Platzhalter, wird der Reihe nach durch die Variablen ersetzt.

---

## 2. Trigger

### 2.1 Definition & Zweck

- **Trigger** = Objekt, das **einer Tabelle zugeordnet** und in der DB gespeichert ist; wird **vor oder nach** bestimmten Ereignissen (`INSERT`, `UPDATE`, `DELETE` …) ausgeführt.
- **Warum?**
  1. Nicht alles lässt sich mit **referenzieller Integrität** bzw. `CHECK` kontrollieren.
  2. Einziger Weg, **abgeleitete Attribute** (***derived attributes***) automatisch zu erzeugen.
  3. **Kontrolle, Administration, Sicherheit** (z. B. Protokollierung).
- <u>Ein Trigger kann **nicht manuell aufgerufen** werden</u> – er läuft automatisch als Reaktion auf ein Ereignis.
- Trigger gehören zu **einer bestimmten Datenbank** und gelten nur dort.
- **Die Funktion** bestimmt, ***was*** passiert. **Der Trigger** bestimmt ***wann*** (Ereignis) und ***welche*** Funktion.

### 2.2 Die zwei Schritte

**① Trigger-Funktion**

```sql
CREATE OR REPLACE FUNCTION funktionsname()
RETURNS trigger AS $$            -- Rückgabetyp MUSS "trigger" sein
DECLARE
    -- Variablen
BEGIN
    -- Logik
    RETURN NEW;                  -- oder RETURN NULL / RETURN OLD
END;
$$ LANGUAGE plpgsql;             -- Sprache: plpgsql
```

**② Trigger**

```sql
CREATE TRIGGER name
{ BEFORE | AFTER } { event [ OR ... ] }
ON table
[ FOR [ EACH ] { ROW | STATEMENT } ]
EXECUTE PROCEDURE funcname ( arguments );

DROP TRIGGER name ON table [ CASCADE | RESTRICT ];
```

Beispiel:

```sql
CREATE TRIGGER nombre_del_trigger
BEFORE INSERT OR UPDATE OR DELETE ON tabla
FOR EACH ROW
EXECUTE PROCEDURE nombre_de_la_funcion_asociada_al_trigger();
```

> **✔ MERKE:** Seit PostgreSQL 11 heißt es offiziell `EXECUTE FUNCTION`, `EXECUTE PROCEDURE` funktioniert aber weiter (Folien verwenden PROCEDURE – beides ist korrekt).
>
> **⚠ FALLE:** <u>Erst die Funktion, dann den Trigger anlegen.</u> `DROP TRIGGER` braucht immer `ON table`.

### 2.3 ROW vs. STATEMENT, BEFORE vs. AFTER

| | `FOR EACH ROW` | `FOR EACH STATEMENT` (Default) |
|---|---|---|
| Wie oft? | **einmal pro betroffener Zeile** | **einmal pro SQL-Befehl** (auch bei 0 Zeilen) |
| `NEW`/`OLD`? | **ja** | **nein** (NULL) |

| | `BEFORE` | `AFTER` |
|---|---|---|
| Typischer Zweck | Daten **prüfen / verändern** bevor sie geschrieben werden (Validierung, Stempel, abgeleitete Werte) | **Folgeaktionen**, wenn die Änderung sicher passiert ist (Log, Zähler in anderer Tabelle) |
| `NEW` ändern wirkt? | **ja** | **nein** |

### 2.4 Rückgabewert der Trigger-Funktion

| Situation | Was zurückgeben? | Effekt |
|---|---|---|
| BEFORE ROW, INSERT/UPDATE | `RETURN NEW;` | Zeile (ggf. verändert) wird geschrieben |
| BEFORE ROW, DELETE | `RETURN OLD;` | Löschen wird ausgeführt |
| BEFORE ROW, beliebig | `RETURN NULL;` | **Operation für diese Zeile wird still übersprungen** |
| AFTER / STATEMENT | `RETURN NULL;` (oder NEW) | Rückgabe wird **ignoriert** |
| Fehler | `RAISE EXCEPTION …` | gesamte Anweisung wird **abgebrochen** |

> **⚠ FALLE:** <u>Bei BEFORE DELETE `RETURN NEW` → NEW ist NULL → nichts wird gelöscht!</u> Bei DELETE `OLD` zurückgeben.

### 2.5 Spezielle Trigger-Variablen

| Variable | Typ | Inhalt |
|---|---|---|
| **`NEW`** | RECORD | neue Zeile bei **INSERT / UPDATE** (ROW-Level) |
| **`OLD`** | RECORD | alte Zeile bei **UPDATE / DELETE** (ROW-Level) |
| `TG_NAME` | name | Name des ausgelösten Triggers |
| `TG_WHEN` | text | `'BEFORE'` oder `'AFTER'` |
| `TG_LEVEL` | text | `'ROW'` oder `'STATEMENT'` |
| **`TG_OP`** | text | `'INSERT'`, `'UPDATE'` oder `'DELETE'` – welche Operation |
| `TG_RELID` | oid | Objekt-ID der Tabelle |
| `TG_RELNAME` | name | Name der Tabelle (neuer: `TG_TABLE_NAME`) |
| `TG_NARGS` | integer | Anzahl Argumente aus `CREATE TRIGGER` |
| `TG_ARGV[]` | text-Array | die Argumente (Index ab **0**) |

| Operation | `NEW` | `OLD` |
|---|---|---|
| INSERT | ✔ | ✘ |
| UPDATE | ✔ | ✔ |
| DELETE | ✘ | ✔ |

### 2.6 Beispiel 1 – Validierung + Stempel (Folie 10, `emp_stamp`)

```sql
CREATE TABLE emp (name text, salary integer, lastDate timestamp, lastUser text);

CREATE FUNCTION emp_stamp() RETURNS trigger AS $$
BEGIN
    -- Name und Gehalt müssen gesetzt sein
    IF NEW.name IS NULL THEN
        RAISE EXCEPTION 'The name cannot be NULL';
    END IF;
    IF NEW.salary IS NULL THEN
        RAISE EXCEPTION '% has a NULL salary', NEW.name;
    END IF;
    -- Gehalt darf nicht negativ sein
    IF NEW.salary < 0 THEN
        RAISE EXCEPTION '% cannot have a negative salary', NEW.name;
    END IF;
    -- Datum und User automatisch setzen
    NEW.lastDate := now();
    NEW.lastUser := current_user;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER emp_stamp BEFORE INSERT OR UPDATE ON emp
FOR EACH ROW EXECUTE PROCEDURE emp_stamp();
```

**Muster:** BEFORE + ROW, prüft `NEW`, ändert `NEW`, gibt `NEW` zurück.

### 2.7 Beispiel 2 – NID/DNI-Prüfung (`triggers.txt`)

Spanische NID = 8 Ziffern + 1 Kontrollbuchstabe. Buchstabe = `letrasValidas[(Zahl mod 23) + 1]`.

```sql
CREATE OR REPLACE FUNCTION check_nid() RETURNS trigger AS $$
DECLARE
    letrasValidas  CHAR(23) := 'TRWAGMYFPDXBNJZSQVHLCKE';
    letraCorrecta  CHAR;
    letraLeida     CHAR    := substring(NEW.nid, 9);                 -- 9. Zeichen
    numero         INTEGER := substring(NEW.nid from 1 for 8)::integer;
    resto          INTEGER;
BEGIN
    resto := numero % 23;
    letraCorrecta := substring(letrasValidas, resto + 1, 1);
    IF letraCorrecta = letraLeida THEN
        NEW.nid := numero::text || letraLeida;
        RAISE NOTICE 'The NID is correct';
    ELSE
        RAISE EXCEPTION 'The NID is not correct';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_check_nid BEFORE INSERT OR UPDATE ON person
FOR EACH ROW EXECUTE PROCEDURE check_nid();
```

> **⚠ FALLE:** In `triggers.txt` stehen typografische Anführungszeichen (`'…'`) → in echtem SQL **nur gerade** `'` verwenden. `substring(..., resto + 1, 1)`: Strings in SQL beginnen bei **1**, Modulo bei **0** → deshalb `+1`.

### 2.8 Beispiel 3 – Zähler-Meldung (`triggers.txt`)

```sql
CREATE OR REPLACE FUNCTION count_people() RETURNS trigger AS $$
DECLARE
    T1 integer;
BEGIN
    SELECT count(*) INTO T1 FROM "person";
    RAISE NOTICE 'Hello!';
    RAISE NOTICE 'There are % people', T1;
    RAISE NOTICE 'Goodbye';
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_count AFTER INSERT ON person
FOR EACH ROW EXECUTE PROCEDURE count_people();
```

> BEFORE vs. AFTER hier: Bei **BEFORE INSERT** zählt `count(*)` die neue Zeile **noch nicht**, bei **AFTER** schon.

### 2.9 Beispiel 4 – Audit-Log mit `TG_OP` (typische Prüfungsaufgabe)

```sql
CREATE TABLE log (tabla text, operacion text, usuario text, fecha timestamp);

CREATE OR REPLACE FUNCTION f_log() RETURNS trigger AS $$
BEGIN
    INSERT INTO log VALUES (TG_RELNAME, TG_OP, current_user, now());
    IF TG_OP = 'DELETE' THEN
        RETURN OLD;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_log AFTER INSERT OR UPDATE OR DELETE ON car
FOR EACH ROW EXECUTE PROCEDURE f_log();
```

### 2.10 Trigger in pgAdmin (GUI-Weg aus den Folien)

1. Ort: `<database> / Schemas / public / Trigger Functions`
2. Rechtsklick **Trigger Functions → New Trigger Function…**
3. Tab **Properties/General:** Name, **Owner** (meist `postgres`), **Schema** (Default `public`)
4. Tab **Definition:** ***Return type = `trigger`***, ***Language = `plpgsql`***
5. Tab **Code:** Body schreiben (`DECLARE … BEGIN … RETURN NULL | NEW; END;`)
6. Funktion erscheint in der Liste (sonst **Refresh**)
7. Dann im **SQL Editor** `CREATE TRIGGER …` ausführen

### 2.11 Nützliche Extras (über die Folien hinaus, schadet nicht)

```sql
CREATE TRIGGER t BEFORE UPDATE OF salary ON emp     -- nur wenn Spalte salary geändert
FOR EACH ROW WHEN (OLD.salary IS DISTINCT FROM NEW.salary)
EXECUTE PROCEDURE f();

ALTER TABLE emp DISABLE TRIGGER t;   -- / ENABLE TRIGGER t
```

---

## 3. Autorisierung in PostgreSQL: Users, Roles, Privilegien

### 3.1 Grundidee

- In SQL werden **Privilegien** auf **Tabellen, Attribute (Spalten), Views und Funktionen** vergeben (***granted***) und entzogen (***revoked***).
- Befehle: **`GRANT`** und **`REVOKE`**.
- <u>Nur **Systemadministratoren** und **Eigentümer (owner)** eines Objekts sollten das tun dürfen.</u>
- Empfehlung: **Group Roles** anlegen, auf die die Zugriffsbeschränkungen gelegt werden, und **User diesen Gruppen zuordnen** (statt jedem User einzeln Rechte zu geben).

### 3.2 User vs. Role

| | **User** (Login Role) | **Group Role** |
|---|---|---|
| Anlegen | `CREATE USER u WITH PASSWORD 'x';` | `CREATE ROLE g;` |
| Darf sich anmelden | **ja** (`LOGIN` implizit) | **nein** (`NOLOGIN` Default) |
| Zweck | Person/Anwendung | Rechte bündeln |

> **✔ MERKE:** `CREATE USER u` ≡ `CREATE ROLE u LOGIN`. Technisch gibt es in PostgreSQL nur **Roles**.

**Wichtige Optionen** (entsprechen den pgAdmin-Schaltern im Tab *Privileges*):

```sql
CREATE ROLE name [WITH]
    LOGIN | NOLOGIN              -- Can login?
    PASSWORD 'pw'                -- Tab "Definition"
    SUPERUSER | NOSUPERUSER      -- Superuser?
    CREATEDB | NOCREATEDB        -- Create databases?
    CREATEROLE | NOCREATEROLE    -- Create roles?
    INHERIT | NOINHERIT          -- Inherit rights from the parent roles? (Default INHERIT)
    REPLICATION                  -- Can initiate streaming replication and backups?
    VALID UNTIL '2027-01-01'     -- Konto läuft ab (optional)
    CONNECTION LIMIT 5;          -- gleichzeitige Verbindungen; -1 / leer = unbegrenzt

ALTER ROLE name WITH PASSWORD 'neu';
DROP ROLE name;    -- vorher: REASSIGN OWNED BY name TO postgres; DROP OWNED BY name;
```

### 3.3 Group Roles & Mitgliedschaft

```sql
CREATE ROLE grupo_clientes;                       -- Group Role
GRANT SELECT ON ticket TO grupo_clientes;         -- Rechte an die Gruppe
CREATE USER ana WITH PASSWORD 'abc';
GRANT grupo_clientes TO ana;                      -- ana wird Mitglied
REVOKE grupo_clientes FROM ana;                   -- Mitgliedschaft entfernen
```

- **`INHERIT`** (Default): Mitglied hat die Rechte der Gruppe **automatisch**.
- **`NOINHERIT`**: Rechte erst nach `SET ROLE gruppe;` aktiv.
- Hierarchien möglich: `GRANT analyst TO supervisor;` → supervisor hat alles von analyst + eigene Rechte.
- Group Roles sind **pro Server** (nicht pro DB) gespeichert → pgAdmin: Abschnitt **„Group Roles“ / „Login/Group Roles“**.

### 3.4 GRANT & REVOKE – Syntax

```sql
GRANT privilege_name
ON object_name
TO { user_name | PUBLIC | role_name }
[ WITH GRANT OPTION ];

REVOKE privilege_name
ON object_name
FROM { user_name | PUBLIC | role_name };
```

**Privilegien auf Tabellen** (wie in pgAdmin *Security/Privileges*):

| Privileg | Erlaubt |
|---|---|
| `SELECT` | lesen |
| `INSERT` | einfügen (auch spaltenweise) |
| `UPDATE` | ändern (auch spaltenweise) |
| `DELETE` | löschen |
| `TRUNCATE` | Tabelle leeren |
| `REFERENCES` | Fremdschlüssel auf diese Tabelle anlegen |
| `TRIGGER` | Trigger auf der Tabelle anlegen |
| `ALL [PRIVILEGES]` | alles oben |

Weitere Objekte: `EXECUTE` (Funktion), `USAGE` (Schema/Sequence), `CONNECT` (Database), `CREATE` (Schema/DB).

**Varianten:**

```sql
GRANT SELECT, INSERT ON person, car TO r;                 -- mehrere Rechte / Tabellen
GRANT UPDATE (brand) ON car TO manager;                   -- nur eine SPALTE
GRANT SELECT ON ALL TABLES IN SCHEMA public TO analyst;   -- alle Tabellen eines Schemas
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO administrator;
GRANT SELECT ON person TO PUBLIC;                         -- an alle Rollen
GRANT EXECUTE ON FUNCTION emp_stamp() TO r;
REVOKE ALL ON car FROM PUBLIC;
```

> **⚠ FALLE 1:** `ALL TABLES IN SCHEMA` gilt nur für **jetzt existierende** Tabellen. Für zukünftige: `ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO r;` (= pgAdmin-Tab *Default privileges*).
>
> **⚠ FALLE 2:** <u>`REVOKE` entfernt nur, was **direkt** vergeben wurde.</u> Hat der User das Recht über eine **Gruppe** oder über `PUBLIC`, bleibt es bestehen. Und `REVOKE` von etwas nie Vergebenem tut einfach **nichts** (kein Fehler) – siehe deine Exercise 2.
>
> **⚠ FALLE 3:** Rechte sind **additiv** (Vereinigung aller Rollen). Es gibt kein „DENY“.

### 3.5 WITH GRANT OPTION

- Erlaubt dem Empfänger (User oder Group Role), das erhaltene Recht **an andere weiterzugeben**.

```sql
GRANT SELECT ON car TO ana WITH GRANT OPTION;   -- ana darf SELECT weitergeben
-- als ana:
GRANT SELECT ON car TO ben;                     -- erlaubt

REVOKE GRANT OPTION FOR SELECT ON car FROM ana; -- nur Weitergaberecht entziehen
REVOKE SELECT ON car FROM ana CASCADE;          -- auch alles, was ana weitergab
```

> **⚠ FALLE:** Ohne `CASCADE` schlägt das `REVOKE` fehl, wenn der Empfänger das Recht schon weitergegeben hat (abhängige Rechte).

### 3.6 Rechte prüfen

```sql
SELECT has_table_privilege('newuser', 'person', 'INSERT');        -- true/false
SELECT has_column_privilege('newuser', 'car', 'brand', 'UPDATE');
SELECT current_user;
-- psql: \du  (Rollen)   \dp tabelle  (Rechte einer Tabelle)
```

Kürzel in `\dp`: `r`=SELECT, `a`=INSERT, `w`=UPDATE, `d`=DELETE, `D`=TRUNCATE, `x`=REFERENCES, `t`=TRIGGER, `*`=mit GRANT OPTION (z. B. `r*w*` in den Folien-Screenshots = SELECT+UPDATE mit Grant Option).

### 3.7 Zugriff testen (Folien 34–36)

**pgAdmin:**
1. Rechtsklick auf Server → **Disconnect Server**
2. Rechtsklick auf Server → **Properties…**
3. Feld **Username** auf die neue Rolle ändern → **OK**
4. Wieder **Connect** → jetzt arbeitest du mit deren Rechten

**SQL (schneller):**

```sql
SET ROLE auditor;          -- als auditor handeln (muss Mitglied/Superuser sein)
SELECT * FROM person;      -- ERROR: permission denied for table person
RESET ROLE;                -- zurück
```

### 3.8 Privilegien in pgAdmin (GUI-Wege)

| Aufgabe | Weg |
|---|---|
| Neuer User | Rechtsklick **Login/Group Roles → Create → Login/Group Role** · Tab *General*: Name · Tab *Definition*: Passwort, Ablaufdatum, Connection limit · Tab *Privileges*: Schalter (Can login? Superuser? Create DB? …) |
| Neue Group Role | Rechtsklick **Group Roles → New Group Role…** · Name im Tab *Properties* · Tab *Role privileges* |
| Rechte auf eine Tabelle | Tabelle → **Properties → Security/Privileges** → Grantee + Häkchen (+ „WITH GRANT OPTION“) |
| Schnell für viele Tabellen | Rechtsklick **Tables → Grant Wizard…** → Tabellen wählen → Tab *Privileges* → Rolle + Rechte |
| Für einzelne Spalte | Spalte → **Properties → Privileges** |
| Generell | Jedes Element (DB, Tabelle, Attribut) → *Properties* → Tab **Privileges** bzw. **Default privileges** |

> **⚠ FALLE:** <u>Nach Auswahl der Rechte immer **„Add / Change“** klicken</u>, sonst werden sie nicht gespeichert.

---

## 4. Prüfungsmuster – aus deinem Lab 7 (DB: `person`, `car`, `accident`, `involvedIn`)

**Muster A – Read-only-Rolle für bestimmte Tabellen**

```sql
CREATE USER auditor WITH PASSWORD 'abc';
CREATE ROLE audit_role;
GRANT SELECT ON involvedIn, accident TO audit_role;
GRANT audit_role TO auditor;
-- Test als auditor: involvedIn ✔, accident ✔, person ✘, car ✘
```

**Muster B – Einzelrechte + Spaltenrecht + Prüfen**

```sql
CREATE USER newuser WITH PASSWORD 'abc';
GRANT INSERT ON person TO newuser;
GRANT UPDATE (brand) ON car TO newuser;
REVOKE DELETE ON ALL TABLES IN SCHEMA public FROM newuser;
SELECT has_table_privilege('newuser','person','INSERT');        -- true
SELECT has_table_privilege('newuser','person','DELETE');        -- false
SELECT has_column_privilege('newuser','car','brand','UPDATE');  -- true
```

**Muster C – Rollenhierarchie**

```sql
CREATE ROLE analyst;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO analyst;
CREATE ROLE supervisor INHERIT;
GRANT analyst TO supervisor;                         -- erbt SELECT
GRANT INSERT, UPDATE, DELETE ON car TO supervisor;   -- + eigene Rechte
CREATE USER supervisor_user WITH PASSWORD 'abc';
GRANT supervisor TO supervisor_user;
```

**Muster D – Abteilungsrollen**

```sql
CREATE ROLE secretary;  CREATE ROLE manager;  CREATE ROLE administrator;
GRANT SELECT ON person TO secretary;
GRANT UPDATE (brand) ON car TO manager;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO administrator;
CREATE USER user_secretary WITH PASSWORD 'abc';  GRANT secretary     TO user_secretary;
CREATE USER user_manager   WITH PASSWORD 'abc';  GRANT manager       TO user_manager;
CREATE USER user_admin     WITH PASSWORD 'abc';  GRANT administrator TO user_admin;
-- user_manager: UPDATE car SET brand='Seat' ✔ · SET color='red' ✘
```

> **⚠ FALLE (Muster D):** `UPDATE car SET brand='Seat' WHERE id = 3` braucht zusätzlich **`SELECT` auf `id`**, weil die WHERE-Bedingung liest. Ohne WHERE geht es mit nur `UPDATE (brand)`.

---

## 5. Übungsaufgaben (mit Lösungen)

**Ü1.** Erstelle eine Gruppe `insurance` mit Lese-Recht auf `accident` und `involvedIn` und Einfüge-Recht auf `accident`. User `maria` (Passwort `m1`, max. 2 Verbindungen) soll Mitglied werden und `SELECT` auf `accident` weitergeben dürfen.

<details><summary>Lösung</summary>

```sql
CREATE ROLE insurance;
GRANT SELECT ON accident, involvedIn TO insurance;
GRANT INSERT ON accident TO insurance;
CREATE USER maria WITH PASSWORD 'm1' CONNECTION LIMIT 2;
GRANT insurance TO maria;
GRANT SELECT ON accident TO maria WITH GRANT OPTION;  -- direkt an maria
```
</details>

**Ü2.** Entziehe `maria` jedes Weitergaberecht und alle davon abhängigen Rechte, aber nicht die Mitgliedschaft.

<details><summary>Lösung</summary>

```sql
REVOKE GRANT OPTION FOR SELECT ON accident FROM maria CASCADE;
```
</details>

**Ü3.** Trigger: Ein Auto darf beim Einfügen/Ändern kein Baujahr (`year`) in der Zukunft haben; außerdem soll `brand` immer in Großbuchstaben gespeichert werden.

<details><summary>Lösung</summary>

```sql
CREATE OR REPLACE FUNCTION f_car_check() RETURNS trigger AS $$
BEGIN
    IF NEW.year > extract(year FROM now()) THEN
        RAISE EXCEPTION 'Year % is in the future', NEW.year;
    END IF;
    NEW.brand := upper(NEW.brand);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_car_check BEFORE INSERT OR UPDATE ON car
FOR EACH ROW EXECUTE PROCEDURE f_car_check();
```
</details>

**Ü4.** Trigger: Wird eine Person gelöscht, sollen ihre Einträge in `involvedIn` vorher gelöscht werden (Spalte `nid`).

<details><summary>Lösung</summary>

```sql
CREATE OR REPLACE FUNCTION f_del_person() RETURNS trigger AS $$
BEGIN
    DELETE FROM involvedIn WHERE nid = OLD.nid;
    RETURN OLD;                      -- bei DELETE: OLD!
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_del_person BEFORE DELETE ON person
FOR EACH ROW EXECUTE PROCEDURE f_del_person();
```
</details>

**Ü5.** Abgeleitetes Attribut: `person.num_cars` soll immer die Anzahl der Autos der Person enthalten (`car.owner_nid`).

<details><summary>Lösung</summary>

```sql
CREATE OR REPLACE FUNCTION f_num_cars() RETURNS trigger AS $$
BEGIN
    IF TG_OP IN ('INSERT','UPDATE') THEN
        UPDATE person SET num_cars = num_cars + 1 WHERE nid = NEW.owner_nid;
    END IF;
    IF TG_OP IN ('DELETE','UPDATE') THEN
        UPDATE person SET num_cars = num_cars - 1 WHERE nid = OLD.owner_nid;
    END IF;
    RETURN NULL;                     -- AFTER: Rückgabe egal
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_num_cars AFTER INSERT OR UPDATE OR DELETE ON car
FOR EACH ROW EXECUTE PROCEDURE f_num_cars();
```
</details>

**Ü6 (Theorie, kurz).**
a) Warum Trigger statt CHECK? → CHECK sieht nur die **eigene Zeile**; Trigger können **andere Tabellen** lesen/ändern, abgeleitete Werte setzen, protokollieren.
b) Unterschied `RETURN NULL` in BEFORE vs. AFTER? → BEFORE: Zeile wird **nicht** geschrieben. AFTER: **kein Effekt**.
c) Unterschied User/Role? → User = Role mit `LOGIN`; Group Role ohne Login bündelt Rechte.
d) Was bewirkt `WITH GRANT OPTION`? → Empfänger darf das Recht weitergeben.
e) Kann man einen Trigger direkt aufrufen? → **Nein**, nur durch Ereignis.

---

## 6. Cheat-Sheet (Spickzettel)

```sql
-- ===== PL/pgSQL =====
CREATE OR REPLACE FUNCTION f(p int) RETURNS int AS $$
DECLARE  x int := 0;  r tab%ROWTYPE;  c tab.col%TYPE;  rec RECORD;
BEGIN
  SELECT * INTO r FROM tab WHERE id = p;
  IF NOT FOUND THEN RAISE EXCEPTION 'id % not found', p; END IF;
  FOR rec IN SELECT * FROM tab LOOP  x := x + 1;  END LOOP;
  RAISE NOTICE 'x = %', x;
  RETURN x;
END; $$ LANGUAGE plpgsql;

-- ===== TRIGGER =====
CREATE OR REPLACE FUNCTION tf() RETURNS trigger AS $$
BEGIN
  -- NEW (INSERT/UPDATE), OLD (UPDATE/DELETE), TG_OP, TG_WHEN, TG_RELNAME
  IF TG_OP = 'DELETE' THEN RETURN OLD; END IF;
  RETURN NEW;                     -- BEFORE: NULL = Zeile überspringen
END; $$ LANGUAGE plpgsql;
CREATE TRIGGER t {BEFORE|AFTER} INSERT OR UPDATE OR DELETE ON tab
  FOR EACH {ROW|STATEMENT} EXECUTE PROCEDURE tf();
DROP TRIGGER t ON tab;

-- ===== USERS / ROLES =====
CREATE USER u WITH PASSWORD 'pw' [VALID UNTIL '…'] [CONNECTION LIMIT n];
CREATE ROLE g [INHERIT|NOINHERIT] [CREATEDB] [CREATEROLE] [SUPERUSER] [LOGIN];
GRANT g TO u;                REVOKE g FROM u;
SET ROLE u;   RESET ROLE;

-- ===== PRIVILEGES =====
GRANT SELECT, INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER | ALL
  ON tab | ALL TABLES IN SCHEMA public
  TO u | g | PUBLIC [WITH GRANT OPTION];
GRANT UPDATE (col) ON tab TO u;
REVOKE [GRANT OPTION FOR] priv ON tab FROM u [CASCADE];
SELECT has_table_privilege('u','tab','SELECT');
SELECT has_column_privilege('u','tab','col','UPDATE');
```

**Checkliste vor Abgabe:**
- [ ] Trigger-Funktion: `RETURNS trigger` + `LANGUAGE plpgsql`?
- [ ] Richtiges `RETURN` (NEW / OLD / NULL)?
- [ ] `FOR EACH ROW`, wenn `NEW`/`OLD` benutzt wird?
- [ ] Erst Funktion, dann Trigger?
- [ ] Strings mit geraden `'…'`, `END IF;` / `END LOOP;` / `END;` mit Semikolon?
- [ ] User = `CREATE USER … PASSWORD`, Gruppe = `CREATE ROLE`, verbunden mit `GRANT gruppe TO user`?
- [ ] `TO` bei GRANT, `FROM` bei REVOKE?
- [ ] Spaltenrecht: `UPDATE (spalte)` vor `ON`?
