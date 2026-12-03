# Student Commute Matcher — Team Project Plan

> **Goal:** Build a smart commute-matching system that pairs students traveling along similar routes at similar times, respects seat and detour limits, automatically rebalances groups when someone cancels, and proves the cost, distance, and campus-gate congestion savings on a synthetic group of students.

---

## 1. The Big Picture (Plain English)

Right now, students coordinate rides in chaotic chat groups:
- Messages get buried.
- Nobody knows who passes whose stop on the way to campus.
- Nobody tracks exact seat counts or how much extra time a pickup adds.
- If a driver cancels 15 minutes before class, everyone scrambles.

**Our Solution:**
1. Students **register** their commute (start, destination, time window, seats, and max acceptable detour).
2. The **Matcher** groups compatible students—including picking up riders **along the way**, not just from the exact same starting point.
3. The **Constraint Checker** guarantees no car is overloaded and nobody's detour exceeds their limit.
4. The **Rebalancer** automatically rescues stranded riders if a driver or rider cancels.
5. The **Savings Dashboard** compares *"everyone travels alone"* vs. *"matched rides"* using a synthetic campus dataset to prove money saved, distance saved, and fewer vehicles clogging the campus gate.

```
[1. Register Trips] ──▶ [2. Match Routes] ──▶ [3. Check Seats & Detours]
                                                        │
[5. Show Savings] ◀── [4. Rebalance on Cancel] ◀────────┘
```

---

## 2. Understanding Every Challenge in Detail

### Challenge 1: Register Trips
*Capture start, destination, times, and seats.*

Every student submits a **Trip** with:
- **Role:**
  - `driver` — has a vehicle and spare seats (`seats_available >= 1`)
  - `rider` — needs a ride (`seats_needed >= 1`)
  - `cab_pool` — no car, wants to split an auto/cab with nearby students
- **Origin & Destination:** Named campus/city spot (e.g., *North Metro*, *Main Gate*) + `(lat, lng)` coordinates.
- **Time Window:** `[earliest_departure, latest_departure]` (e.g., `08:15` to `08:35`) instead of one rigid minute.
- **Limits:**
  - `seats_available` (for drivers) or `seats_needed` (for riders)
  - `max_detour_km` (e.g., willing to add at most `2.5 km` or `10 mins` to help pick someone up)
- **Direction & Reliability (Expected Impact):**
  - Direction matters (*To Campus* vs. *From Campus* must never mix).
  - Optional `days` (e.g., `Mon/Wed/Fri`) to highlight reliable recurring travel companions.

---

### Challenge 2: Match Routes
*Group trips by proximity and time window.*

**Why simple matching isn't enough:**
If Student A starts at *City Center* and Student B lives halfway along the road to *Campus Gate*, their start points are far apart—yet Student B is directly on Student A's route!

**How we match smartly (2 steps):**
1. **Time Overlap Filter:** Two trips can only match if their departure windows overlap (accounting for travel time to the pickup point).
2. **Route Compatibility:**
   - **En-route Carpool:** Check if inserting a rider's `(pickup → dropoff)` into a driver's `(origin → destination)` keeps stops in forward order and adds minimal extra distance.
   - **Cab-Pool Cluster:** For riders without a driver, group students whose origins and destinations are within walking/short-pickup radius (e.g., `<= 1.5 km`).
3. **Match Score:** Rank options so the best fit wins:
   - Higher distance saved = better score
   - Smaller detour & smaller time shift = better score
   - Shared recurring days = small reliability bonus

---

### Challenge 3: Respect Limits
*Handle seat limits and acceptable detours.*

Before confirming any match, enforce **hard rules** (never break these):
1. **Seat Capacity:**
   $$\sum \text{rider seats\_needed} \le \text{driver seats\_available}$$
   *(For cab-pools without a driver, cap at vehicle limit, e.g., 4 seats for a cab / 3 for an auto.)*
2. **Per-Person Detour Limit:**
   For **every** person already in the car AND the new rider:
   $$\text{detour} = \text{new shared route distance} - \text{their solo distance} \le \text{their max\_detour\_km}$$
3. **Time Window Check:**
   No one arrives later than their allowed window because of extra pickups.

> **Demo Tip:** Always display exact numbers on every group card, like:
> `Seats: 3/4 · Driver Detour: +1.1 km (max 3.0 km) · Time shift: +4 min`
> This lets judges immediately verify the limits are respected.

---

### Challenge 4: Rebalance
*Handle cancellations by re-matching affected riders.*

When someone clicks **Cancel Trip**, handle both cases cleanly:

- **Case A: A Rider Cancels**
  1. Free their seat(s) in the group.
  2. Recalculate the driver's route without that stop (everyone else's detour drops!).
  3. Try pulling in any waiting unmatched rider who now fits the open seat.

- **Case B: A Driver Cancels (The Real Test)**
  1. Mark the driver's trip as `cancelled`.
  2. Move all riders from that car to `needs_rebalance` with **high priority**.
  3. **Pass 1:** Try inserting each stranded rider into other active driver groups that still have free seats and acceptable detours.
  4. **Pass 2 (Fallback):** If no driver has space, group remaining stranded riders into a shared `cab_pool` if `>= 2` riders match.
  5. **Pass 3:** Any rider who still cannot fit becomes `unmatched` with a clear reason (e.g., *"No active group within time window"*).

- **Event Log:** Record every rebalance step in a visible feed:
  `Driver #4 cancelled → Rider #9 moved to Driver #2 (+0.8 km detour) · Riders #11 & #12 formed Cab Pool #3`

---

### Challenge 5: Demonstrate Savings
*Show the cost and distance saved for a synthetic group.*

Generate a realistic, repeatable **synthetic dataset** (e.g., **30–40 students** across **4–5 campus corridors** during the **8:00–9:30 AM** rush):
- *North Metro → Campus Gate*
- *City Center → Campus Gate*
- *Tech Park → Campus Gate*
- *South Hostels → Campus Gate*

Compare **Baseline (Everyone Travels Alone)** vs. **After Matching**:
1. **Total Distance Saved (km & %):**
   $$\text{Solo Total km} - \text{Matched Vehicle Total km}$$
2. **Total Cost Saved (Currency & %):**
   Solo commute cost vs. split fuel/cab fare across matched groups.
3. **Campus Gate Congestion (Expected Impact):**
   $$\text{Vehicles Before (e.g., 32 cars)} \rightarrow \text{Vehicles After (e.g., 11 cars)} = \mathbf{65\% \text{ fewer vehicles at the gate}}$$
4. **Bonus — CO₂ Saved:** `distance_saved_km × 0.192 kg` (approx. per km for a car).

---

## 3. Recommended Tech Stack (Fast & Team-Friendly)

| Layer | Recommended Choice | Why |
| :--- | :--- | :--- |
| **Core Engine** | **Python 3** | Clean math, fast to write & unit-test (`pytest`), great for greedy/graph logic |
| **Backend API** | **FastAPI** | Auto-generates interactive Swagger docs (`/docs`) so Frontend can test immediately |
| **Routing Math** | **Haversine + 1.3x urban road factor** | Works **100% offline** with zero API key failures during live demo |
| **Frontend UI** | **React + Vite + Tailwind** | Fast hot-reload, easy to split into components |
| **Map & Charts** | **Leaflet (`react-leaflet`) + Recharts** | Free OpenStreetMap tiles + clean bar/KPI charts |

*(Alternative if everyone prefers JavaScript/TypeScript: keep the exact same 3-part split using **TypeScript + Express/Next.js**.)*

---

## 4. Team Split (3 Members Working in Parallel)

To avoid stepping on each other's toes, divide work into **3 clear modules** connected by one shared JSON contract (Section 5).

### Member 1: Core Matching & Rebalance Engine (`engine/`)
**You own the brain of the project.**
- Implement distance calculation (Haversine + road factor) and route stop-order evaluation.
- Implement `match_trips(trips)` respecting time windows, seats, and per-person detour limits.
- Implement `rebalance_on_cancel(trip_id, state)` for both rider and driver cancellations + log events.
- Implement `calculate_savings(trips, groups)` (solo vs. matched distance, cost, vehicle count).
- Build a seeded `synthetic_data.py` generator (30–40 realistic trips + edge cases).
- Write unit tests proving:
  - Seat limit is never exceeded
  - Detour limit is never exceeded
  - Driver cancellation successfully re-matches stranded riders

### Member 2: Backend API & Scenario Controller (`backend/`)
**You own the server, state, and wiring.**
- Set up FastAPI server with CORS enabled for the frontend.
- Manage active state (trips, matched groups, rebalance event log).
- Build endpoints:
  - `POST /demo/seed` — loads the synthetic student dataset
  - `GET /trips` & `POST /trips` — list and register a new trip
  - `POST /match` — runs Member 1's matcher and returns groups + savings
  - `POST /trips/{id}/cancel` — runs Member 1's rebalancer and returns updated groups + event log
  - `GET /savings` — returns before/after KPI metrics
- Add clean input validation (e.g., reject negative seats or `earliest > latest`).

### Member 3: Frontend Dashboard & Map (`frontend/`)
**You own what the judges see and click.**
- **Trip Registration Form:** Quick form to add a student trip (preset locations dropdown + time window + seats + max detour).
- **Interactive Campus Map:** Plot student origins, campus gate destination, and color-coded matched group routes.
- **Matched Groups Panel:** Cards showing driver, riders, seats used (`3/4`), detour vs. limit, and companion reliability score.
- **Cancellation & Rebalance Demo Bar:** *"Cancel Driver"* button on any group + live Rebalance Activity Log showing who moved where.
- **Savings Dashboard:** Clear before/after KPI cards (Money Saved, km Saved, Vehicles at Campus Gate reduced, CO₂ Saved) + comparison chart.

> **How Member 3 starts without waiting:** Use a `mockData.json` file matching the Section 5 contract during the first few hours, then swap to live API calls once Member 2's endpoints are up.

---

## 5. Shared Data Contract (Agree on This First!)

Everyone uses these exact field names so Engine, API, and UI plug together effortlessly:

### `Trip`
```json
{
  "id": "trip-01",
  "student_name": "Aarav",
  "role": "driver",
  "origin": { "name": "North Metro", "lat": 28.6448, "lng": 77.2167 },
  "destination": { "name": "Campus Main Gate", "lat": 28.5450, "lng": 77.1926 },
  "earliest_departure": "08:15",
  "latest_departure": "08:35",
  "seats_available": 3,
  "seats_needed": 0,
  "max_detour_km": 2.5,
  "days": ["Mon", "Wed", "Fri"],
  "status": "active"
}
```
*(`status` values: `"active"`, `"matched"`, `"needs_rebalance"`, `"cancelled"`)*

### `MatchGroup`
```json
{
  "group_id": "grp-01",
  "mode": "carpool",
  "driver_trip_id": "trip-01",
  "rider_trip_ids": ["trip-04", "trip-09"],
  "route_stops": [
    { "trip_id": "trip-01", "type": "pickup", "label": "North Metro", "lat": 28.6448, "lng": 77.2167 },
    { "trip_id": "trip-04", "type": "pickup", "label": "Civil Lines", "lat": 28.6770, "lng": 77.2240 },
    { "trip_id": "trip-09", "type": "pickup", "label": "Midtown Cross", "lat": 28.6100, "lng": 77.2050 },
    { "trip_id": "all", "type": "dropoff", "label": "Campus Main Gate", "lat": 28.5450, "lng": 77.1926 }
  ],
  "seats_used": 2,
  "seats_capacity": 3,
  "driver_detour_km": 1.4,
  "solo_total_km": 38.2,
  "shared_route_km": 16.1,
  "distance_saved_km": 22.1,
  "cost_saved": 310.0,
  "reliability_score": 0.92
}
```

### `SavingsSummary`
```json
{
  "total_students": 36,
  "matched_students": 33,
  "unmatched_students": 3,
  "solo_total_distance_km": 412.5,
  "matched_total_distance_km": 168.0,
  "distance_saved_km": 244.5,
  "distance_saved_pct": 59.3,
  "solo_total_cost": 5400,
  "matched_total_cost": 2250,
  "cost_saved": 3150,
  "cost_saved_pct": 58.3,
  "vehicles_before": 36,
  "vehicles_after": 12,
  "gate_congestion_reduction_pct": 66.7,
  "co2_saved_kg": 46.9
}
```

---

## 6. Hackathon Build Milestones

| Phase | Focus | Target Deliverable |
| :--- | :--- | :--- |
| **Phase 1: Align** | Agree on Section 5 JSON contract + campus coordinates | Seeded list of 6–8 real campus pickup zones & `PLAN.md` sign-off |
| **Phase 2: Build Core** | Parallel work on `engine/`, `backend/`, `frontend/` | Engine passes unit tests; API serves `/docs`; UI renders with mock JSON |
| **Phase 3: Integrate** | Connect Frontend → Backend → Engine | Live trip registration, live matching, live cancellation rebalance |
| **Phase 4: Polish & Demo** | Edge cases, visual polish, rehearsal | Smooth 2-minute demo script tested end-to-end |

---

## 7. Git Branch Workflow for the Team

We already have `main` and `dev-test` set up:
- **`main`** — Always keep clean and demo-ready. Only merge from `dev-test` once tested.
- **`dev-test`** — Shared integration branch where all 3 members combine work.
- **Personal feature branches** (branch off `dev-test`):
  - `feat/matching-engine` (Member 1)
  - `feat/api-backend` (Member 2)
  - `feat/frontend-ui` (Member 3)

**Rule of thumb:** Pull `dev-test` often, test locally, and merge into `dev-test` cleanly after each milestone.

---

## 8. 2-Minute Judge Demo Script (Checklist)

1. **Load Synthetic Campus Rush (Challenge 5 setup):** Click *"Load 36 Morning Commutes"* → show scattered solo trips on the map.
2. **Run Matcher (Challenges 2 & 3):** Click *"Match Commutes"* → show vehicles dropping from ~36 to ~12, inspect one group card to prove seat limits (`3/4`) and detour bounds (`+1.2 km <= 2.5 km`) are respected.
3. **Register a Live Student (Challenge 1):** Add a new rider mid-route and re-run to show them slot into an existing car with spare seats.
4. **Simulate Driver Cancellation (Challenge 4):** Click *"Cancel Driver"* on a full group → watch the Rebalance Log automatically move stranded riders into nearby cars/cab-pools in real time.
5. **Show Final Impact (Challenge 5 & Expected Impact):** Point to the KPI cards: **Cost Saved**, **Distance Saved**, and **~65% Fewer Vehicles at the Campus Gate**.
