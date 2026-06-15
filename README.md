# zip-cli

Command-line ZIP compression and extraction tools for Deno, split from
[code4fukui/Zip](https://github.com/code4fukui/Zip).

`Zip` is imported directly from:

```js
import { Zip } from "https://code4fukui.github.io/Zip/Zip.js";
```

## Usage

```sh
deno run --allow-read --allow-write --allow-import=code4fukui.github.io,deno.land zipcli.js -o archive.zip file.txt directory
deno run --allow-read --allow-write --allow-import=code4fukui.github.io,deno.land zipcli.js -o secret.zip -p password directory

deno run --allow-read --allow-write --allow-import=code4fukui.github.io,deno.land unzipcli.js -o output archive.zip
deno run --allow-read --allow-write --allow-import=code4fukui.github.io,deno.land unzipcli.js -o output -p password secret.zip
deno run --allow-read --allow-write --allow-import=code4fukui.github.io,deno.land unzipcli.js -attack -max 4 -chars abcdef0123456789 secret.zip
```

Both files can also be made executable and run directly.

## License

MIT License. See [LICENSE](LICENSE).
