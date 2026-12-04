# Client logos

At `/`, scroll to “Clients we're working with” below the hero. Furniture Odyssey and Piercing Corner appear in that order; ABG Studios and RefillHub are no longer shown (their artwork remains in `public/partners`). Desktop uses two columns; phones stack the logos.

Run `node .cursor/skills/verify-prometheus/scripts/verify.mjs clients` and repeat with `--mobile` and `--reduced-motion`.

The journey checks all four artwork files load, that ABG Studios is absent, the neutral Piercing Corner artwork in its default state, the color artwork on hover, restoration after pointer exit, and the same reveal when Tab moves from Furniture Odyssey to Piercing Corner. It also checks horizontal overflow. Inspect screenshots for spacing, legibility and clipping. Reduced motion should reveal without transition. Phone-sized automation uses a mouse; physical touch hover is not asserted.
