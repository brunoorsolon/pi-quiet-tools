# Publishing Pi Quiet Tools to npm

## 1. Confirm npm login

```bash
npm login
```

```bash
npm whoami
```

Expected username:

```text
brunoorsolon
```

## 2. Confirm package name

`package.json` currently uses:

```json
"name": "pi-quiet-tools"
```

If your npm username differs, change the scope before publishing.

## 3. Inspect package contents

```bash
npm pack --dry-run
```

Make sure it includes only:

```text
src/
prompts/
README.md
LICENSE
package.json
```

## 4. Publish first version

```bash
npm publish --access public
```

Unscoped packages are public by default.

## 5. Verify npm metadata

```bash
npm view pi-quiet-tools
```

## 6. Install in Pi

```bash
pi install npm:pi-quiet-tools
```

## 7. Publish updates

Patch release:

```bash
npm version patch
```

```bash
npm publish --access public
```

Minor release:

```bash
npm version minor
```

```bash
npm publish --access public
```

Major release:

```bash
npm version major
```

```bash
npm publish --access public
```

## Notes

- Published versions are immutable. Fixes require a version bump.
- Keep secrets out of the package.
- Run `npm pack --dry-run` before first publish and before major package layout changes.
