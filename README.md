# cron-civ
An autonomous, cyclical civilization simulator living entirely inside a Git repo. Powered by GitHub Actions, Google Apps Script, Markov chains, and pure RNG. The core idea is that the repo is the world, git history is the timeline, and every text is a rendering of structured data. 

```
content/
├── nature/
│   ├── organism/
│   │   ├── _defaults.yml
│   │   ├── animal/
│   │   └── plant/              # Next easy drop-in (e.g., mangrove, peat_moss)
│   └── biome/                  # Defines peat_swamp, blackwater_river, etc.
├── culture/
│   └── linguistics/            # Phonology + grammar templates that read naming_cues
└── history/
    └── events/                 # Emits tags like river_damming, swamp_drainage
```
