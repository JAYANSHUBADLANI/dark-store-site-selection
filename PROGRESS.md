# Progress

Running status for this project. Updated as phases complete.

## Status: phases 1 to 5 and six robustness checks complete.

`make demo` runs fetch through figures. Every number in the README comes from
that run and is written to `reports/` as JSON alongside it.

## Phase by phase

### Phase 1, boundary, grid, population and demand surface: done

- 717.2 sq km boundary, 2,867 cells at 500m, 11,874,821 people, 5,547,356
  modelled orders per month. Runs in 4.9s.
- Population source resolved by testing rather than assumption. Started on
  WorldPop India (466 MB national raster) and moved to the JRC Global Human
  Settlement Layer: the WorldPop host advertises `Accept-Ranges: bytes` but
  ignores a `Range` header and returns the whole file, so a windowed remote read
  is impossible, and it served at roughly 85 KB/s against the JRC host's
  550 KB/s. GHS-POP is tiled at 1000km, so one 47 MB tile covers the city. The
  tile index is computed in `src/tiles.py`, not hardcoded.
- Population aggregation transforms pixel centres into the working CRS rather
  than reprojecting the raster, because reprojecting a count raster resamples it
  and stops the total being conserved.

### Phase 2, candidate sites and the travel time matrix: done

- 3,491 OSM land use parcels, thinned to 888 at 400m separation, capped at 400.
- 155,545 node network, 13,003.6 km of centreline. Matrix of 400 x 2,597 built
  in 5.2s with a cutoff bounded Dijkstra per candidate, avoiding 93.5% of the
  work an uncapped all pairs run would do.
- Straight line comparison built on the same candidates and cells. Straight line
  reports 2.03x the reachable pairs, and all 22,180 disagreements run in the
  same direction, which is what theory requires.

### Phase 3, the optimisation: done

- Exact MCLP via CBC covers 93.69% of demand with 20 stores and proves
  optimality in 1.1s. Greedy reaches 88.98%, leaving 5.03% on the table.
- Sites chosen on **uncalibrated** straight line distance share 0 of 20 with the
  network solution and deliver 58.65% to 63.18% against a claimed 98.81%. See the
  circuity check below: that comparison is unfair and the honest number is much
  smaller.

### Circuity calibration check: done, and it corrected the phase 3 headline

- Phase 3 compared a network matrix at 18 km/h against a straight line matrix at
  the same 18 km/h. That is a straw man: a straight line path is shorter by a
  median factor of 1.32, so at equal speed it mechanically reaches further.
  1.32 squared is about 1.74, which already accounts for most of the 2.03x reach
  inflation phase 3 reported.
- `scripts/check_circuity_calibration.py` gives the straight line method its fair
  speed and reruns the selection. **The 35 point penalty collapses to between 2.8
  and 7.9 points.**
- What survives: a real residual gap of 2.8 points at best calibration, site
  overlap of only 4 or 5 of 20, and the reason for both, which is that the detour
  factor spans p10 1.15 to p90 1.74 to p99 3.19 and no single scalar absorbs
  that.
- The README now leads with the calibrated numbers. The uncalibrated result is
  kept and shown, framed as the thing that turned out to be mostly arithmetic.

### Alternate optima robustness check: done

- `scripts/check_alternate_optima.py` resamples the straight line optimum 20
  times through weight perturbation, because MCLP alternate optima could have
  made the 0 of 20 overlap an artefact of an arbitrary tie break.
- It is not an artefact. 19 of the 20 straight line sites are identical across
  every trial, and no trial reaches the network optimum. Worst case penalty
  35.0 points, best case 30.5.

### Phase 4, sensitivity and site stability: done, and it reframed the project

- Swept speed, threshold, store count and adoption variant one parameter at a
  time. **No base case site survives every scenario**: 88 distinct sites get
  chosen across 10 comparable scenarios.
- Checked whether that was an artefact of comparing parcel identifiers rather
  than locations, since candidates sit only 400m apart. It is not:
  `check_spatial_stability.py` finds a typical shift of 662m but a worst case
  median of 2,348m, and only 7 of 20 sites stay within 2 km across all
  scenarios.
- **The adoption curve moves the sites by zero metres.** The input I had flagged
  as the weakest thing in the project turns out not to affect site selection at
  all. It rescales demand roughly monotonically with density, and a covering
  problem only cares about ordering.
- **Speed and threshold are the same parameter.** `check_effective_radius.py`
  confirms exactly: three combinations at a 3,000m effective radius give
  identical coverage, identical reachable pair counts and identical site
  selection, and likewise at 4,500m. The sensitivity has one degree of freedom
  where it looked like four.
- Conclusion the repository now leads with: do not take the 20 sites, they are
  not stable enough. Pin down the effective delivery radius first, because it is
  the only input that decides the answer and it is measurable from rider GPS
  traces rather than arguable in a workshop.

### Grid resolution check: done, base case holds

- Reran the full selection at 250m and 1000m with the candidate set held fixed,
  so only the demand representation changes.
- Found and fixed a confound first: `min_population_per_cell` was an absolute
  count, so it would have filtered a 250m grid four times as harshly as a 500m
  one and confounded resolution with filter strictness. It is now a density,
  `min_population_density_per_km2: 100`, which reproduces the 500m base case
  exactly and means the same thing at every resolution.
- **Coverage rises as the grid coarsens: 92.73% at 250m, 93.69% at 500m, 95.15%
  at 1000m.** That is an accounting artefact, since a coarse cell credits its
  whole demand to a store that reaches its centroid. The headline 93.69% is
  therefore the optimistic end of a 2.4 point band, and 92.73% is the more
  honest number.
- **Site selection is converging.** Refining to 250m shifts the median site
  355m; coarsening to 1000m shifts it 789m. Refining moves the answer less than
  coarsening, and 355m is below the 400m candidate separation floor, so it is
  finer than the candidate set can express. 500m is adequate. 1000m is not and
  should not be used.
- Two resolutions either side of the base case are consistent with convergence
  but do not prove it. A 125m run would.
- This clears the grid as the source of the phase 4 site instability. That comes
  from the effective radius.

### Phase 5, capacity: done, and it reframed the question rather than the answer

- Added a capacitated formulation to `src/optimise.py`: binary open decisions
  plus continuous allocation variables, one per reachable candidate and cell
  pair rather than the dense product, which keeps it tractable and solves in
  under half a second.
- Throughput is swept over 10k to 60k orders per store per month rather than
  fixed, since I have no sourced figure and one invented number would just move
  the guesswork.
- **At 20 stores, capacity utilisation is exactly 1.000 at every capacity
  level.** Served demand equals the capacity ceiling, so location changes
  nothing: any 20 sites with enough demand in reach serve identical volume. The
  covering model reports 93.69% coverage for stores that can serve 10.8%.
- **Reach begins to bind only between 180 and 200 stores.** Below that this is a
  store count problem, not a siting problem, and the answer is demand divided by
  throughput: 47 stores for 25% of the market, 93 for 50%, 167 for 90%.
- That crossover reconciles the repository: everything spatial in it is the
  right tool above roughly 180 stores and the wrong tool below.

### Throughput sourcing: done

- Anchored on Blinkit Q4 FY26, 273.9 million orders across 2,243 dark stores,
  which is roughly 40,700 orders per store per month. The crossover moves from
  180-200 stores to **120-140**, and 20 stores serve 14.67% rather than 10.82%.
- Four caveats recorded in `config/config.yaml`: it is observed average
  throughput and not a capacity ceiling, it is a national average, it is the
  market leader, and it comes from several independent outlets reporting the
  same shareholders letter rather than from the primary filing, which I could
  not open. The sweep was kept for that reason.

### 125m grid run: done, and it falsified the convergence claim

- **Coverage converges cleanly.** Successive refinements change it by 0.0146,
  0.0097 then 0.0050, roughly halving, extrapolating to about 92%. The 93.69%
  the 500m grid reports is mildly optimistic.
- **Site selection does not.** The median shift is 355m at 250m but 766m at
  125m, above the 400m candidate separation floor. The earlier "converging"
  conclusion, drawn from the 250m and 1000m runs alone, was wrong.
- The bug that hid it: the check took the **minimum** shift across finer grids,
  so it reported only the grid that happened to agree. It now takes the worst
  and judges coverage and site selection separately.
- Honest statement: the optimum value is well determined, the optimum argument
  is not.

### Memo and map: done

- `docs/decision_memo.md` is the deliverable. Its recommendation is not the one
  I expected going in: do not run a siting exercise at 20 stores, decide the
  store count instead, and revisit siting near 120.
- `scripts/make_interactive_map.py` builds a self contained Folium map with
  demand, chosen sites, unreached cells and the candidate set. Output is not
  committed, it regenerates in seconds.

### Still outstanding

1. **A capacity ceiling rather than an observed average.** The anchor figure is
   what stores do, not what they could do, so the real crossover is at fewer
   than 120 stores by an unknown margin.
2. **Nothing here models rent, cannibalisation, labour or inventory.** A network
   optimal for coverage may be poor on all four, and at the store counts that
   actually matter those are likely the binding trade offs.

## Open questions and known weaknesses

1. **The optimisation is uncapacitated.** Every store is assumed able to serve
   all the demand it covers, and the busiest cell alone carries 18,184 modelled
   orders per month. A capacitated covering formulation is the right model and
   this is not it. This is the largest remaining modelling gap.
2. **The 2020 raster biases direction, not just level.** Bengaluru's periphery
   grew faster than its core after 2020, so the surface understates the periphery
   specifically and tilts selection toward the centre.
3. **The adoption curve is the weakest input.** Four judgemental rate bands with
   no public source. The variants hold the population weighted mean fixed while
   changing curve shape, so shape and level can be told apart, but the base
   level itself is still an assumption.
4. **Population raster vintage.** Absolute figures understated by an
   unknown margin. Not corrected with an invented growth factor.
5. **One demand cell snaps 1,643m to the network.** One cell of 2,597 and it
   does not move the result, but the tail is reported rather than hidden behind
   the 40m median.
6. **Travel time excludes picking, packing and handover**, which consume a large
   share of a real 10 minute promise.
7. **The candidate filter is physical plausibility only.** Rent, lease
   availability, power, loading access and zoning decide real sites and none of
   them are in OSM.
8. **No congestion profile.** One speed, whole city, all day.
