![PN monogram with two paths converging at a blue node](assets/identity/header.svg)

# Pietro Nozella

**Software Engineer · São Paulo, Brazil**

I build web applications and automation tools with TypeScript and Python. My focus is what happens when things go wrong: two people editing the same record, an API that returns half the data, a search that fails silently.

[Portfolio](https://meu-case.vercel.app/) · [Email](mailto:nozellasoneto@gmail.com)

<p>
  <img src="assets/stack/typescript.svg" alt="TypeScript" height="28">
  <img src="assets/stack/python.svg" alt="Python" height="28">
  <img src="assets/stack/react.svg" alt="React" height="28">
  <img src="assets/stack/nextdotjs.svg" alt="Next.js" height="28">
  <img src="assets/stack/django.svg" alt="Django" height="28">
  <img src="assets/stack/postgresql.svg" alt="PostgreSQL" height="28">
  <img src="assets/stack/supabase.svg" alt="Supabase" height="28">
  <img src="assets/stack/docker.svg" alt="Docker" height="28">
</p>

## Selected work

### [SIGEE](https://github.com/PietroNozella/SIGEE) · School equipment management

Helps schools track equipment, reservations, and returns. When two teachers request the last available items at once, the reservation service locks the equipment type in PostgreSQL, so the same item is never booked twice.

**My part:** built with a teammate. I implemented the emergency closure workflow and wrote the test that runs both requests in parallel.

`Django` `PostgreSQL` · [Row lock](https://github.com/PietroNozella/SIGEE/blob/416306c79f18a717572d01d2d93081b08885dc04/reservas/services.py#L316) · [Concurrency test](https://github.com/PietroNozella/SIGEE/blob/416306c79f18a717572d01d2d93081b08885dc04/reservas/test_concorrencia.py#L69-L135) · [Workflow docs](https://github.com/PietroNozella/SIGEE/blob/416306c79f18a717572d01d2d93081b08885dc04/docs/tecnica/fluxo-reservas-uso-historico.md)

### [Afero](https://github.com/PietroNozella/auto-licita) · Public procurement monitoring

Checks Brazil’s public procurement portal every day for new opportunities. Each run is marked complete, incomplete, or failed, so an empty result is never confused with a broken search.

`Next.js` `Supabase` · [Monitoring logic](https://github.com/PietroNozella/auto-licita/blob/233e345bc1d697fb4d5abf1f0177da70db044a15/src/app/api/cron/verificar/route.ts#L45-L84) · [Deduplication rule](https://github.com/PietroNozella/auto-licita/blob/233e345bc1d697fb4d5abf1f0177da70db044a15/supabase/migrations/003_resultados_por_monitor.sql)

### [ENEM Treino](https://github.com/PietroNozella/apostila-enem) · Practice for Brazil’s national exam

Students practice by subject or take a timed mock exam. A Python pipeline extracts questions from the official PDFs and validates the resulting bank of 1,286 unique questions.

`Python` `Next.js` · [Try it, no login](https://enem-treino.vercel.app) · [Validation report](https://github.com/PietroNozella/apostila-enem/blob/3b6de33923008fd0605ff637c2dc8cc469a2807e/data/prova_check.txt)

## More projects

- **[This Moon](https://github.com/PietroNozella/this-moon)** · English practice with AI-generated examples and [spaced review](https://github.com/PietroNozella/this-moon/blob/b7c98fc631cfbeabf147227ccdeff79baa423429/src/server/actions/learning.ts#L6-L19) based on how hard each phrase felt.
- **[FallSense](https://github.com/PietroNozella/pulseira-sensorial-iot-tcc)** · Capstone by a team of four: a fall-detection wristband, a Flutter app, and a FastAPI backend. I worked mainly on the backend and the app.
- **[ThinDesk](https://github.com/PietroNozella/thindesk-chamados)** · A Spring Boot class project I extended to keep unsaved text when two people edit the same support ticket.

<details>
<summary>Labs and certificates</summary>

**Labs:** [Private cloud with Terraform and Proxmox](https://github.com/PietroNozella/mini-AWS) · [Docker Compose](https://github.com/PietroNozella/docker-environments) · [Web session security](https://github.com/PietroNozella/web-seguranca-estudo)

**Claude Academy, December 2026:** [Claude Code 101](https://academy.claude.com/verify/fcfcd545080492a9e1b83c09501b7625) · [AI Fluency for Educators](https://academy.claude.com/verify/148d27e30c36a09ba71d420d19997865)

</details>
