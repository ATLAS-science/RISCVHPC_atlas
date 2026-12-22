# RISC-V HPC Authors Atlas

**Open the atlas: https://atlas-science.github.io/RISCVHPC_atlas/**

A map of the people of **RISC-V HPC, the International Workshop on RISC-V for HPC**: a workshop on using the open RISC-V processor design in supercomputers.

- Every circle is a person who wrote a paper or gave a talk at RISC-V HPC.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's RISC-V HPC papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

RISC-V HPC has its own organizers and programme committee, but it met together with bigger conferences
(its *hosts*). It began in 2023 with ISC in Hamburg and has met three times a year since: with HPC Asia in January, ISC in the spring and SC in November.

| Host | Conference | Years |
|---|---|---|
| ISC | The International Supercomputing Conference | 2023-2025 |
| SC | The International Conference for High Performance Computing, Networking, Storage and Analysis | 2023-2025 |
| HPC Asia | The International Conference on High Performance Computing in Asia-Pacific Region | 2024 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the RISC-V HPC galaxy
lies partly inside each host galaxy that is already in the joint atlas, as much as its share of the editions
held there.

## What is inside

The papers and talks of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the
current build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp, which gives every author an id of their own: the workshop's own proceedings, or its
  part of a book shared with other workshops (found by the pages of the book's table of contents).
- **Talks** (keynotes, invited and lightning talks, panels) and some papers come from the programme pages of
  the workshop and of its host. They are shown with a label and counted apart from the papers.
- **Not complete yet**: the editions at HPC Asia (2024-2026) and at ISC and SC 2026, the talks of several years, and the session chairs.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: edition, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each edition, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
