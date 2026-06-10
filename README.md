MoleBuild

Wrapper sederhana untuk mendapatkan data counter hero Mobile Legends dari MoleBuild.

Install

npm install molebuild

Contoh Penggunaan

import MoleBuild from "molebuild";

const ml = new MoleBuild();

const result = await ml.counter("Zetian");

console.log(result);

Fitur

Cari Hero

const heroes = await ml.searchHero("zet");

console.log(heroes);

Lihat Counter Hero

const data = await ml.counter("Fanny");

console.log(data);

Lihat Hero yang Dicounter

const data = await ml.counteredBy("Fanny");

console.log(data);

Contoh Output

{
  "status": true,
  "hero": "Zetian",
  "totalVotes": 61,
  "counters": [
    {
      "hero": "Kadita",
      "votes": 28
    }
  ]
}

Data yang Tersedia

- Hero Name
- Hero Counter
- Total Votes
- Votes Per Hero
- Hero Roles
- Hero Image
- Counter Reasons

Cocok Untuk

- WhatsApp Bot
- Telegram Bot
- Discord Bot
- Mobile Legends Website
- CLI Tools
- Node.js Projects

Community

Gabung channel untuk update package, project baru, dan tools lainnya:

👉 Join WhatsApp Channel

https://whatsapp.com/channel/0029VbBjyjlJ93wa6hwSWa0p

Community

Gabung channel untuk update package, project baru, dan tools lainnya:

👉 Join WhatsApp Channel

https://whatsapp.com/channel/0029VbBjyjlJ93wa6hwSWa0p

License

MIT License

Author

RHMT
