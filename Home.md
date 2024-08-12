# Install
```sh
npm i parse-osr
```

# Usage
```js
import * as osr from "parse-osr";
import { readFileSync } from "node:fs";

// Read replay file
const replay = readFileSync("path/to/replay_file.osr");

// Parse replay into an array
const data = osr.parse(replay);

// Parse replay into an array (only replay info, no replay data)
const info = osr.parse(replay, true);

// Decode parsed replay
const options = {
  lifeBar: false,
  mods: true,
  replayData: false,
  time: true
}
const decoded = osr.decode(data, options);

// Use object instead of array for parsed replay
const obj = osr.objectify(data);
```

# Status
- Nodejs ✅
- Deno ❔
- Bun ☠️