MoleBuild

Wrapper sederhana untuk mendapatkan data hero dan counter pick dari MoleBuild.

Install

npm install molebuild

Penggunaan

import MoleBuild from "molebuild";

const ml = new MoleBuild();

const result = await ml.counteredBy("Thamuz");

console.log(result);

Cari Hero

const hero = await ml.searchHero("tha");

console.log(hero);

Counter Pick

const data = await ml.counteredBy("Thamuz");

console.log(data);

Contoh Output

{
  "status": true,
  "hero": "Thamuz",
  "totalVotes": 132,
  "counters": [
    {
      "hero": "Cici",
      "votes": 40
    }
  ]
}

Catatan

- Tidak memerlukan API key tambahan.
- Menggunakan Promise (async/await).
- Cocok untuk bot WhatsApp, Telegram, Discord, dan project Node.js lainnya.

Dibuat untuk mempermudah akses data tanpa perlu melakukan reverse endpoint secara manual.
