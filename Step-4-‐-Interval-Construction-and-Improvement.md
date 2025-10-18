Convert best offsets from Step 3 into concrete intro/outro intervals, then validate and polish them so they are consistent across episodes and usable in downstream tooling.

# Input

- **Best intervals from Step 3**
  - One `Interval(start, end)` per comparison scope (derived from clustered offsets).
- **Pairwise offsets from Step 2**
  - Used to map the reference interval onto each episode timeline.
- **[Configuration Parameters](Configuration)**
  - `min_segment_length_sec`
  - `max_segment_length_sec`
  - `offset_searcher_sequential_secs`
  - `adjustment_threshold_secs`

# Transformation

## 1. Longest-run assembly (offsets_calculator)

- Around the Step 3 interval, assemble correlated spans while allowing short gaps up to `offset_searcher_sequential_secs`.
- Build the longest continuous region that remains strongly correlated.
- Result: a refined reference interval `[start_ref, end_ref]` on the reference timeline.

## 2. Bounds filtering

- Discard intervals shorter than `min_segment_length_sec` or longer than `max_segment_length_sec`.
- If the refined region violates bounds, truncate or reject according to policy.

## 3. Edge adjustment (interval_improver)

- Trim or extend borders within `adjustment_threshold_secs` to align with silence or stable content boundaries.
- Reject edge artifacts near file start/end where correlation is unreliable.

## 4. Episode mapping

- Map the refined reference interval to each episode using that episode’s offset from Step 2.
- Produce per-episode intervals in episode-local seconds.
- Merge overlapping or near-duplicate intervals within `adjustment_threshold_secs`.

## 5. De-duplication and ordering

- If multiple pairs produce equivalent intervals for the same episode, keep the highest-quality one.
- Sort results by start time for stable output formatting.

# Output

Per-episode intervals.

# Data Flow

```mermaid
flowchart TD
A["Best Interval (Step 3)"] --> B[Longest-run Assembly]
B --> C[Bounds Filtering]
C --> D[Edge Adjustment]
D --> E[Episode Mapping]
E --> F[Dedup + Ordering]
F --> G[Final Per-Episode Intervals]
```
