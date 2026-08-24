New advancements added by the mod.

| Advancement | Description | Trigger (if differs) | Parent |
|---|---|---|---|
| Ancestral | Something rumbles from beneath the soil... | Find any ancestral structure | - |
| How Did This Get Here? | Find an Underground Chamber | | Ancestral |
| Reverberate | Locate a bell using a Locator Bell | | Ancestral |
| Centuries-long Slumber | Find a Slumbering Sanctuary | | Ancestral |
| Sneak 50 | Avoid waking up a Scowl by crouching | | Centuries-long Slumber |
| Got Your Nose! | Relieve a Craven of its snout | Cut off a Craven's snout with an axe | Centuries-long Slumber |
| Snitch! | Let a Craven expose your location | Let a Craven spot you and wake up a Scowl | Centuries-long Slumber |
| Guardian No Longer | Defeat a Scowl | | Snitch! |
| New Arsenal | Craft a staff | | Snitch! |
| Victim of Gravity | Stun a Scowl with a shield while it's charging | | Centuries-long Slumber |
| In Search of Riches | Come across a Bandit Camp | | Ancestral |
| Relic of the Past | Find a Relic Ruin | | Ancestral |
| Gone with the Wind | Find a Valley Ruin | | Ancestral |
| What's This? | Obtain a Netherite Scrap from Suspicious Soul Sand | | Gone with the Wind |
| Rediscovery | Obtain a piece of a Soul Shard | | What's This? |
| Banishment | Make a Warden retreat by striking it with an Ancient Sword | | Ancestral |
| Unfamiliar Faces, Worn Out Places | Put on an Ancient Mask | | Banishment |

## Advancement Tree

```mermaid
graph TD
    A[Ancestral] --> B[How Did This Get Here?]
    A --> C[Reverberate]
    A --> D[Centuries-long Slumber]
    A --> E[In Search of Riches]
    A --> F[Relic of the Past]
    A --> G[Gone with the Wind]
    A --> H[Banishment]

    D --> I[Sneak 50]
    D --> J[Got Your Nose!]
    D --> K[Snitch!]
    D --> L[Victim of Gravity]

    K --> M[Guardian No Longer]
    K --> N[New Arsenal]

    G --> O[What's This?]
    O --> P[Rediscovery]

    H --> Q[Unfamiliar Faces, Worn Out Places]
```