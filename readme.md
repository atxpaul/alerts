# atx-alerts

Format success, info, warning, and error messages for a Node.js CLI.

Requires Node.js 22 or newer and uses native ES modules.

```sh
npm install atx-alerts
```

```js
import { alert } from 'atx-alerts';

alert({ type: 'success', name: 'DONE', msg: 'All jobs are done!' });
```

## Publishing

Configure a GitHub Actions trusted publisher in the npm package settings.
Use organization or user `atxpaul`, repository `alerts`, and workflow filename
`npm.yml`. Leave the environment field empty. The workflow uses OIDC.

To publish, update the package version and lockfile, merge the changes, and
publish a GitHub Release tagged `v<version>` from that commit. The npm workflow
runs verification on Node.js 22 and 24 before publishing.
