### Install the package
```sh
npm i parse-osr
```

```js
import { readFileSync } from "node:fs";
import * as osr from "parse-osr";
const data = osr.parse(readFileSync("path/to/replay_file.osr"));
console.log(data);
```