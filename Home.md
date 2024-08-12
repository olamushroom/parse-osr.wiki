### Install
```sh
npm i parse-osr
```
### Usage
```js
import * as osr from "parse-osr";
import { readFileSync } from "node:fs";

const replay = readFileSync("path/to/replay_file.osr");

// Parse into an array
const data = osr.parse(replay);

// Parse into an array (no replay data);
const info = osr.parse(replay, true);



console.log(data);
```