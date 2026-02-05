The **Scenarios Page** allows users to browse, filter, and find community-created content for **Descent: Journeys in the Dark (2nd Edition)** and **Mansions of Madness (2nd Edition)**.

# Features

*   **Dual Game Support:** Switch between *Descent 2E* and *Mansions of Madness* tabs.
*   **Comprehensive Filtering:** Filter scenarios by:
    *   **Duration:** Estimated playtime (e.g., 60-120 min).
    *   **Average Duration:** Actual average playtime recorded by users (e.g., 30+, 60+ min).
    *   **Difficulty:** Star rating (0-5 stars) as defined by the author.
    *   **Community Rating:** Minimum average user rating (e.g., 7+, 9+ stars).
    *   **Win Ratio:** Minimum scenario win rate (e.g., 50%+, 75%+).
    *   **Play Count:** Minimum number of recorded plays (e.g., 10+, 100+).
    *   **Language:** Available translations (e.g., English, German, Spanish).
    *   **Author:** Filter by specific community creators.
    *   **Required Content Packs:** Filter scenarios that use specific expansions (e.g., *Shadow of Nerekhall*, *Beyond the Threshold*).
*   **Sorting:** Sort by **Name**, **Last Updated**, **Author**, **Rating**, **Play Count**, **Duration**, or **Win Ratio** in ascending or descending order.
*   **Live Updates:** The list updates in real-time as filters are applied.
*   **Deep Linking:** Share exact filter views using URL parameters (see below).

# Deep Linking (URL Parameters)

The page supports deep linking, allowing you to share a direct link to a specific set of filters. All parameters are optional and can be combined.

**Base URL Format:** `.../valkyrie/scenarios.html#key1=value1&key2=value2`

| Parameter | Description | Values / Examples |
| :--- | :--- | :--- |
| `type` | **Game System** | `mom` (Mansions of Madness), `d2e` (Descent) |
| `duration` | **Diffculty Range** | `0-60`, `60-120`, `120-180`, `180+` |
| `avg_duration` | **Avg Duration (Min)** | `30`, `60`, `90`, ... `600` |
| `difficulty` | **Exact Difficulty** | `0`, `1`, `2`, `3`, `4`, `5` |
| `min_rating` | **Min Comm. Rating** | `5`, `6`, `7`, `8`, `9` |
| `min_win_ratio` | **Min Win Ratio (%)** | `25`, `50`, `75`, `90` |
| `min_play_count` | **Min Play Count** | `10`, `20`... `100`... `2000` |
| `language` | **Language** | `English`, `German`, `Spanish`, `French`, `Italian`, etc. |
| `author` | **Author Name** | Name of the author (e.g., `Bruce`, `Nero`). URL-encoded. |
| `expansions` | **Required Packs** | Comma-separated list of IDs (e.g., `MOM1,MOM1SUP`). |
| `sort` | **Sort Criterion** | `name`, `last_updated`, `author`, `rating`, `play_count`, `duration`, `win_ratio` |
| `sort_direction`| **Sort Order** | `asc` (Ascending), `desc` (Descending) |

## Link Examples

**1. Filter by Game Type**
> Shows Mansions of Madness scenarios.
> `.../scenarios.html#type=mom`

**2. Filter by Author**
> Shows all scenarios by "Nero" for MoM.
> `.../scenarios.html#type=mom&author=Nero`

**3. Quality Filter**
> Shows highly-rated maps (8+ stars) with at least 50 plays.
> `.../scenarios.html#type=mom&min_rating=8&min_play_count=50`

**4. Complex Filter**
> MoM Scenarios, Avg Duration 60+ min, Difficulty 3, Sorted by User Reviews.
> `.../scenarios.html#type=mom&avg_duration=60&difficulty=3&sort=play_count&sort_direction=desc`

**5. Required Content Packs**
> Shows scenarios requiring the "Beyond the Threshold" (BotW) expansion.
> `.../scenarios.html#type=mom&expansions=BotW`
