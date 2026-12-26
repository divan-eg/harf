# harf against Unicode's BidiCharacterTest, and why the number is not comparable

If you run harf's `harf_reorder()` against Unicode's `BidiCharacterTest.txt` and
compare visual order, you get **15,818 mismatches out of 91,610 cases**. That
number is real, reproducible, and almost entirely about things harf does not
claim to do. Read this before quoting it.

## What the file contains that harf does not do

- **Right-to-left scripts other than Arabic.** 15,804 of the mismatching cases
  contain Hebrew, Syriac, Thaana, NKo or another right-to-left script. harf's
  bidi classes are Arabic (R), Latin (L), digits (EN) and everything else
  (neutral); a Hebrew letter is not a strong right-to-left character to harf,
  by design, because this is an Arabic shaping library.
- **Deeply nested brackets.** Most of the rest are cases built from runs of
  sixty or more nested parentheses, past the eight-deep stack the bracket
  pairing carries. Raising the stack to 32 changed the count by zero, which is
  how you can tell the failures are deeper than any fixed stack a library this
  size would carry.
- **Explicit embedding and isolate codes** (LRE, RLE, PDF, LRI, RLI, FSI, PDI),
  which harf does not implement and README says so.

Restricted to cases whose right-to-left text is Arabic, harf is **1,488
mismatches of 17,404** (8.6%), and all but four of those are the nested-bracket
runs and three number-with-space cases.

## How the number was produced

The kit's bidi runner writes one line per case, `rtl` or `ltr` then the code
points in hex, and reads the visual order back as hex. harf exposes no levels,
so it is measured on order, with the runner allowing the bracket glyphs such an
engine mirrors. The engine is this program, built against a harf checkout:

```sh
cc -std=c99 -O2 -I../harf/src -o engines/harf_bidi engines/harf.c \
   ../harf/src/harf.c ../harf/src/harf_tables.c
```

```c
/* engines/harf.c - the bidi conformance engine for harf. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "harf.h"

#define MAX_CPS 512

int main(int argc, char **argv)
{
    char line[16384];

    if (argc > 1 && strcmp(argv[1], "--version") == 0) {
        printf("harf %s\n", harf_version());
        return 0;
    }
    while (fgets(line, sizeof(line), stdin) != NULL) {
        char dir[8];
        char *p = line;
        uint32_t in[MAX_CPS];
        uint32_t out[MAX_CPS];
        size_t n = 0;
        size_t outn = 0;
        size_t i;
        int rtl;

        if (sscanf(p, "%7s", dir) != 1) {
            continue;
        }
        rtl = strcmp(dir, "rtl") == 0;
        p += strlen(dir);
        while (n < MAX_CPS) {
            while (*p == ' ' || *p == '\t' || *p == '\r' || *p == '\n') {
                p++;
            }
            if (*p == '\0') {
                break;
            }
            in[n++] = (uint32_t)strtoul(p, &p, 16);
        }
        if (harf_reorder(in, n, rtl, out, MAX_CPS, &outn) != HARF_OK) {
            printf("UNSUPPORTED\n");
            continue;
        }
        for (i = 0; i < outn; i++) {
            printf("%04X%s", out[i], i + 1 == outn ? "" : " ");
        }
        printf("\n");
    }
    return 0;
}
```

Add it to `ENGINES` in the kit's `bidi/run_conformance.py` with `"mode":
"order"`, then `python3 bidi/run_conformance.py`. The runner refuses to write a
table when an engine cannot run, so install the other engines first.

## What the measurement did change

Two real defects came out of it and are fixed:

- **Combining marks (rule W1).** A mark after a bracket was resolved as a
  neutral and reversed to the other end of the line. Marks now take the level
  of the character before them, applied after the bracket pairing so a mark
  that follows a bracket takes the direction the bracket was resolved to.
- **Bracket and mirror tables.** U+2329/U+232A and the CJK corner brackets
  U+3008..U+3011 are now paired and mirrored, since the file uses them.

Neither moved the headline count much, which is the point: the count is not
measuring what it looks like it is measuring.

## If you want a number worth publishing

Scope it in the heading, not in a footnote: "harf, on the 17,404 cases whose
right-to-left text is Arabic, and with bracket nesting no deeper than eight".
Anything shorter will be quoted without its scope.
