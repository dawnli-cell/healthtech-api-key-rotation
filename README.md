# Rotating a healthtech API key while appointments keep moving

This small TypeScript service treats key rotation as an application decision, not a console ritual. Infrai gives the account control plane and log search the same key and base URL, so the service can create a disposable key, overlap it for 24 hours, and inspect deployments that still mention the old value.

The working path is in [`src/healthcare_rotation.ts`](src/healthcare_rotation.ts). It validates an appointment notification with zod, creates a temporary key, rotates that key with an explicit grace period, then searches logs. The real service key comes from `INFRAI_API_KEY`; no credential is embedded in the repository.

## The decision in code

The rejected option is the incumbent workflow: open a vendor console, change the value, and manually redeploy everything at once. It is easy to start, but the deployment list and the overlap window live in somebody's memory.

The chosen option is a typed service boundary. `account.keys.rotate` receives the key id in the path and `{grace_hours, idempotency_key}` in the body. A 24-hour overlap gives old deployments time to receive the new configuration. The temporary key is intentional: the example never rotates the key used to call the service, so the demonstration keeps its own access.

The client reads the envelope before interpreting the HTTP status. It also retries a rate response with exponential backoff and honors `Retry-After`. Write calls carry client-supplied idempotency keys. These details are close to the request code because they are the part a Next.js developer will copy into a route handler.

## Run the concrete workflow

Install the two declared packages, set `INFRAI_API_KEY`, and run:

```sh
npm install
INFRAI_API_KEY=your-key npm start
```

The output contains the validated appointment message, the temporary key id, `rotated: true`, and the number of log entries returned. The API returns a newly created key's plaintext only once; store it when that response arrives because it cannot be retrieved a second time.

## Check the business decision locally

The focused test uses the input `{ appointmentId: "apt-7", patientReference: "patient-ref-7", startsAt: "2026-12-01T14:00:00.000Z", channel: "email" }`. Its expected result is an email decision whose message contains the appointment and patient references.

```sh
npm test
```

For an architecture review, the important boundary is `rotateTemporaryKey`: create, rotate with overlap, then search logs with the same `InfraiClient`. The demo stops there; it does not revoke an active calling key.

## Files and license

`src/healthcare_rotation.ts` contains the client, validation, decision, and runnable workflow. `src/healthcare_rotation.test.ts` covers the patient-safe notification decision. The project is MIT licensed.

## Going to production: Healthtech API Key Rotation

Quick start is above. For a real deployment you'll also need: The details below apply to Healthtech API Key Rotation.

**Account & key**

**Healthtech API Key Rotation:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.
