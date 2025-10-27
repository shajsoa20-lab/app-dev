# app-dev
My first repository

const animeData = {
  "Jujutsu Kaisen": {
    protagonist: "Yuji Itadori",
    affiliation: "Tokyo Jujutsu High",
    abilities: [
      "Cursed Energy Manipulation",
      "Superhuman Strength",
      "Black Flash",
      "Domain Expansion (Ryouiki Tenkai)"
    ],
    allies: ["Megumi Fushiguro", "Nobara Kugisaki", "Satoru Gojo"],
    quote: "When granted the power, don’t use it for yourself."
  },
  "Tokyo Ghoul": {
    protagonist: "Ken Kaneki",
    affiliation: "Anteiku → Goat",
    abilities: [
      "Kagune",
      "Regeneration",
      "Enhanced Senses",
      "Rinkaku Tentacles"
    ],
    allies: ["Touka Kirishima", "Renji Yomo", "Hideyoshi Nagachika"],
    quote: "It's not the world that's messed up; it's those of us in it."
  }
};

// Display anime character info
for (const [anime, details] of Object.entries(animeData)) {
  console.log(`🎬 ${anime}`);
  console.log(`Protagonist: ${details.protagonist}`);
  console.log(`Affiliation: ${details.affiliation}`);
  console.log(`Abilities: ${details.abilities.join(", ")}`);
  console.log(`Allies: ${details.allies.join(", ")}`);
  console.log(`Quote: "${details.quote}"`);
  console.log("—".repeat(50));
}
