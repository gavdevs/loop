## ADDED Requirements

### Requirement: Deterministic versioned metrics guard insufficient inputs
Loop SHALL identify input validity/wear coverage and algorithm version for each calculated metric, without imputing missing or unavailable signals.

#### Scenario: partial RR or fewer required nightly samples
- **WHEN** selected metric cannot meet source's meaningful-coverage conditions
- **THEN** return unavailable/incomplete reason and coverage not 0, with display suppression of calculated score.

#### Scenario: metric deterministic inputs
- **WHEN** identical time-ordered source samples and settings replay
- **THEN** exact algorithm computes original expected result within pinned explicit tolerance and no use wall-clock random data.

### Requirement: Claimed model matches shipped algorithm and rights
Only tested ported models SHALL be displayed with source notice/copyright and code license matching AGPL source.

#### Scenario: recovery/sleep feature lacking complete prerequisites
- **WHEN** all required model/input definition was not ported and verified
- **THEN** no labelled recovery/Sleep% summary visible, no substitute simplistic arithmetic model under that label.

### Requirement: Results are re-derivable and compare to trusted day
System SHALL let algorithm migration invalidate comparable day state with retained source samples and manual/refactor route; derivation cannot silently mix algorithm versions in a trend.

#### Scenario: source day has known analytic output
- **WHEN** exact test day computes and aggregates
- **THEN** specified metrics and complete/incomplete flags equal documented output, observed numeric discrepancy reviewed.
