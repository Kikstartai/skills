# Review

Walk the user through what changed one area at a time, so they can question the design area by area instead of reading one long report.

Pick the areas from the change, usually four to seven, ordered from the contract outward: the interface between layers first (types, function signatures), then each implementation that uses it (server wiring, client wiring, routes), then the supporting parts (stores, tests).

Open with the map: every area as a numbered list, one line each, in that order, so the user sees the whole review before it starts. Then present area 1 in full, in the same message.

After that, one area per turn; never present several at once. On "next", present the following area on the list. An area the user drops comes off the list and is never presented. Each area's message, in plain words, no tables, about 6 to 12 lines:

1. A bold title, "Nth area: <name>", and one sentence on what this part is and whose side of the boundary it sits on (library or application).
2. Three to seven bullets, each naming one part with a link to the exact file and line (`[name](path:line)`) and one plain clause on what it does. No code blocks unless asked.
3. The transport of each read in the area (a server render or a GET route) and of each write.
4. One line comparing it with the reference implementation the user named, if any.
5. If a decision still open in the conversation will change this area, one line on how it lands here.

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
> - [OrdersGrid](apps/web/app/orders/orders-grid.tsx:14) renders the orders table from the hook's rows and columns.
> - [useOrdersFilter](apps/web/app/orders/use-orders-filter.ts:8) binds the library's `useFilteredData` to the orders columns; first rows come from the page's server render.
> - [FilterBar](apps/web/components/filter-bar.tsx:22) keeps the filter in the URL, so each change re-reads through the GET route `/api/orders`.
> - [ProductsGrid](apps/web/app/products/products-grid.tsx:11) does the same for products and shares FilterBar.
>
> Matches Kikstart's useFilteredData, except the filter lives in the URL rather than component state.
> Pending: if paging moves to the server, both grids drop their local slicing.
