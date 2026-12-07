## 3.11.4

### Patch Changes

- a07ccd8: update ws dependency

## 3.11.3

### Patch Changes

- d64d836: Update dependencies

## 3.11.2

b78a519: upgrade joi to 18.3.2

### Patch Changes

- c5ae5aa: Bump joi to 18.3.2 to fix high-severity advisory GHSA-4528-x5fx-h6hg

## 3.11.1

### Patch Changes

- 8711002: updating dependencies

## 3.11.0

### Minor Changes

- 3121b88: Add dead-letter queue action helpers to the `sqsClient`: `getDeadLetterSourceQueues` and
  `isDeadLetterQueue` (both resolved authoritatively via `ListDeadLetterSourceQueues`, no naming
  convention), and `applyDlqActions` to delete or reapply (redrive to the resolved source queue)
  individual DLQ messages matched by MessageId.

## 3.10.0

### Minor Changes

- bcee4f9: Adding new pig sequencing value

## 3.9.2

### Patch Changes

- 21d1ea3: trigger new release with new token

## 3.9.1

### Patch Changes

- cf71c08: trigger release

## 3.9.0

### Minor Changes

- add7cc9: Add `useDevelopmentEmulator` option to `createServiceBusClient`, so consuming services can connect to a local Azure Service Bus Emulator for development instead of a real namespace. When `true`, `;UseDevelopmentEmulator=true;` is appended to the connection string; existing callers are unaffected.

## 3.8.6

### Patch Changes

- 6b3cfc5: Adding sonarjs plugin and rule for no-commented-code
- 0733b28: Adding sonarjs recommended rules and acted upon them

## 3.8.5

### Patch Changes

- 8ee4439: Pin https-proxy-agent to 7.0.6 (CommonJS) to restore Jest compatibility in consuming services

## 3.8.4

### Patch Changes

- 6c5d35e: Updated ws to 8.21.1 to resolve SNYK-JS-WS-17988732

## 3.8.3

### Patch Changes

- 50a919d: Updated dependencies

## 3.8.2

### Patch Changes

- e41eb0f: trigger release

## 3.8.1

### Patch Changes

- 4bd638f: trigger release

## 3.8.0

### Minor Changes

- d9a83bf: updated .npmrc with defra node security standards

## 3.7.4

### Patch Changes

- 3404a0d: fixed constant name formatting

## 3.7.3

### Patch Changes

- b178e9a: Poultry constants used both in public-user-ui and backoffice-ui

## 3.7.2

### Patch Changes

- 1db3b40: Updated constants for poultry

## 3.7.1

### Patch Changes

- 8a8a3f5: Changing the poultry pricing

## 3.7.0

### Minor Changes

- e287add: get scheme

## 3.6.6

### Patch Changes

- b6f52de: stopped polling sqs messages after 3 attempts

## 3.6.5

### Patch Changes

- 37ba526: poll for messages when peeking sqs messages
- 37ba526: export sqs client

## 3.6.4

### Patch Changes

- 5cb6317: Setting up the structure needed for poultry prices

## 3.6.3

### Patch Changes

- 3e8f23a: Adding constants for poultry scheme

## 3.6.2

### Patch Changes

- 5725ab1: Adding poultry types

## 3.6.1

### Patch Changes

- 30fccb5: export sqs client

## 3.6.0

### Minor Changes

- ff6838b: added sqs client to peak messages

## 3.5.5

### Patch Changes

- c447e01: Updating aws packages due to dependency vulnerability
- 51e4776: Updating dependencies due to minimatch vulnerability

## 3.5.4

### Patch Changes

- ec6abe6: Bumpagain

## 3.5.3

### Patch Changes

- 5a283b1: Bump again

## 3.5.2

### Patch Changes

- 05f4b4e: Bump version after token expiry issue

## 3.5.1

### Patch Changes

- ad7910e: Update dependencies

## 3.5.0

### Minor Changes

- 6ec552c: add uplifted payment rates

## 3.4.2

### Patch Changes

- 43a3363: Log raw error object when error processing message

## 3.4.1

### Patch Changes

- a34993f: return messages and receiver from receiveSessionMessages

## 3.4.0

### Minor Changes

- 9768b77: added subscribe topic and receive messages on service bus client

## 3.3.5

### Patch Changes

- a6f82d9: normalise status id

## 3.3.4

### Patch Changes

- d186847: ignore proxy local

## 3.3.3

### Patch Changes

- ce8aa5f: validate event after creating message

## 3.3.2

### Patch Changes

- 0ea96a2: fix fcp-messaging import suffix

## 3.3.1

### Patch Changes

- 623d046: fix exports for fcp-messaging

## 3.3.0

### Minor Changes

- 50301dd: fcp messaging client

## 3.2.0

### Minor Changes

- 4b56b87: Add support for message attributes via SNS/SQS

## 3.1.1

### Patch Changes

- 1fcdc79: Export new functions

## 3.1.0

### Minor Changes

- 89b92a1: Add SNS and SQS functionality

## 3.0.0

### Major Changes

- 0b37f0a: CDP constants and price helper.

  Removed some FCP specific constants - CLAIM_STATUS and sessionKeys no longer required

## 2.6.8

### Patch Changes

- bf7443d: Add new constants needed for CDP migration

## 2.6.7

### Patch Changes

- d8f9ae5: Update the husky hooks so they won't restrict github actions bot from updating main branch

## 2.6.6

### Patch Changes

- 1c2f062: Moving session entry names to common library

## 2.6.4

### Patch Changes

- bafeac4: Demo for showing versioning

## 2.6.3

### Patch Changes

- d8f7764: Example change to demo the versioning

## 2.6.2

### Patch Changes

- c9b29bd: Add a new script command to package.json to create a new changeset version

## 2.6.1

### Patch Changes

- 42af4ad: docs: Update automated versioning docs
