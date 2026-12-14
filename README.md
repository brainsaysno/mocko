<h1 align="center">
  <img width="300" alt="Mocko" src="https://github.com/user-attachments/assets/64f3d36d-ef2e-46a8-9efd-38072c25a6cf">
</h1>

Mocko is a pre-agentic coding tool for generating and reusing test data.

I built it because I was tired of filling out the same forms while developing web apps. What started as a data generator (inspired by faker.js) grew into a web app for saving templates and a browser extension that fills forms with them.

https://github.com/user-attachments/assets/d8333e11-ca65-4b62-b3d1-477aa3d63b66

## Features

- **Template editor.** Save a fixed set of values or define the structure of the data you want to generate.
- **AI generation.** Turn a prompt into structured JSON or prose, like a customer complaint.
- **Form detection.** Choose **From Inputs** to turn the fields on a page into a template.
- **Browser autofill.** Fill forms in Chrome or Firefox without leaving the page you're testing.
- **Runtime variables.** Use `{{placeholders}}` for values you want to enter each time you run a template.
- **Live sync.** Changes you make in the web app show up in the extension automatically.
- **Export.** Preview the result, copy it to the clipboard, or send it by email.

<details>
<summary>Example: Same customer, new email</summary>

The second time you test a signup form, the email address is already taken. Save this as a **Fixed** template called `Signup`:

```json
{
  "name": "Ana Silva",
  "email": "ana+{{run}}@example.com",
  "city": "Montevideo"
}
```

On the signup page, open Mocko with `Cmd+Shift+M` on Mac or `Ctrl+Shift+M` elsewhere. Choose the fill button on `Signup` and enter `42` for `run`. You get `ana+42@example.com`. Next time, change just the number.

Mocko matches each key to a field's `id` or `name`.

</details>

## Screenshots

<p align="center">
  <a href="https://github.com/user-attachments/assets/7b7d2a76-3d72-4c3e-b2e1-6d2d1c185c05"><img width="49%" alt="Mocko home screen" src="assets/screenshots/home.png"></a>
  <a href="https://github.com/user-attachments/assets/e4efdef3-dbc0-41ae-9ecb-6804b74316fb"><img width="49%" alt="Mocko's robot introducing the dashboard" src="assets/screenshots/onboarding.png"></a>
</p>
<p align="center">
  <a href="https://github.com/user-attachments/assets/8d338238-8ba4-4f86-9857-e9b321821224"><img width="49%" alt="Saved templates for signups, orders and support tickets" src="assets/screenshots/templates.png"></a>
  <a href="https://github.com/user-attachments/assets/e2c2a249-f3e5-4d5c-a588-7dcccf22a7cf"><img width="49%" alt="Creating a template with a prompt and a JSON structure" src="assets/screenshots/editor.png"></a>
</p>
<p align="center">
  <a href="https://github.com/user-attachments/assets/221ce62f-e055-49a8-b873-f94f85fd0283"><img width="49%" alt="Entering a complaint reason, refund amount and tone before generating a support ticket" src="assets/screenshots/variables.png"></a>
  <a href="https://github.com/user-attachments/assets/9dd4cd76-c0ce-44ad-9ff2-9c92a45535b0"><img width="49%" alt="Preview, copy and email controls on a saved template" src="assets/screenshots/export.png"></a>
</p>
<p align="center">
  <img width="49%" alt="Dragging a template to reorder the dashboard" src="https://github.com/user-attachments/assets/174878ed-2723-49e6-b9df-025365497681">
  <a href="https://github.com/user-attachments/assets/ddedddf4-2582-494e-98d8-ade2e7f51b90"><img width="49%" alt="Dashboard with the developer tools launcher in the lower right" src="assets/screenshots/devtools.png"></a>
</p>

## Running locally

Fixed templates work without an API key. Map `local.mocko.nrusso.dev` to `127.0.0.1` in your hosts file, then run these commands from the repo root with pnpm 9:

```sh
pnpm install
export VITE_API_BASE_URL=http://localhost:8080/v1
pnpm --filter extension build
pnpm --filter frontend exec vite
```

In Chrome, enable developer mode and **Load unpacked** from `dist/apps/extension/`, or follow the [Firefox instructions](apps/extension/README.md#loading-in-firefox). Open the [local dashboard](https://local.mocko.nrusso.dev:4200/mockos). Vite uses mkcert for HTTPS.

<details>
<summary>Optional: AI generation and email</summary>

The Go API logs environment variables on startup. Use an isolated environment with disposable credentials. Set `OPENAI_API_KEY` and, for email, the [SMTP settings](apps/backend/.env.example). With Go 1.22 or later, run:

```sh
APP_ENV=development PORT=8080 go run ./apps/backend
```

</details>
