# File Naming Convention for Digitized Archival Collections

## Purpose

This document describes a file naming convention for digitized archival collections. Every file name is a unique ID that also says where the physical item is kept: the institution, collection, sub-collection, section, box and item. Anyone holding the digital file can find the original without opening a database, and physical storage can be organized to match the names.

## Scope

This covers the format of a file name, guidelines for each part, the reasoning behind them, and a pattern (regular expression) for checking names. It does not cover file formats, image capture standards or metadata.

## Status

**Proposed.** This convention grew out of Fisk University's work on the Julius Rosenwald Fund Archives, and we have worked to put it into practice in our own collection. We are sharing it so other HBCU libraries and archives can use it, adapt it and tell us what would make it work better for them. Feedback is welcome, especially on the questions under [Ongoing considerations](#ongoing-considerations).

## Last Updated

2026-12-11

---

## 1. The Format

Every file name has six parts, separated by underscores:

```text
institution_collection_subcollection_section_box_item
```

**Example from the Fisk collection:**

```text
fisk_rf_ff_fgr_388_00001
```

| Position | Part | In the example | Meaning | What we use |
|---|---|---|---|---|
| 1 | Institution | `fisk` | Fisk University | lowercase letters; never `xyz` |
| 2 | Collection | `rf` | Julius Rosenwald Fund Archives | lowercase letters; never `xyz` |
| 3 | Sub-collection | `ff` | Fellowship Fund | lowercase letters, or `xyz` if there isn't one |
| 4 | Section | `fgr` | Fellowships Granted | lowercase letters, or `xyz` if there isn't one |
| 5 | Box | `388` | Box 388 | digits, no leading zeros |
| 6 | Item | `00001` | Item 1 in the box | exactly 5 digits, zero-padded |

Read aloud, the example is: Fisk University, Julius Rosenwald Fund Archives, Fellowship Fund, Fellowships Granted, box 388, item 1. In the Fisk portal, that file is the 1939 to 1947 fellowship application of Chess Abernathy Jr.

---

## 2. Guidelines

These are the guidelines we follow at Fisk. They're numbered so they're easy to discuss and refer to, and we expect them to evolve as other institutions try them and share what works.

### Structure

1. We give every file name six parts, separated by five underscores, and keep all six even when a level doesn't apply (see guideline 7).
2. We use underscores as the only separator, with no hyphens, spaces or other punctuation in the name.
3. We end the name right after the five-digit item number.

### Letter codes (parts 1 to 4)

4. We write institution, collection, sub-collection and section codes in lowercase letters `a` to `z`, without capital letters, digits or accented characters.
5. The institution part is the institution's own code.
6. Every name includes a real collection code. Each institution assigns and manages its own collection codes, and we suggest keeping them unique within the institution.
7. When there's no sub-collection or section, we use `xyz` in that position.
8. We treat `xyz` as reserved, so it's never used as a real code at any level.

### Numbers (parts 5 and 6)

9. We write box numbers as plain digits `0` to `9`, without zero-padding: `3`, `28`, `388`, not `003` or `0388`.
10. Box numbers are unique within their collection. Box 12 can exist in two different collections, or at two institutions.
11. We treat box numbers as permanent. Once a file is named, we don't renumber, split or merge its box.
12. Each box holds items from one sub-collection and one section.
13. We write item numbers as exactly five digits, zero-padded: `00001`, `00347`, `12057`.
14. Item numbers are unique within a box.

### Arrangement

15. There's no folder level. We chose this on purpose, because many collections arrived as unfoldered, mixed materials.
16. If an archivist rearranges a collection after it's digitized, we rename the digital files to match. We expect this to be rare, because a collection's arrangement is approved before digitization begins.

---

## 3. Worked Examples

**A collection with every level:**

```text
fisk_rf_ff_fgr_388_00001
```

Fisk University, Julius Rosenwald Fund Archives, Fellowship Fund, Fellowships Granted, box 388, item 1.

**A collection with a sub-collection but no section:**

```text
fisk_rf_sf_xyz_24_00145
```

Fisk University, Julius Rosenwald Fund Archives, School Fund, no section, box 24, item 145. (Illustrative: the box and item numbers are made up.)

**A small collection with no sub-collection and no section:**

```text
myschool_cr_xyz_xyz_4_00001
```

Institution `myschool`, collection `cr`, no sub-collection, no section, box 4, item 1. (Illustrative: these codes stand in for any institution's own.)

**Names that don't follow the convention, and why:**

| Name | Problem |
|---|---|
| `fisk-rf-ff-fgr-388-00001` | Hyphens instead of underscores |
| `Fisk_rf_ff_fgr_388_00001` | Capital letter |
| `fisk_rf_ff_fgr_0388_00001` | Box has a leading zero |
| `fisk_rf_ff_fgr_388_0001` | Item has 4 digits instead of 5 |
| `fisk_rf_ff_388_00001` | Five parts: a missing level needs `xyz` |
| `xyz_rf_ff_fgr_388_00001` | `xyz` can't be the institution |
| `fisk_rf_ff_fgr_388_00001.tif` | Something follows the item number (see [Ongoing considerations](#ongoing-considerations)) |

---

## 4. Why It Works This Way

### Every name is unique

Each part narrows the one before it: an institution's collection, that collection's box, that box's item. Because item numbers are unique within a box and box numbers are unique within a collection, no two files can share a name. A box number or collection code alone isn't unique. The full name is.

### The name is a shelf address

Institution, collection, box and item are enough on their own to find the physical item. Sub-collection and section always follow from the box, because each box holds only one of each. They are there so people can browse and search by how the collection is arranged, not to find the shelf.

### Missing levels use `xyz` instead of being left out

A small collection could simply drop the levels it doesn't have, but that causes three problems:

- **Searches by position stop working.** A search for "the fourth part" would find a section in some names and a box in others.
- **Five-part names become ambiguous.** In `school_cr_abc_4_00001`, is `abc` a sub-collection or a section?
- **Missing parts can't be caught.** If five parts can be correct, a checker can't flag a name that lost a part by mistake.

Every name keeps the same six positions, and `xyz` marks "this level doesn't apply."

### Underscores, lowercase letters and plain digits

- **Underscores** keep each part machine-readable, and they avoid conflicts with how tools such as Omeka's ZipImport module parse characters in file names.
- **Lowercase letters only** means `Fisk` and `fisk` can't become two different codes.
- **Plain ASCII letters and digits** behave the same in every operating system, programming language and storage service.

### A fixed five-digit item number

Padding the item to five digits makes the end of every name predictable and keeps files in order when they are sorted alphabetically. Five digits allow up to 99,999 items in a box.

---

## 5. Codes in Use at Fisk

These are the codes used in the Fisk collection. Other institutions create their own codes for every level except the reserved `xyz`.

| Level | Code | Meaning |
|---|---|---|
| Institution | `fisk` | Fisk University |
| Collection | `rf` | Julius Rosenwald Fund Archives |
| Sub-collection | `sf` | School Fund |
| Sub-collection | `ff` | Fellowship Fund |
| Sub-collection | `admsc` | Administrative Staff and Consultants |
| Sub-collection | `ab` | About (biographical material) |
| Section | `fgr` | Fellowships Granted |

### Creating your own codes

- **Institution:** a short, recognizable code for your institution, such as its short name.
- **Collection:** a code for each collection, unique within your institution. Two institutions can both use `al`: Howard's Alain Locke Papers and Spelman's Audre Lorde Papers could each be `al`, because the institution code tells them apart.
- **Sub-collection and section:** follow the collection's approved arrangement. Keep codes short and avoid ones that read as words with another meaning.
- **Keep a list.** Record every code and its meaning in one place your staff can find. The file names are only as clear as that list.

---

## 6. Checking Names Automatically

### The validation pattern

This regular expression accepts a name only if it follows the format described above:

```text
^(?!xyz_)[a-z]+_(?!xyz_)[a-z]+_[a-z]+_[a-z]+_[1-9][0-9]*_[0-9]{5}(?![\s\S])
```

| Piece | What it checks |
|---|---|
| `^(?!xyz_)[a-z]+_` | Institution: lowercase letters, not `xyz` |
| `(?!xyz_)[a-z]+_` | Collection: lowercase letters, not `xyz` |
| `[a-z]+_` | Sub-collection: lowercase letters (`xyz` allowed) |
| `[a-z]+_` | Section: lowercase letters (`xyz` allowed) |
| `[1-9][0-9]*_` | Box: digits, no leading zero |
| `[0-9]{5}` | Item: exactly five digits |
| `(?![\s\S])` | End of the name: nothing after it |

`[a-z]+` means "lowercase letters up to the next underscore." That's how the pattern handles a four-letter `fisk` and an eight-letter `tuskegee` the same way.

**Choices worth knowing about:**

- `(?!xyz_)` blocks `xyz` as the institution or collection, but still allows a code that only starts with those letters, such as `xyzabc`.
- `(?![\s\S])` is a true end of the name. The more common `$` lets a trailing line break through in PHP, Python and Perl. In PHP, `\z` can be used instead.
- `[0-9]` is used instead of `\d`, because `\d` also matches non-ASCII digits in Python 3 and .NET.

**Tested results:**

| Name | Result |
|---|---|
| `fisk_rf_ff_fgr_388_00001` | Accepted |
| `fisk_rf_sf_xyz_24_00145` | Accepted |
| `myschool_cr_xyz_xyz_4_00001` | Accepted |
| `xyzabc_rf_ff_fgr_388_00001` | Accepted |
| `fisk_rf_ff_fgr_0388_00001` | Rejected: leading zero in the box |
| `fisk_rf_ff_fgr_0_00001` | Rejected: box 0 |
| `xyz_rf_ff_fgr_388_00001` | Rejected: `xyz` as the institution |
| `fisk_xyz_ff_fgr_388_00001` | Rejected: `xyz` as the collection |
| `fisk_rf_ff_fgr_388_00001` followed by a line break | Rejected |
| `fisk_rf_ff_fgr_388_00001.tif` | Rejected: something follows the item |

### What the pattern can't check

A pattern looks at one name at a time. These guidelines need a check against your catalog or list of codes:

- Collection codes are unique within an institution (guideline 6).
- Box numbers are unique within a collection and never change (guidelines 10 and 11).
- Each box holds one sub-collection and one section (guideline 12).
- Item numbers are unique within a box (guideline 14).
- A code is a real, assigned code (guidelines 5 and 8). The pattern only blocks `xyz`.

In short: **the pattern checks the format; the catalog checks uniqueness.**

### Searching by what you know

Because every part sits in a fixed position, a partial pattern finds all files that share what you know. Replace the parts you know with their codes and keep the general pattern for the rest. For example, everything in box 388 of the Fellowship Fund:

```text
^fisk_rf_ff_[a-z]+_388_[0-9]{5}(?![\s\S])
```

### Try it

The [Archive Filename Finder](https://claude.ai/artifact/QE1BdNFtZ642Dfs1RMM4zt) is an interactive demo of the convention:

- **Search:** fill in what you know (school, collection, box and so on) and it builds the search pattern and lists the matching names, each with its location spelled out.
- **Check a batch:** paste a list of file names and it marks each one as passing or rejected, with the reason.

The demo uses a sample catalog. Its institutions and collections are real, but most codes, boxes and item numbers are invented for illustration.

---

## Ongoing Considerations

*These are the questions we haven't settled yet. This is where your experience and feedback would help us most.*

1. **Archival terms.** Should "sub-collection" and "section" use the DACS terms, such as series and subseries, or other names?
2. **Containers that aren't boxes.** How should oversize items, map drawers, flat files, audiovisual media and bound volumes be numbered?
3. **Items with more than one file.** How should a multi-page item, the front and back of a card, or a master file and its access copies be named? Should a suffix be allowed after the item number, and in what format? A suffix would change guideline 3.
4. **File extensions.** Does the convention apply to the name without its extension? Should extensions be lowercase, and which formats should be used? The pattern above currently rejects any extension.
5. **Order of levels.** Can a section exist without a sub-collection, as in `fisk_rf_xyz_fgr_388_00001`? If not, this stricter pattern rejects that case and still allows `sf_xyz` and `xyz_xyz`:

   ```text
   ^(?!xyz_)[a-z]+_(?!xyz_)[a-z]+_(?:xyz_xyz|(?!xyz_)[a-z]+_[a-z]+)_[1-9][0-9]*_[0-9]{5}(?![\s\S])
   ```

6. **Institution codes.** Who keeps a shared list of institution codes, and how are collisions resolved? For example, Tennessee State University and Texas Southern University are both "TSU." Should the code be an institution's short name (`fisk`, `hampton`) or an abbreviation?
7. **Code length.** Should letter codes have a minimum and maximum length? A limit of 8 letters would rule out short names such as `morehouse` (9 letters), so institution codes may need a longer limit than the others.

To share feedback, open an issue in this repository.

---

## Related Documents

| Document | Relationship |
|---|---|
| [Replication Blueprint Overview](overview.md) | Where this convention fits in replicating the platform |
| [ZipImport](../03-modules/zipimport.md) | Importing files into Omeka S |

## Change History

| Version | Date | Change |
|---|---|---|
| 1.0 | 2026-12-11 | First published as a proposed convention |
