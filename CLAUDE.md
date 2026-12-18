# CLAUDE.md – sito teknoplan.it

Istruzioni per Claude Code e per chi lavora su questo repository. Rispondere e commentare in **italiano**.

## Progetto
Sito web aziendale di **Teknoplan** (teknoplan.it), realizzato con il webmaster.
Tutti gli account, il repository, il database e il sito sono di Teknoplan.

## Stack
- **Next.js** (App Router) + **TypeScript**
- **Tailwind CSS** + **shadcn/ui** (componenti in `components/ui`)
- **Supabase** per database Postgres, autenticazione e file (`@supabase/ssr`, client in `lib/supabase/`)
- **Vercel** per l'hosting (team `teknoplan-it`, piano Hobby)
- Base di partenza: esempio ufficiale `vercel/next.js/examples/with-supabase`

## Servizi collegati
- GitHub: `teknoplanIT/teknoplan-sito` (**pubblico**), branch principale `main`
- Supabase: organizzazione Teknoplan, progetto `teknoplan-sito`, regione Francoforte (eu-central-1),
  URL `https://ggbctsuiwnbekcrvfvmw.supabase.co`
- Vercel: progetto `teknoplan-sito`, indirizzo provvisorio `https://teknoplan-sito.vercel.app`

## Regole di sicurezza (repository pubblico)
- **Mai** password, token o chiavi segrete nel codice, nei commit, nei README o nei messaggi di commit.
- La chiave segreta di Supabase (`service_role` / `sb_secret_...`) non va **mai** nel codice né in variabili `NEXT_PUBLIC_*`.
- Le variabili locali stanno in `.env.local` (escluso da `.gitignore`). In Vercel le inserisce il proprietario dell'account.
- Ogni nuova tabella Supabase deve avere **RLS attiva** e policy esplicite. L'accesso API automatico alle nuove tabelle è disattivato: concedere i permessi solo dove serve.
- Prima di ogni commit controllare che non ci siano segreti (es. `git diff --cached | grep -nE "sb_secret|service_role|eyJ"`).

## Variabili d'ambiente
```
NEXT_PUBLIC_SUPABASE_URL=https://ggbctsuiwnbekcrvfvmw.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<chiave publishable da Supabase → Connect / API Keys>
```
Copiare `.env.example` in `.env.local` e compilare.

## Comandi
- `npm install` – installa le dipendenze
- `npm run dev` – sviluppo locale su http://localhost:3000
- `npm run build` – build di produzione (eseguirla prima di aprire una pull request)
- `npm run lint` – controllo del codice

## Flusso di lavoro e deploy
- Ogni push su `main` viene pubblicato **in produzione** da Vercel.
- Lavorare su **branch separati** (es. `feature/home`, `fix/menu`) e unire su `main` con **pull request**.
- Ogni branch su GitHub genera un'anteprima Vercel da controllare prima del merge.
- Modifiche al database: tramite migrazioni SQL versionate in `supabase/migrations/` (quando verranno introdotte), non a mano in produzione.

## Convenzioni
- Componenti React in PascalCase; file di pagina secondo le convenzioni App Router (`app/<percorso>/page.tsx`).
- Testi del sito in italiano; contenuti aziendali e testi legali (privacy, cookie, dati societari) vanno approvati da Teknoplan.
- Immagini: usare `next/image` con dimensioni esplicite e formati leggeri, per restare nei limiti del piano Hobby di Vercel.
