# T20 World Cup Player Analytics & Squad Selector

Interactive Power BI dashboard for analyzing player performance stats and building a custom "Final 11" squad, built for the Men's T20 World Cup.

## Objective
Go beyond a static stats table — let the user filter players by role, compare them on the metrics that matter for that role, and assemble a full playing XI with a live team-performance summary.

## Tools
Power BI (bookmarks/tabs for role switching, interactive selection table, custom measures for team aggregation)

## What's in the dashboard

**Player Analysis tab**
- Players segmented into role-based categories: Power Hitters/Openers, Anchors, Finishers, All Rounders, Specialist Fast Bowlers
- For Power Hitters: a ranked table (Runs, Balls Faced, Strike Rate, Batting Average, Boundary %) — e.g. Jos Buttler (225 runs, 144.23 SR, 45.00 avg) and Kusal Mendis (223 runs, 142.95 SR) lead the group
- Supporting trend charts for batting average, balls faced, strike rate, and boundary % per player
- A Strike Rate vs. Batting Average scatter plot, bubble-sized by boundary %, to spot players who are both consistent and explosive in one view (Rilee Rossouw and Quinton de Kock stand out on strike rate; Alex Hales and Jos Buttler on batting average)

**Final 11 tab**
- Searchable, checkbox-driven player picker covering the full player pool (60+ players)
- Each selected player shows role, batting/bowling style, and key averages inline
- Custom batting order field so the selected XI can be sequenced
- A live Team Performance summary bar that recalculates as players are added/removed — e.g. one sample XI returned a team batting average of 39.60, strike rate of 154.54, bowling average of 14.12, and dot-ball % of 41.15%

## Key findings
- The role-based segmentation (rather than one flat leaderboard) made it much easier to compare like-for-like players — a strike-rate leader among finishers isn't the same comparison as among anchors
- Building the live squad-performance recalculation was the most technically interesting part — it required DAX measures that respond dynamically to which player checkboxes are selected

## Files
- `t20_player_analytics.pbix`
- Screenshots included in this folder
