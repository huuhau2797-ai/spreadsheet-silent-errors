# Spreadsheet Silent Errors

Spreadsheets fail quietly: formulas compute, totals display, and the numbers are wrong. Each error below was found in real quantity and budget tables. The pattern is constant — the file looks healthy because nothing reports an error.

## The errors

1. **Stale cached values.** The file stores the last computed value beside each formula. Edit the file with a script and the cached values can lag the formulas, so readers see old numbers under new formulas. Defense: force recalculation in the original application, or read cached values and recompute independently before trusting either.
2. **Inserted rows escape the total range.** Insert a row at the edge of a subtotal range and the range may not grow to include it. The subtotal still computes — over fewer rows. Defense: derive the expected range from the section structure independently, then compare with the formula's range. Never read the range from the formula you are checking.
3. **Parent sections not widened.** Inserting a detail row must widen every ancestor section's total range, not only the leaf section. Defense: after any insertion, sweep all ancestor ranges.
4. **Formula references not shifted.** Insert rows and references in notes, labels and other sheets may still point at the old rows. Defense: search the whole workbook for references to shifted rows, in formulas and in text.
5. **New rows inherit hidden state.** A row created from a hidden or collapsed template row stays hidden. The data exists; nobody sees it; totals may or may not include it. Defense: check hidden and collapsed flags on every created row.
6. **Heading rows inside data lists.** A section heading with no unit can slip into a detail list built by name matching. Defense: classify rows by structure — unit present, formula present — before building any operation list.
7. **Cached-value checks that stop at column Z.** A verification script scanning only the first 26 columns misses everything beyond. Defense: scan to the actual last column of the file.
8. **Formula stored without its leading equals sign**, cells written out of column order, sheet references pointing at deleted sheets, missing namespace declarations — script-written xlsx files can open in one application and corrupt in another. Defense: after scripted edits, open the file in the original application as the final check, and scan the raw XML for these forms.
9. **Images drift on re-save.** Saving a workbook with images through a different application can silently move image anchors. Defense: compare anchors by image identity after every re-save.
10. **Rounded display, unrounded value — or the reverse.** A cell displaying 18.75 may hold 18.745, or hold exactly 18.75 where the formula gives 18.745. Defense: state formula values exactly and label rounding where the table rounds.

## The standing checks

- Recompute load-bearing totals from detail rows, independently of the sheet's own formulas.
- Read values back after every scripted write, cell by cell for the edited range.
- Compare two files in the same reading mode; mixing cached and recalculated values manufactures differences.
- Keep the old version until the new one passes every check, then replace.
