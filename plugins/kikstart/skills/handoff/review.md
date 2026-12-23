# Review

Walk the user through what changed one area at a time, so they can question the design area by area instead of reading one long report.

Pick the areas from the change, usually four to seven, ordered from the contract outward: the interface between layers first (types, function signatures), then each implementation that uses it (server wiring, client wiring, routes), then the supporting parts (stores, tests).

Open with one sentence on why the review is happening: the work has landed (or is finished on its branch, when `deliver` ran alone), the user hasn't seen the code, this is their chance to question it before it is pushed, and they can stop at any time.

Then give the map: every area as a numbered list, one line each, in that order, so the user sees the whole review before it starts. Then present area 1 in full, in the same message.

After that, one area per turn; never present several at once. On "next", present the following area on the list. An area the user drops comes off the list and is never presented. Each area's message, in plain words, no tables, about 6 to 12 lines:

1. A bold title, "Nth area: <name>", and one sentence on what this part is and whose side of the boundary it sits on (library or application).
2. One to three design choices worth the user's judgement, as a numbered list: what was chosen, what it costs, and whether you would keep it and why. If the area has none, say so in one line; never invent one.
3. Up to five bullets, only the parts needed to follow those choices, each with a link to the exact file and line (`[name](path:line)`) and one plain clause on what it does. No code blocks unless asked.
4. Only if the area has reads or writes: the transport of each read (such as a server render, a GET route or a direct call from the browser) and of each write.
5. One line comparing it with the reference implementation the user named, if any.
6. If a decision still open in the conversation will change this area, one line on how it lands here.

Check every fact against the code before stating it; one you can't check, say so. Never close with "shall I go on?": the user says "next" when ready. When the user questions an area, stay on it until it is settled: answer, recommend, and record any agreed change in a running list. Move on only on "next".

When the areas are done, or the user asks to build, recap the agreed changes as a numbered list and offer to hand them off as one brief.

An example map, from a filter-grid review:

> 1. **Filter contract**: the library's filter types and the `useFilteredData` signature.
> 2. **Server reads**: the page's server render and the GET route `/api/orders`.
> 3. **Client grids**: the orders and products grids that show the filtered rows.
> 4. **URL state**: the filter bar that keeps the filter in the query string.
> 5. **Tests**: the hook's unit tests and the grid journey.

An example area, from the same review:

> **Third area: client grids.** The grid components that show the filtered rows in the browser; application side, consuming the library's filter hook.
>
> 1. **The filter lives in the URL, not in component state.** A filtered view can be shared and survives a reload, but every filter change waits for a request. I'd keep it: people send each other these views.
> 2. **Each grid has its own hook file.** Adding a grid means one more small file, but its columns stay typed. I'd keep it while there are only two grids.
>
> The parts behind these:
>
> - [FilterBar](apps/web/components/filter-bar.tsx:22) writes the filter to the URL; both grids share it.
> - [useOrdersFilter](apps/web/app/orders/use-orders-filter.ts:8) binds the library's `useFilteredData` to the orders columns.
> - [OrdersGrid](apps/web/app/orders/orders-grid.tsx:14) renders the orders table from the hook's rows and columns.
>
> Reads: the first rows come from the page's server render, and each filter change reads through the GET route `/api/orders`.
> Matches Kikstart's useFilteredData, except the filter lives in the URL rather than component state.
> Pending: if paging moves to the server, both grids drop their local slicing.
