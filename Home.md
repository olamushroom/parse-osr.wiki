# Usage
1. Install the package:
```sh
npm i parse-osr
```

2. Write some code:
```js
import * as osr from "parse-osr";
import { readFileSync, writeFileSync } from "node:fs";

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

// Write replay data to txt file
writeFileSync("path/to/data.txt", obj.data); // or JSON.stringify(obj.data) for decoded replay data

// Write replay info to json file
writeFileSync("path/to/info.json", JSON.stringify(osr.objectify(info));
```

# Status
- Nodejs: ✅
- 🦕: ❔
- 🥟: ☠️