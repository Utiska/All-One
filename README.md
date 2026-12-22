# All One

An interactive collective-awakening project exploring human connection through a shared globe of lights, personal reflection, practices, and community participation.

Live project: https://one-light-collective-awakening.utis.chatgpt.site

This is a source snapshot for independent development. It is not connected to the production database or hosting project. No live member or visitor records are included.

## Development

Requires Node.js 22.13+ and npm. From the repository root, run `npm ci` and then `npm run dev`. See [DEVELOPMENT.md](DEVELOPMENT.md) for the original framework setup, local D1 migrations and authentication configuration. The app uses Vinext, React and Cloudflare Workers/D1. An independent deployment requires its own hosting, authentication and database; the export intentionally omits the original hosting project ID. Configure your own founder light identifier in `lib/visitor-log.mjs` to enable privileged visitor-log access. Do not connect a fork to production resources.

## Tests

Run `node --test tests/*.test.mjs`.

## Contributions and licensing

This public source snapshot does not yet have a project-wide open-source license. Contact the project owner about reuse and contributions. Existing third-party notices remain in their original locations.
