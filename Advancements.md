New advancements added by the mod.

| Advancement | Description | Trigger (if differs) | Parent |
|---|---|---|---|
| Ancestral | Something rumbles from beneath the soil... | Find any ancestral structure | - |
| How Did This Get Here? | Find an underground chamber | | Ancestral |
| Reverberate | Locate a bell using a locator bell | | Ancestral |
| Centuries-long Slumber | Find a slumbering sanctuary | | Ancestral |
| Sneak 50 | Avoid waking up a scowl by crouching | | Centuries-long Slumber |
| Got Your Nose! | Relieve a craven of its snout | Cut off a craven's snout with an axe | Centuries-long Slumber |
| Snitch! | Let a craven expose your location | Let a craven spot you and wake up a scowl | Centuries-long Slumber |
| Guardian No Longer | Defeat a scowl | | Snitch! |
| New Arsenal | Craft a staff | | Snitch! |
| Victim of Gravity | Stun a scowl with a shield while it's charging | | Centuries-long Slumber |
| In Search of Riches | Come across a bandit camp | | Ancestral |
| Relic of the Past | Find a relic ruin | | Ancestral |
| Gone with the Wind | Find a valley ruin | | Ancestral |
| What's This? | Obtain a netherite scrap from suspicious soul sand | | Gone with the Wind |
| Rediscovery | Obtain a piece of a soul shard | | What's This? |
| Banishment | Make a warden retreat by striking it with an ancient sword | | Ancestral |
| Unfamiliar Faces, Worn Out Places | Put on an ancient mask | | Banishment |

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