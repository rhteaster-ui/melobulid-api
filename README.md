# MoleBuild

## Install

```bash
npm install
```

```bash
npm install axios
```

## Usage

```js
import MoleBuild from "./index.js";

const ml = new MoleBuild({
  apikey: "SUPABASE_ANON_KEY"
});

console.log(await ml.searchHero("tha"));
console.log(await ml.counter("Thamuz"));
console.log(await ml.counteredBy("Thamuz"));
```
