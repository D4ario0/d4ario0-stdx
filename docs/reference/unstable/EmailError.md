# EmailError (/d4ario0-stdx/docs/reference/unstable/EmailError)

<Callout type="warn" title="Unstable">
Not covered by semver: any release may change or remove this module.
</Callout>

The errors of the email modules, each a tagged class with an `Email.` tag:

- `InvalidEmailAddressError`: an address that `EmailAddress.parse` rejected.
- `InvalidEmailMessageError`: a message that `EmailMessage.parse` rejected (no recipient, no body,
  a line break in the subject or a header, an inline attachment without a `contentId`, ...).
- `EmailRejectedError`: the provider refused the message and will refuse it again. Do not retry.
- `EmailRateLimitedError`: the provider is throttling. Retry after `retryAfter` when present.
- `EmailUnavailableError`: the provider failed in a way that may pass. Retry with backoff.

Adapters throw the last three; `isTransientEmailError` picks the ones worth retrying.

## Import [#import]

```ts
import { EmailError } from "@d4ario0/stdx/Unstable";
```

## Example [#example]

```ts twoslash
import type { SendEmail } from "@cloudflare/workers-types";
import { Schedule } from "@d4ario0/stdx";
import { EmailClient, isTransientEmailError } from "@d4ario0/stdx/Unstable";
import { EmailAdapterWorkers } from "@d4ario0/stdx/Unstable/Runtime/Cloudflare";

declare const env: { EMAIL: SendEmail };

const mail = EmailClient.make("Mail", EmailAdapterWorkers(env.EMAIL), { from: "hi@example.com" });
// Retry rate limits and outages three times; a rejected or invalid message fails at once.
const policy = Schedule.whileError(Schedule.exponential(500, { retries: 3 }), isTransientEmailError);
const sent = await Schedule.retry(policy, () =>
  mail.send({
    to: "ada@example.com",
    subject: "Hi",
    text: "Hello",
  }),
);
```

## Functions [#functions]

### `isTransientEmailError` [#istransientemailerror]

```ts
function isTransientEmailError(error: unknown): error is EmailRateLimitedError | EmailUnavailableError
```

`true` for the errors a retry may fix: `EmailRateLimitedError` and `EmailUnavailableError`.

## Classes [#classes]

### `InvalidEmailAddressError` [#invalidemailaddresserror]

```ts
class InvalidEmailAddressError extends TaggedError("Email.InvalidEmailAddressError")<{
  input: string;
  message: string;
}>
new (props: { input: string; message: string; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Email.InvalidEmailAddressError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `input` | `string` |  |

An address that is not a plain `local@domain`, optionally with a display name.

### `InvalidEmailMessageError` [#invalidemailmessageerror]

```ts
class InvalidEmailMessageError extends TaggedError("Email.InvalidEmailMessageError")<{
  field: string;
  message: string;
}>
new (props: { field: string; message: string; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Email.InvalidEmailMessageError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `field` | `string` |  |

A message that cannot be sent as given. `field` names the offending input, such as `subject`,
`headers.X-Id` or `attachments[0]`.

### `EmailRejectedError` [#emailrejectederror]

```ts
class EmailRejectedError extends TaggedError("Email.EmailRejectedError")<{
  message: string;
  code?: string;
  cause?: unknown;
}>
new (props: { message: string; code?: string; cause?: unknown; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Email.EmailRejectedError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `code?` | `string \| undefined` |  |
| `code?` | `string \| undefined` |  |
| `cause?` | `unknown` |  |

The provider refused the message, and sending it again would fail the same way: sender not
verified, recipient suppressed, content too large. `code` is the provider's own code.

### `EmailRateLimitedError` [#emailratelimitederror]

```ts
class EmailRateLimitedError extends TaggedError("Email.EmailRateLimitedError")<{
  message: string;
  code?: string;
  retryAfter?: number;
  cause?: unknown;
}>
new (props: { message: string; code?: string; retryAfter?: number; cause?: unknown; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Email.EmailRateLimitedError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `code?` | `string \| undefined` |  |
| `retryAfter?` | `number \| undefined` |  |
| `code?` | `string \| undefined` |  |
| `retryAfter?` | `number \| undefined` |  |
| `cause?` | `unknown` |  |

The provider is throttling the sender. `retryAfter` is in milliseconds when the provider says.

### `EmailUnavailableError` [#emailunavailableerror]

```ts
class EmailUnavailableError extends TaggedError("Email.EmailUnavailableError")<{
  message: string;
  code?: string;
  cause?: unknown;
}>
new (props: { message: string; code?: string; cause?: unknown; })
```

| Member | Type | Description |
| --- | --- | --- |
| `_tag` | `"Email.EmailUnavailableError"` | The discriminant for `match`. |
| `message` | `string` | A description of the failure. |
| `code?` | `string \| undefined` |  |
| `code?` | `string \| undefined` |  |
| `cause?` | `unknown` |  |

The provider failed in a way that may pass: an internal error, setup still in progress, a dropped
connection.

## Types [#types]

### `EmailSendError` [#emailsenderror]

```ts
type EmailSendError = EmailRejectedError | EmailRateLimitedError | EmailUnavailableError;
```

| Member | Type | Description |
| --- | --- | --- |
| `code?` | `string \| undefined` |  |

Errors an adapter throws to classify a failed send. Anything else it throws reaches the caller
as a plain `Error`.