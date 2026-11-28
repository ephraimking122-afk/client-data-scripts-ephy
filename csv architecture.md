Overall Program Flow
File Processing Loop: The script reads raw CSV rows using Python's csv module and streams through them line by line until the file ends (handling any number of rows without a fixed limit).

Row-by-Row Dictionary Creation: For each row read from the CSV, the program initializes a fresh dictionary a with target keys:

Python
a = {"id": "", "email": "", "name": "", "unverified": ""}
Sequential Classification: For each raw cell value in a row, the value is trimmed of outer whitespace (.strip()) and passed through a logical if / elif / else routing chain.

2. The First Four Core Definitions (Helper Functions)
is_number_or_id(val)

Purpose: Identifies if a string represents a valid whole number / user ID.

Logic: Takes the cell string, trims whitespace, attempts integer parsing via int(), and verifies numeric type integrity (using numbers.Integral / integer checks). Returns True if it qualifies as an ID, otherwise False.

is_email(val)

Purpose: Identifies email addresses across any provider domain.

Logic: Checks for the presence of the @ symbol and domain structures (. within the domain portion). Splits the string at @ into two parts (local_part and domain_part) to verify that both sides are non-empty and well-formed.

is_name(val)

Purpose: Identifies human full names or display names.

Logic: Checks that the string contains valid name characters (alphabetic letters, spaces, hyphens, apostrophes) and at least one letter, ensuring numeric strings or syntax symbols are excluded.

add_unverified(row, val)

Purpose: Safety net for unmatched, overflow, or messy data.

Logic: If a cell value fails all checks, or if its target column slot in dictionary a is already occupied by a previously classified item in that row, it appends the raw value into row["unverified"] (joining extra items with a pipe |) so no raw data is lost.

3. Row Routing Logic (if / elif / else)
For every cleaned cell value in a row:

IF is_number_or_id(val) and a["id"] is empty 
→
→ Assign to a["id"].

ELIF is_email(val) and a["email"] is empty 
→
→ Assign to a["email"] (lowercase).

ELIF is_name(val) and a["name"] is empty 
→
→ Assign to a["name"] (title case).

ELSE 
→
→ Call add_unverified(a, val) to safely capture unclassified or duplicate data and keep the loop moving forward.

4. CSV Export
Non-empty dictionaries a are accumulated into a list of rows.

A csv.DictWriter uses your clean schema (["id", "email", "name", "unverified"]) to write headers and output all sanitized rows cleanly into the target CSV file.

## CSV Cleaner Architecture — Updated Steps ( the pervious version mostly focused on the founctions )

1. **Import `Path` (done):** Point to your input/output file paths using `Path`.
2. **Create the dictionary:** Set up the dictionary (e.g., `stack`) with keys/buckets for ID, email, name, and unverified so each category can hold its collected values.
3. **Read line by line in a loop:** Open the file and step through the values one by one (`for ... in ...`).
4. **Clean the value:** Strip extra spaces or check for blankness on the current item.
5. **Run the checks one by one (`if / elif / elif / else`):**
   - **`if`** it's an ID/number -> put it in the ID bucket.
   - **`elif`** it's an email -> put it in the email bucket.
   - **`elif`** it's a name -> put it in the name bucket.
   - **`else`** (not any of those three, or unverified) -> put it in the unverified bucket.
6. **Print / output results & save to a new file:** Show the output as you go or at the end, and write the results out to a new file.

{ dictated to gemini notebook}

