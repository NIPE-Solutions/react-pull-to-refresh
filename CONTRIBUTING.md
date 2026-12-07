# Contributing

Thanks for helping make pull-to-refresh boringly reliable.

1. Use Node.js 24.15+ (24.x) or 26.x and install with `npm ci`. For
   `engine-strict` installs, use Node.js 24 as described in the
   [setup instructions](README.md#working-on-the-package).
2. Create a focused branch.
3. Add a failing behavior test before changing mechanics.
4. Run `npm run check` and `npm run test:e2e`.
5. Distinguish automated browser results from physical-device and human
   assistive-technology validation.

Do not combine application data behavior with gesture mechanics. New public
configuration needs a demonstrated composition use case.
