# Text-Fabric API: Language Reference
 
Compiled December 2026 from the [official cheatsheet](https://annotation.github.io/text-fabric/tf/cheatsheet.html) and the `Text`, `Locality`, `Search`, search-usage and display-options pages. `T.text()` and search behaviour were checked against the source (commit `ffa490aa`); where it differs from the upstream docs, this reference follows the source.
 
**Reading this document**
 
- `n` is a node (an `int`); `A` is an advanced API object; `TF` is a `Fabric` object.
- `[...]` in a signature means "further arguments, see upstream docs".
- **†** marks a detail (signature, return type or behaviour) that was *not* checked against those pages. Confirm it with `help()` before relying on it.
- Examples use the Hebrew Bible corpus `ETCBC/bhsa`. Feature and type names differ per corpus.
 
## Contents
 
1. [Data model](#1-data-model)
2. [Loading a corpus](#2-loading-a-corpus)
3. [`N`: nodes and canonical order](#3-n-nodes-and-canonical-order)
4. [`F`: node features](#4-f-node-features)
5. [`E`: edge features](#5-e-edge-features)
6. [`L`: locality](#6-l-locality)
7. [`T`: text, sections, structure](#7-t-text-sections-structure)
8. [`S`: low-level search](#8-s-low-level-search)
9. [Search template language](#9-search-template-language)
10. [`C`: computed data](#10-c-computed-data)
11. [`A`: advanced API](#11-a-advanced-api)
12. [`TF`: datasets, volumes, saving](#12-tf-datasets-volumes-saving)
13. [Conversion and interchange](#13-conversion-and-interchange)
14. [Logging](#14-logging)
15. [Command line, apps, annotation](#15-command-line-apps-annotation)
16. [Recipes](#16-recipes)
17. [Pitfalls](#17-pitfalls)
 
---
 
## 1. Data model
 
A Text-Fabric (TF) dataset is an annotated graph over a sequence of textual positions.
 
| Concept | Meaning |
|---|---|
| **Slot** | Atomic textual position (word, sign, character). Slots are nodes `1 .. maxSlot`. |
| **Node** | Any textual object. Non-slot nodes are `maxSlot+1 .. maxNode`. |
| **Node type** | The kind of a node (`word`, `phrase`, `verse`, `book`). Given by feature `otype`. |
| **`oslots`** | Edge feature linking each non-slot node to the slots it occupies. |
| **Node feature** | Mapping node → value (`str` or `int`). |
| **Edge feature** | Directed mapping node → node, optionally with a value per edge. |
| **`otext`** | Optional configuration feature: section levels, structure and text formats. |
 
Embedding is defined by slot sets: `a` embeds `b` when all slots of `b` are slots of `a`. Nodes need not be contiguous, and node types need not nest strictly.
 
### API handles
 
| Handle | Role |
|---|---|
| `A` | Advanced API: loading, display, high-level search, export |
| `N` | Walking and sorting nodes |
| `F` / `Fs()` | Node features |
| `E` / `Es()` | Edge features |
| `L` | Moving to neighbouring nodes |
| `T` | Text, sections, structure |
| `S` | Low-level search |
| `C` / `Cs()` | Precomputed data |
| `TF` | The dataset itself: load, save, convert |
 
---
 
## 2. Loading a corpus
 
### `use()`: the preferred way
 
```python
from tf.app import use
 
A = use("ETCBC/bhsa", hoist=globals())
```
 
`use('org/repo')` fetches (if needed) and loads a corpus, and returns the advanced API.
 
Common keyword arguments †:
 
| Argument | Purpose |
|---|---|
| `version` | Data version, e.g. `"2021"` |
| `checkout` | Which release or commit to use: `"latest"`, `"hot"`, `"local"`, `"clone"` or a tag |
| `mod` | Extra feature modules, e.g. `"org/repo/tf"` |
| `hoist` | Namespace to inject `F`, `L`, `T`, ... into, usually `globals()` |
| `silent` | Verbosity |
 
Without `hoist=`, call it afterwards, or go through `A.api`:
 
```python
A.hoist(globals())
verbs = A.api.F.sp.s("verb")   # access without hoisting †
```
 
### `Fabric`: explicit directories
 
```python
from tf.fabric import Fabric
 
TF = Fabric(locations=dirs, modules=subdirs,
            volume=None, collection=None, silent="auto")
api = TF.load("sp lex gloss")       # space-separated feature names †
api.makeAvailableIn(globals())
```
 
Use `use()` wherever possible. `Fabric` is for local or ad hoc datasets, single volumes and collections.
 
### Managing loaded features
 
| Call | Effect |
|---|---|
| `A.load(features)` | Load extra features through the app |
| `TF.load(features, add=False)` | Load from scratch, or additionally with `add=True` |
| `TF.loadAll(silent="auto")` | Load every loadable feature |
| `TF.ensureLoaded(features)` | Load only what is missing |
| `TF.explore(show=True)` | List features by category, loaded or not |
| `A.isLoaded(features=None)` / `TF.isLoaded(...)` | Report load status |
| `A.footprint()` / `TF.footprint()` | Memory use per feature |
| `TF.ignored` | Features that were overridden by a later module |
| `TF.makeAvailableIn(globals())` | Hoist the core API |
| `A.featureTypes(show=True)` | Which node types each feature is defined for |
 
---
 
## 3. `N`: nodes and canonical order
 
TF imposes one **canonical order** on all nodes, based on slot positions: broadly, earlier before later, and embedders before the nodes they embed. Node numbers do **not** express this order across types.
 
| Member | Result |
|---|---|
| `N.walk()` | Generator over all nodes in canonical order |
| `N.sortNodes(nodes)` | The given nodes, canonically sorted |
| `N.sortKey(n)` | Sort key for one node |
| `N.sortKeyTuple(tup)` | Sort key for a tuple of nodes |
| `N.sortKeyChunk(chunk)` | Sort key for node chunks |
| `N.otypeRank[nodeType]` | Rank of a node type |
 
```python
mixed = (*F.otype.s("phrase")[:5], *F.otype.s("clause")[:5])
ordered = N.sortNodes(mixed)
results = sorted(results, key=N.sortKeyTuple)
```
 
---
 
## 4. `F`: node features
 
Each loaded node feature is an attribute of `F`.
 
| Member | Result |
|---|---|
| `F.fff.v(n)` | Value of feature `fff` on `n`; `None` if absent † |
| `F.fff.s(value)` | All nodes having that value, in canonical order † |
| `F.fff.freqList(nodeTypes=None)` † | `(value, count)` pairs, most frequent first † |
| `F.fff.items()` | Generator of `(node, value)` entries |
| `F.fff.meta` | Feature metadata |
| `Fs("fff")` | Same object as `F.fff`, for variable names |
| `Fall()` | Names of all loaded node features |
 
```python
F.sp.v(1)                              # part of speech of slot 1
verbs = F.sp.s("verb")                 # all nodes with sp == "verb"
F.sp.freqList(nodeTypes={"word"})      # distribution of parts of speech
 
for name in ("sp", "vs", "vt"):
    print(name, Fs(name).v(w))
```
 
### The special feature `otype`
 
| Member | Result |
|---|---|
| `F.otype.v(n)` | Node type of `n` |
| `F.otype.s(nodeType)` | All nodes of that type |
| `F.otype.sInterval(nodeType)` | First and last node number of that type |
| `F.otype.items()` | Generator of `(node, type)` pairs |
| `F.otype.meta` | Metadata |
| `F.otype.maxSlot` | Last slot node |
| `F.otype.maxNode` | Last node |
| `F.otype.slotType` | Name of the slot type |
| `F.otype.all` | Sorted list of all node types |
 
```python
for book in F.otype.s("book"):
    print(T.sectionFromNode(book)[0], len(L.d(book, otype="word")))
```
 
---
 
## 5. `E`: edge features
 
Edges are **directed**. An edge from `n` to `m` is not an edge from `m` to `n`.
 
| Member | Result |
|---|---|
| `E.fff.f(n)` | Edges **from** `n` |
| `E.fff.t(n)` | Edges **to** `n` |
| `E.fff.b(n)` | Edges **from or to** `n` (both directions) |
| `E.fff.freqList(...)` | Frequency list of edge values |
| `E.fff.items()` | Generator of all entries |
| `E.fff.meta` | Metadata |
| `Es("fff")` | Same object as `E.fff`, for variable names |
| `Eall()` | Names of all loaded edge features |
 
Return shape †: for edges without values you get a tuple of nodes; for valued edges, a tuple of `(node, value)` pairs.
 
```python
for m in E.mother.f(clause):                 # unvalued edge
    print(F.otype.v(m))
 
for (verse2, score) in E.crossref.f(verse):  # valued edge (parallels module)
    if score >= 90:
        print(T.sectionFromNode(verse2), score)
```
 
### The special feature `oslots`
 
| Member | Result |
|---|---|
| `E.oslots.s(n)` | The slots linked to node `n` |
| `E.oslots.items()` | Generator of `(node, slots)` entries |
| `E.oslots.meta` | Metadata |
 
---
 
## 6. `L`: locality
 
| Method | Returns | Relation | Order |
|---|---|---|---|
| `L.u(n, otype=None)` | Embedders ("up") | Contain all slots of `n` | Reverse canonical: small before big |
| `L.d(n, otype=None)` | Embeddees ("down") | All their slots lie in `n` | Canonical: big before small |
| `L.i(n, otype=None)` | Intersectors | Share at least one slot with `n` | Canonical |
| `L.p(n, otype=None)` | Previous | End immediately before `n` starts | Reverse canonical |
| `L.n(n, otype=None)` | Next | Start immediately after `n` ends | Canonical |
 
Rules:
 
- The result is **always a tuple**, even with one member.
- `otype` is a node type string or a set of node types.
- `u`, `d` and `i` never include `n` itself, but may include other nodes with exactly the same slots.
- Slots are never embedders. `L.d(slot)` and `L.i(slot)` return `()`.
- These are not restricted to one level: `L.u` yields *all* embedders and `L.d` *all* embedded nodes.
- `L.p` and `L.n` mean slot adjacency, not "previous or next sibling of the same type". Filter with `otype`.
 
```python
verse = L.u(word, otype="verse")[0]
words = L.d(verse, otype="word")
overlap = L.i(sentence, otype="verse")      # verses the sentence touches
nxt = L.n(verse, otype="verse")
nxt_verse = nxt[0] if nxt else None         # guard the corpus boundary
```
 
If a verse and a sentence cover the same words, each appears in `L.d()` of the other.
 
---
 
## 7. `T`: text, sections, structure
 
`T` is built only when the dataset has `otext`. Section and structure functions exist only if `otext` configures them.
 
### 7.1 `T.text()`
 
```python
T.text(nodes, fmt=None, descend=None, func=None, explain=False, **kwargs)
```
 
| Parameter | Meaning |
|---|---|
| `nodes` | One node or any iterable of nodes. **Not sorted for you.** |
| `fmt` | Name of a text format |
| `descend` | `True`: expand to constituents. `False`: do not. `None`: expand unless a type-specific format applies |
| `func` | Custom per-node formatter, `func(n, **kwargs)`, replacing the format's template |
| `explain` | Print how the call is being resolved |
 
Format selection when `fmt` is not given:
 
1. `{nodeType}-default`, if defined (`descend=True` bypasses this);
2. otherwise `text-orig-full`;
3. otherwise nodes are shown as type plus number.
 
An explicit `fmt` always wins and determines the type descended to. An undefined `fmt` logs an error and returns the empty string `""`, not `None`.
 
Step 3 is what the upstream docs describe. Reading the source suggests that a missing `text-orig-full` raises `KeyError` instead (untested).
 
```python
T.text(verse)                              # default format
T.text(verse, fmt="text-trans-plain")      # transliteration without accents
T.text(lex_node)                           # uses lex-default if defined
T.text(lex_node, descend=True)             # text of all its occurrences
T.text(words, func=lambda w: F.lex.v(w) + " ")
T.text(phrase, explain=True)
```
 
**Inspect formats:** `T.formats` (format name → target node type), or `A.showFormats()`.
 
### 7.2 Format syntax (in `otext`)
 
Conventional names follow `what-how-fullness[-modifier]`, though any name is allowed:
 
| Part | Typical values |
|---|---|
| what | `text`, `lex` |
| how | `orig` (original script), `trans` (transliteration), `phono` |
| fullness | `full`, `plain` |
| modifier | `ketiv` (Hebrew) |
 
| Template syntax | Meaning |
|---|---|
| `{letters}{after}` | Interpolate features |
| `{special/normal}` | First feature that has a value |
| `{special/normal:.}` | With literal default `.` |
| `\n`, `\t` | Newline, tab |
| `word#{lex}` | Apply the template to nodes of type `word` |
 
An empty string counts as a value; only a missing value (`None`) falls through. The default fallback is the empty string.
 
### 7.3 Sections (at most three levels)
 
Called *book / chapter / verse* below; actual names are corpus-specific.
 
```python
T.sectionTuple(n, lastSlot=False, fillup=False)
T.sectionFromNode(n, lastSlot=False, lang="en", fillup=False, level=None)
T.nodeFromSection(section, lang="en")
```
 
| Method | Returns |
|---|---|
| `sectionTuple` | Tuple of section **nodes** containing `n` |
| `sectionFromNode` | Tuple of section **labels**, e.g. `("Genesis", 1, 1)` |
| `nodeFromSection` | Node for a 1, 2 or 3 part label tuple, or `None` |
 
- `lastSlot=True` takes the last slot of `n` as reference, which matters for objects crossing section boundaries.
- `fillup=True` completes the tuple to all levels.
- `level=k` keeps only the first `k` labels.
- Chapter and verse labels are `int` or `str`, following the feature's `valueType`.
 
```python
gen = T.nodeFromSection(("Genesis",))
ch  = T.nodeFromSection(("Genesis", 1))
v   = T.nodeFromSection(("Genesis", 1, 1))
```
 
Level-1 helpers are named after the type. In BHSA:
 
```python
T.bookName(n, lang="en")
T.bookNode(name, lang="en")
```
 
`T.languages` lists the available heading languages, taken from features named `book@xx` (ISO 639 codes).
 
### 7.4 Structure (any depth)
 
A **heading** is a tuple of `(nodeType, value)` pairs, e.g. `(("book","Genesis"), ("chapter",3), ("verse",16))`.
 
| Method | Result |
|---|---|
| `T.headingFromNode(n)` | Heading of a structural node |
| `T.nodeFromHeading(head)` | Node for a heading; the **last** one if duplicated |
| `T.structureInfo()` | Print a summary of the configuration |
| `T.structure(node=None)` | Nested tuple below `node`, or of the whole corpus |
| `T.structurePretty(node=None, fullHeading=False)` | The same as an indented string |
| `T.top()` | Top-level structural nodes |
| `T.up(n)` | Parent |
| `T.down(n)` | Children (tuple) |
 
Full mappings: `T.hdFromNd`, `T.ndFromHd`, and `T.hdMult` (duplicate headings).
 
---
 
## 8. `S`: low-level search
 
In notebooks prefer `A.search()` (section 11). Use `S` for plan inspection and incremental fetching.
 
```python
S.search(searchTemplate, limit=None, sets=None, shallow=False,
         silent="auto", here=True)
S.study(searchTemplate, strategy=None, sets=None, shallow=False,
        here=True, silent="auto")
S.showPlan(details=False)
S.fetch(limit=None)
S.count(progress=None, limit=None)
S.glean(tup)
S.relationsLegend()
S.tweakPerformance(silent="auto", **kwargs)
```
 
| Method | Purpose |
|---|---|
| `search` | Study and deliver results |
| `study` | Parse, narrow the search space, build a plan |
| `showPlan` | Show which tuple position matches which template line |
| `fetch` | Deliver results of the last `search` / `study` |
| `count` | Print progress while counting; returns `None`. `progress` is the reporting interval (documented default 100) |
| `glean` | One-line readable rendering of any node tuple |
| `relationsLegend` | List all relational operators, including edge features |
| `tweakPerformance` | Set `yarnRatio`, `tryLimitFrom`, `tryLimitTo`; `None` resets one |
 
**Result shape.** Each result is a tuple with one node per atom line, in template order. Atoms inside quantifiers are not included.
 
**Return type of `search` and `fetch`:**
 
| Situation | Returns |
|---|---|
| `limit=None` (default) | generator |
| positive `limit` | tuple of at most `limit` results |
| `limit=0` or negative | tuple of all results, up to the fail limit |
| `shallow` is truthy | set; `limit` is ignored |
| template has errors | `[]`, or `set()` if `shallow` |
 
These results are **not sorted**; use `sorted(results, key=N.sortKeyTuple)` for canonical order.
 
**`shallow`:**
 
| Value | Result |
|---|---|
| `False` / `0` | Full result tuples |
| `True` / `1` | Set of nodes matching the first atom |
| `n ≥ 2` | Set of tuples truncated to `n` members |
 
From the source (untested): with a one-atom template any truthy `shallow` gives a set of nodes, and `n` should not exceed the number of atoms.
 
**`sets`:** a dict of named node sets, each usable in the template wherever a node type is.
 
```python
long_verses = {v for v in F.otype.s("verse") if len(L.d(v, otype="word")) > 40}
 
S.study("""
lv
  word sp=verb vs=hif
""", sets={"lv": long_verses})
S.showPlan(details=True)
for tup in S.fetch(limit=10):
    print(S.glean(tup))
```
 
A safety "fail limit" (4 × `maxNode`) applies when no positive `limit` is given; exceeding it produces a warning.
 
---
 
## 9. Search template language
 
### 9.1 Line kinds
 
| Line | Form |
|---|---|
| Comment | First non-blank character is `%`, or the line is blank |
| Atom | `[indent] [name:]type features` |
| Atom with operator | `[indent] op [name:]type features` |
| Feature continuation | `features` (indent ignored) |
| Relation | `name1 op name2` (spaces around `op` required) |
| Quantifier | `/without/`, `/where/`, `/have/`, `/with/`, `/or/`, `/-/` |
 
- **Indentation means containment.** Use spaces, never tabs (a tab counts as one character).
- **Siblings are unordered** and need not be adjacent unless an operator says so.
- `type` is a node type, a set name from `sets`, or `.` for any type.
- A bare `name` re-uses an earlier atom: further constraints apply to the same node.
- A comment cannot follow content on the same line.
 
```text
book book=Genesis
  chapter chapter=2
    s:sentence
      vb:word sp=verb
      nn:word sp=subs
vb < nn
```
 
An operator at the start of an atom line relates it to the preceding sibling, or to the parent if it is the first child. An operator alone on a line relates the preceding atom to its parent.
 
```text
sentence
  =: word sp=conj
  <: word sp=verb
  :=
```
 
This reads: the conjunction starts the sentence, the verb follows it immediately, and the verb ends the sentence.
 
### 9.2 Feature conditions
 
Write `name` followed directly by a value specification. Several conditions are separated by spaces and must all hold.
 
| Spec | The feature... |
|---|---|
| `name` | has any value (not `None`) |
| `name#` | has no value (`None`) |
| `name*` | anything; no restriction, but the feature is shown in results |
| `name=a\|b` | has one of these values |
| `name#a\|b` | has none of these values |
| `name>k` | is greater than integer `k` |
| `name<k` | is less than integer `k` |
| `name~regex` | matches a Python regular expression |
 
- No spaces around `= # < > ~ |`, and no quotes around values.
- Escape space, `|` and `\` with `\`; write tab and newline as `\t`, `\n`.
- `<` and `>` work on integer features only; `~` on string features only.
- Unloaded features named in a template are loaded automatically.
 
```text
word sp=verb vs=qal|nif lex~^M
verse
  verse>10
```
 
### 9.3 Relational operators
 
**Node identity and order**
 
| Op | `a op b` is true when |
|---|---|
| `=` | same node |
| `#` | different nodes |
| `<` / `>` | `a` before / after `b` in canonical order |
 
**Slot sets**
 
| Op | Meaning |
|---|---|
| `==` | identical slot sets |
| `##` | different slot sets (may overlap) |
| `&&` | overlap |
| `\|\|` | disjoint |
| `[[` | `a` embeds `b` |
| `]]` | `a` is embedded in `b` |
| `<<` / `>>` | `a` ends before `b` starts / starts after `b` ends |
| `<:` / `:>` | immediately before / immediately after |
| `=:` | start at the same slot |
| `:=` | end at the same slot |
| `::` | same start and same end |
 
**Nearness** (replace `k` with a number)
 
| Op | Meaning |
|---|---|
| `<k:` / `:k>` | adjacent before / after, within `k` slots |
| `=k:` | starts within `k` slots of each other |
| `:k=` | ends within `k` slots of each other |
| `:k:` | both starts and ends within `k` slots |
 
**Comparing feature values of two nodes**
 
| Op | Meaning | If a value is missing |
|---|---|---|
| `.f.` | same value of `f` | false |
| `.f=g.` | `a.f == b.g` | false |
| `.f#g.` | `a.f != b.g` | **true** |
| `.f<g.` / `.f>g.` | integer comparison | false |
| `.f~regex~g.` | equal after removing regex matches | false |
 
**Edge features**
 
| Op | Meaning |
|---|---|
| `-name>` | edge from `a` to `b` |
| `<name-` | edge from `b` to `a` |
| `<name>` | edge in either or both directions |
| `-name=90>`, `<name>95>`, `<name<80-` | the same with a condition on the edge value |
 
```text
c1:clause
c2:clause
c1 -mother> c2
```
 
```text
verse
<crossref>95> verse
```
 
```text
v1:verse
  w1:word sp=verb
v2:verse
  w2:word sp=verb
v1 <: v2
w1 .lex. w2
```
 
### 9.4 Quantifiers
 
A quantifier filters its **parent atom** without adding nodes to the result.
 
**`/without/`**: no match for the sub-template exists.
 
```text
clause
/without/
  phrase function=Subj
/-/
```
 
**`/where/ ... /have/`**: every match of the first part also satisfies the second.
 
```text
clause
/where/
  phrase function=Pred
/have/
  /without/
    word sp#verb
  /-/
/-/
```
 
(Clauses whose predicate phrases contain only verbs. This also accepts clauses with no predicate phrase.)
 
**`/with/ ... /or/`**: at least one alternative matches.
 
```text
clause
/with/
  phrase function=Subj
/or/
  phrase function=Objc
/-/
```
 
Rules:
 
- Place quantifiers directly below the parent atom, its feature lines, or an earlier quantifier of that atom.
- Keywords must have **exactly** the parent's indentation; their bodies the same or deeper.
- Inside a quantifier, `..` names the parent.
- Names do not cross `/or/` branches or quantifier nesting levels. `/have/` may use names from `/where/` that are defined outside nested quantifiers.
- Several quantifiers on one atom all apply. Quantifiers may nest.
 
---
 
## 10. `C`: computed data
 
Precomputed structures; each exposes `.data`. `Call()` lists them and `Cs("name")` fetches one by name.
 
| Component | Contents |
|---|---|
| `C.levels.data` | Statistics per node type |
| `C.order.data` | Nodes in canonical order |
| `C.rank.data` | Rank of each node in that order |
| `C.levUp.data` | Backs `L.u` |
| `C.levDown.data` | Backs `L.d` |
| `C.boundary.data` | Backs `L.p` and `L.n` |
| `C.characters.data` | Character frequencies per text format |
| `C.sections.data["sec1"]`, `["sec2"]` | Section lookup tables |
| `C.sections.data["seqFromNode"]`, `["nodeFromSeq"]` | Heading nodes ↔ sequence numbers (3 levels only) |
| `C.structure.data` | Backs structure functions |
 
Prefer the `L`, `T` and `N` methods over reading these directly.
 
---
 
## 11. `A`: advanced API
 
### 11.1 Information and links
 
| Call | Effect |
|---|---|
| `A.header(allMeta=False)` | Show the colophon |
| `A.showContext(...)` | Show app settings |
| `A.showProvenance(...)` | Provenance of code and data |
| `A.webLink(n, ...)` | Hyperlink to node `n` online |
| `A.flexLink("pages")` / `A.flexLink("tut")` | Links to documentation / tutorial |
| `A.version` | Data version of the corpus |
| `A.specialCharacters()` | Widget with hard-to-type characters |
| `A.showFormats()` | All text formats and definitions |
| `A.dm(markdown)` / `A.dh(html)` | Render Markdown / HTML in a notebook |
 
### 11.2 Search
 
```python
results = A.search(query, silent="auto", sets=None, shallow=False,
                   sort=True, limit=None)
```
 
`A.search()` runs the query, reports the number of results and returns a list in canonical order (a set if `shallow`). `sort` may be `False` or a custom key function. It also configures the display to show the features used in the query.
 
### 11.3 Display
 
| One node | One tuple | Many tuples | Style |
|---|---|---|---|
| `A.plain(n, ...)` | `A.plainTuple(tup, ...)` | `A.table(results, ...)` | Compact text |
| `A.pretty(n, ...)` | `A.prettyTuple(tup, ...)` | `A.show(results, ...)` | Nested structure with features |
 
Also: `A.unravel(n, ...)` converts the graph under a node to a tree, and `A.getCss()` returns the app stylesheet.
 
| Call | Effect |
|---|---|
| `A.displaySetup(**options)` | Set options persistently |
| `A.displayReset(*options)` | Reset named options, or all |
| `A.displayShow(...)` | Show current options |
 
### 11.4 Display options
 
Pass these to a display call, or set them with `displaySetup()`.
 
**Selecting and grouping results**
 
| Option | Default | Meaning |
|---|---|---|
| `start`, `end` | `None` | Slice of results; 1 is the first |
| `condensed` | `False` | Group results inside container nodes |
| `condenseType` | app | Container type, often `verse` |
| `skipCols` | `set()` | Columns to blank (1-based) in `show` / `table` |
| `full` | `False` | Show big objects completely |
 
**Text and labels**
 
| Option | Default | Meaning |
|---|---|---|
| `fmt` | `None` | Text format |
| `withPassage` | `True` | Passage labels; a set of column numbers links those columns |
| `withNodes` | `False` | Show node numbers |
| `withTypes` | `False` | Show node types (not for slots) |
| `prettyTypes` | `False` | Always show types in pretty displays |
| `withLabels` | `True` | Show labels in pretty displays |
| `lineNumbers` | `False` | Source line numbers, if the corpus has them |
 
**Features**
 
| Option | Default | Meaning |
|---|---|---|
| `extraFeatures` | `()` | Extra features to load and show; `"lex:gloss"` reads from the enclosing `lex` node |
| `tupleFeatures` | `()` | `(position, features)` pairs per tuple member |
| `queryFeatures` | `True` | Show features used in the last query |
| `standardFeatures` | `False` | Show the app's standard features |
| `multiFeatures` | `False` | Show every non-empty node feature |
| `suppress` | `set()` | Features never to show |
| `noneValues` | `None`, `NA`, `none`, `unknown` | Values treated as empty; keep `None` in a custom set |
 
**Highlighting and layout**
 
| Option | Default | Meaning |
|---|---|---|
| `highlights` | `{}` | Set of nodes, or node → CSS colour; overrides `colorMap` |
| `colorMap` | `None` | Tuple position → CSS colour |
| `edgeHighlights` | none | Edge feature → set or colour map of `(from, to)` pairs |
| `edgeFeatures` | app | Edge features shown in pretty displays |
| `showEdges` | `True` | Show selected edges |
| `baseTypes` | app | Lowest types in pretty displays |
| `hiddenTypes` | app | Types whose boxes are omitted (content remains) |
| `hideTypes` | `True` | Whether `hiddenTypes` takes effect |
| `plainGaps` | `True` | Mark gaps in plain displays |
| `showGraphics` | `True` | Include associated graphics |
| `showMath` | `False` | Interpret `$` as TeX delimiters |
 
```python
A.table(results, start=1, end=20, fmt="text-trans-plain")
A.show(results, condensed=True, condenseType="verse",
       colorMap={1: "gold", 2: "lightgreen"})
A.pretty(verse, highlights={w1: "pink", w2: ""}, withNodes=True)
```
 
### 11.5 Sections and structure as strings
 
| Call | Effect |
|---|---|
| `A.nodeFromSectionStr(...)` | Section heading string → node |
| `A.sectionStrFromNode(...)` | Node → section heading string |
| `A.structureStrFromNode(...)` | Node → structure heading string |
 
### 11.6 Export
 
```python
A.export(results, ...)   # tab-separated data for Excel
A.exportPandas()         # whole dataset as a pandas DataFrame
```
 
† `A.export(results, toDir=..., toFile="results.tsv")` writes a UTF-16 tab-separated file with one row per node in each result.
 
---
 
## 12. `TF`: datasets, volumes, saving
 
### 12.1 Saving features
 
```python
TF.save(nodeFeatures={}, edgeFeatures={}, metaData={}, ...)
```
 
† Expected shapes, with `location=` and `module=` choosing the output directory:
 
```python
nodeFeatures = {"wordlen": {w: len(F.g_cons.v(w)) for w in F.otype.s("word")}}
edgeFeatures = {"link": {n1: {n2, n3}}}          # or {n1: {n2: value}}
metaData = {
    "": {"author": "me"},                        # applies to all features
    "wordlen": {"valueType": "int", "description": "consonant count"},
    "link": {"valueType": "str", "edgeValues": False},
}
TF.save(nodeFeatures=nodeFeatures, edgeFeatures=edgeFeatures,
        metaData=metaData, location="out", module="1.0")
```
 
### 12.2 Volumes and collections
 
A *work* can be split into volumes, and volumes recombined into collections.
 
| On a loaded dataset | Standalone (`from tf.volumes import ...`) | Effect |
|---|---|---|
| `TF.getVolumes()` / `A.getVolumes()` | `getVolumes(volumeDir)` | List volumes |
| `TF.extract(volumes, ...)` / `A.extract(...)` | `extract(work, volumes, ...)` | Extract volumes |
| `TF.collect(volumes, ...)` / `A.collect(...)` | `collect(volumes, work, ...)` | Build a collection |
 
Load one with `Fabric(..., volume=...)` or `Fabric(..., collection=...)`.
 
### 12.3 Dataset operations
 
```python
from tf.dataset import modify, Versions
 
modify(source, target, ...)       # derive a new dataset
Versions(api, va, vb, slotMap)    # extend a slot mapping to a node mapping
```
 
### 12.4 Publishing, zipping, cache
 
| Call | Effect |
|---|---|
| `A.publishRelease(increase, message=None, description=None, ...)` | Commit, tag, release and attach zipped data |
| `A.zipAll()` | Write `complete.zip` |
| `from tf.app import collect; collect(backend, org, repo)` | Same, from a GitHub clone |
| `TF.clearCache()` | Remove compiled data |
| `from tf.clean import clean; clean()` | Remove compiled data |
| `TF.version` | Text-Fabric version |
 
Note that `tf.app.collect` and `tf.volumes.collect` are different functions with the same name.
 
---
 
## 13. Conversion and interchange
 
### 13.1 Custom node sets
 
```python
from tf.lib import readSets, writeSets
 
writeSets({"lv": long_verses}, "sets.tfx")
sets = readSets("sets.tfx")
A.search("lv", sets=sets)
```
 
### 13.2 MQL
 
```python
TF.exportMQL(mqlDb, exportDir=None)    # also A.exportMQL(...)
 
from tf.convert.mql import importMQL
TF = importMQL(mqlFile, saveDir)
```
 
### 13.3 Walker conversion (structured source → TF)
 
```python
from tf.convert.walker import CV
cv = CV(TF)
```
 
† Outline of a typical converter:
 
```python
TF = Fabric(locations="out")
cv = CV(TF)
 
def director(cv):
    s = cv.node("sentence")
    for token in "in the beginning".split():
        w = cv.slot()
        cv.feature(w, form=token)
    cv.terminate(s)
 
cv.walk(
    director,
    slotType="word",
    otext={"fmt:text-orig-full": "{form} "},
    generic={"name": "demo"},
    intFeatures=set(),
    featureMeta={"form": {"description": "word form"}},
)
```
 
### 13.4 External annotation tools and raw dumps
 
```python
from tf.convert.recorder import Recorder
Recorder()    # produce annotatable plain text, then import annotations
 
from tf.convert.tf import explode
explode(inLocation, outLocation)   # feature files → plain data files
```
 
The cheatsheet prints the first import as `convert.recorder`; the module is documented as `tf.convert.recorder`.
 
---
 
## 14. Logging
 
These work on both `A` and `TF`.
 
| Member | Effect |
|---|---|
| `info(msg, tm=True, nl=True, ...)` | Informational message |
| `warning(msg, tm=True, nl=True, ...)` | Warning |
| `error(msg, tm=True, nl=True, ...)` | Error |
| `indent(level=None, reset=False)` | Set indentation and timing of later messages |
| `isSilent()` | Report verbosity |
| `setSilent(silent)` | Set verbosity |
| `silentOn(deep=False)` / `silentOff()` | Quiet / talkative |
| `banner` | Program banner |
 
`tm` adds elapsed time and `nl` a newline.
 
```python
A.indent(reset=True)
A.info("counting")
# ... work ...
A.info("done")
```
 
---
 
## 15. Command line, apps, annotation
 
| Command | Effect |
|---|---|
| `tf org/repo` | Start the local TF browser |
| `tf org/repo --tool=ner` | Browser with the named-entity annotation tool |
| `tf-zip org/repo` | Zip a dataset for a release |
| `tf-zipall` | Zip the dataset in the current directory with all modules, latest version only |
| `tf-nbconvert inDir outDir` | Convert notebooks to HTML |
| `tf-make dataset client ship` | Build and publish a static layered-search site |
| `tf-make dataset serve` | Serve those search interfaces locally |
 
**Named entities in a notebook:** `NE = A.makeNer()`.
 
**App development**
 
| Item | Purpose |
|---|---|
| `app/config.yaml` | App settings |
| `A.reuse()` | Reload configuration |
| `from tf.advanced.find import loadModule` then `loadModule("mmm", *args)` | Load a supporting module |
 
---
 
## 16. Recipes
 
**Explore an unfamiliar corpus**
 
```python
print(F.otype.slotType, F.otype.maxSlot, F.otype.maxNode)
for t in F.otype.all:
    lo, hi = F.otype.sInterval(t)
    print(t, hi - lo + 1)
print(Fall()); print(Eall()); print(T.formats)
A.featureTypes()
```
 
**Print a chapter**
 
```python
ch = T.nodeFromSection(("Genesis", 1))
for v in L.d(ch, otype="verse"):
    print(T.sectionFromNode(v)[2], T.text(v))
```
 
**Lexeme frequencies in one book**
 
```python
from collections import Counter
 
book = T.nodeFromSection(("Ruth",))
freq = Counter(F.lex.v(w) for w in L.d(book, otype="word"))
print(freq.most_common(10))
```
 
**Search, inspect, process**
 
```python
results = A.search("""
clause
  phrase function=Pred
    word sp=verb vs=qal
""")
A.table(results, end=10)
for (clause, phrase, word) in results:
    ref = T.sectionFromNode(word)
```
 
**Context around a word**
 
```python
def window(w, size=3):
    lo = max(1, w - size)
    hi = min(F.otype.maxSlot, w + size)
    return T.text(range(lo, hi + 1))
```
 
---
 
## 17. Pitfalls
 
| Pitfall | Remedy |
|---|---|
| `L.u(n, otype=...)` used as a node | Index it, after checking it is not empty |
| Assuming node numbers follow text order across types | Use `N.sortNodes` |
| `T.text()` on an unsorted collection | Sort first |
| Empty text with a type-targeted format | The format's target type is larger than your node; use `explain=True` |
| Expecting template siblings to be ordered | Add `<`, `<<` or `<:` |
| `<` used where slot order is meant | `<` is canonical order; `<<` is "entirely before" |
| Tabs in templates | Indent with spaces |
| Spaces around `=` in feature specs | Write `sp=verb` |
| `len()` on `S.search()` output without `limit` | It is a generator: use `tuple()` first, or `S.count()` |
| Expecting `S.search()` results to be sorted | Use `A.search()` or `N.sortKeyTuple` |
| Testing `T.text()` for `None` on a bad format | It returns `""` |
| Calling `S.results()` (shown in upstream docstrings) | Use `S.fetch()` |
| `.f#g.` matching nodes without values | Add feature conditions on both atoms |
| Hard-coding BHSA names for other corpora | Check `F.otype.all`, `Fall()`, `T.formats` |
 
