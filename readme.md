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
