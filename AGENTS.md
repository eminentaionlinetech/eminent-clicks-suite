<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

## Architecture decisions
- PayChaser scheduled reminders run as a TanStack server route (`/api/public/jobs/process-invoice-reminders`) invoked by a managed HTTP schedule — never a Supabase Edge Function or hand-authored pg_cron HTTP job; the generated `authenticateCronRequest` helper owns caller auth. The dispatcher engine lives in `src/server/reminders-engine.ts` and is shared with the authenticated manual "Check Invoices Now" server function, whose client-callable RPC wrapper belongs in a `*.functions.ts` module outside `src/server/`.
- PayChaser sends provider requests only from server-side code, using linked Lovable connector gateways where available and server-only secrets otherwise; channels missing required configuration remain `not_configured` and are never reported as delivered.
