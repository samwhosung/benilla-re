# collision: sweep

The sweep of the whole volume along a move: the band rule that keeps the faces touching within
1/720 of the first contact, the sweep itself, the bound on the list its callers hold, and the
hover drop. The geometry each face uses, the volume, its prisms and the distance to a facet, is
`collision/contact`, whose code in the resolution layer holds these three functions:
`0x632280`, `0x632a30` and `0x632ba0`.

Nothing outside collision calls this code; the resolvers reach it.

Roots: none.

## Bevel contacts and the band

`0x632280(list, dir, len, s, planes, V, idx, hit, out, count, best)`, on a `CMovement`, runs the
four bevels (planes 5 to 8, triangles from index byte 20). A bevel is leading when s·n > 0 or NaN;
`0x632460` builds its prism and `0x632700` searches it with the cap len. A face finding a facet at
t joins the contact list by the band rule, which `0x632ba0` applies to the box faces too. With
b = *best, in order:

| test | effect |
|---|---|
| t < b − 1/720 | the list becomes this face's plane alone |
| else t < b + 1/720 | the plane is appended |
| then t < b | *best = t; with more than one entry, the last and the first swap |

The tests are at 53 bits; a NaN changes nothing. The list holds the volume's own face planes;
the facet is known only by hit. Nothing bounds the count (Contact list bound).

Addresses: `0x632280`, `0x632460`, `0x632700`, `0x6322ff`, `0x632311`, `0x63235f`, `0x632396`, `0x6323d3`, `0x6323eb`
Confidence: verified
Proof: one
Test: `collision::candidate_collect_difftest`

`ret 0x2c`. The faces are planes + 0x50 onward, stepping 16, with the index bytes from +0x14,
stepping 3. The leading test is (n.z·s.z + n.x·s.x) + n.y·s.y against 0.0 with `test ah,0x41; jnp`
(`0x6322ff`), skipping below or equal. `0x632311` builds the prism; `0x63234d` passes the face
index + 5 and len, reloaded for each face. `0x63235f fsub [0x80dfec]; fcomp t; test ah,0x41; jne`
resets the list only when b − 1/720 > t; `0x632396` appends only when b + 1/720 > t; `0x6323d3
fcomp b; test ah,5; jp` updates only when t < b; `0x6323eb` swaps entry count − 1 with entry 0.
hit ends as the index stored by the last face that found anything, not always the nearest facet.

## Earliest contact sweep

`0x632ba0(list, dir, len, hit, out, count, dist, pos)` sweeps a `CMovement`'s volume from pos
(+0x10 when null) along the unit vector dir for len. It returns in dist the travel to the first
contact, and in out and count the leading faces that touch within 1/720 of it, by these steps. A
NaN len sweeps 1/36, finds nothing and returns a NaN dist.

| step | effect |
|---|---|
| 1 | count = 0; when abs(len) < 2^−20: dist = 0, hit = the list's count, return 1 |
| 2 | H = +0xb4; three quarters of it for a swimmer (0x200000) sweeping `0xc4e564` |
| 3 | else, with flags 0x2000 and 0x40000000: drop D by `0x632a30` (failure returns 0); H + D, pos.z − D |
| 4 | s = dir · max(len, 1/36) |
| 5 | the volume `0x631be0(pos, H)` |
| 6 | when pos is null: `0x631e70(s)`; failure: dist = 0, return 0 |
| 7 | hit = the list's count, best = len; the bevels by `0x632280` |
| 8 | box faces 0 to 4 with s·n > 0 or NaN: prism `0x632f80`, `0x632700` with cap len, the band rule |
| 9 | dist = best, or 0 when best < 1/720; return 1 |

Addresses: `0x632ba0`, `0x632a30`, `0x631be0`, `0x631e70`, `0x632280`, `0x632f80`, `0x632700`, `0xc4e564`, `0x632bb3`, `0x632bc9`, `0x632c64`, `0x632c6f`, `0x632c7a`, `0x632cba`, `0x632d07`, `0x632d29`, `0x632d60`, `0x632d74`, `0x632ddd`, `0x632e10`, `0x632f3d`
Confidence: verified
Proof: one
Test: `collision::earliest_contact_difftest`

`ret 0x20`. `0x632bb3` compares abs(len) with 9.5367432·10⁻⁷, `test ah,5; jp` continuing above, at or
NaN. `0x632c64 cmp ebx,0xc4e564` gates `0x632c6f fmul [0.75]` (0x3f400000) under 0x200000;
`0x632c7a test ah,0x20` and `test eax,0x40000000` gate the drop, called with D = 1.0. `0x632cba
fcomp [1/36]` (0x3ce38e39), `test ah,0x41; jne`, takes 1/36 for len below, equal or NaN; s keeps
the factor on the stack for its three products, each stored as a float. Unfloored len is best
(`0x632bc9`), the bevels' len (`0x632d60`) and each cap (`0x632e10`). `0x632d07` builds the
volume, `0x632d29` gathers, `0x632d74` runs the bevels. The box loop's leading test `0x632ddd`
matches the bevels'. `0x632f3d` compares best with 1/720, `test ah,5; jp`, storing 0.0 only below.
That 0x200000, 0x2000 and 0x40000000 are swimming, falling and hover is inferred from their other
readers.

## Contact list bound

Every caller holds the contact list as seven planes, and neither `0x632280` nor `0x632ba0` bounds
its count; a leading face stores at most one plane. With s finite, at most six faces lead: two sides
and four bevels when s.z < 0, four when s.z = 0, five when s.z > 0, so the seventh plane is never
written. A NaN in s, or ∞ meeting 0 or ∞ in s·n, makes a face lead: with len = +∞ every face, and a
facet all reach within the band, as the test's, gives nine planes. An infinite dir with a finite len
also stores; a NaN dir or len stores nothing. Planes eight and nine land in the caller's frame:

| caller | list | the eighth and ninth planes land on |
|---|---|---|
| `0x632a30` | ebp−0x1b8, `0x632a45` | volume planes 0 and 1; only the four bevels store here |
| `0x6343b0` | ebp−0xc4, `0x634583` | the box `0x6373b0` writes and the start of its copy, both read before the sweep |
| `0x634640` | ebp−0xc0, `0x634690` | ebp−0x50 to ebp−0x34, temporaries each written before it is read |
| `0x6351a0` | ebp−0x8c, `0x6351de` | its dir at ebp−0x1c, which the sweep reads, then ebp−0x10 to the facet index at ebp−0x4, and the saved ebp |
| `0x636100` | ebp−0xc8, `0x636124` | ebp−0x58 to ebp−0x50, operands `0x635c00` is given after they are written, the fifth sweep's dir at ebp−0x4c, the saved start's x and y at ebp−0x40 |
| `0x6367b0` | ebp−0x15c, `0x6367ef` | the out slots of `0x635c00` and `0x635d80`, each written by its call |

Addresses: `0x632280`, `0x632ba0`, `0x6376a0`, `0x6323a6`, `0x63243b`, `0x632bbc`, `0x632e8f`, `0x632e34`, `0x632f28`, `0x6322ff`, `0x632ddd`, `0x6329e0`, `0x632a30`, `0x6343b0`, `0x634640`, `0x6351a0`, `0x636100`, `0x6367b0`, `0x6365c0`
Confidence: verified
Proof: one
Test: `collision::earliest_contact_ties_difftest`

The appends `0x6323a6` and `0x632e8f` store at out + 16·count and increment it with no compare;
`0x63243b cmp ebx,0x4` and `0x632f28 cmp edi,0x5` bound the faces, not the count, which
`0x632bbc` clears. The lead tests `0x6322ff` and `0x632ddd` take s·n > 0 or NaN. Products of two
floats are exact at 53 bits and one rounded sum keeps its sign: sides 0 and 1 need −s.x > 0 and
s.x > 0, bevels 5 and 6 together −b·s.z > a·|s.x|, the top s.z > 0; at s.z = 0 each bevel pair
is exclusive. Every normal has a zero component. A finite len keeps best finite, so an infinite
dir stores (two planes in the emulator); a NaN dir makes every distance NaN (`0x6329e0`), and a
NaN len leaves best NaN, failing every band test. Each caller fills its list with `0x6376a0`
seven times from the address in the table and passes it at every call: sixteen to `0x632ba0`
and two to `0x632280`, by an e8/e9 scan at every offset of .text, no stored address (control:
`0x632700`'s two callers). `0x632e34` reloads the dir pointer per box face; `0x6365c0` writes
the saved start back to +0x10.

## Hover drop

`0x632a30(list, D, pos)` measures how far the volume at pos (+0x10 when null) can drop straight
down, up to its cap of 1 yard. It builds the volume of height +0xb4 with `0x631be0`, gathers for
the move (0, 0, −1) when pos is null (failure stores 0 in D and returns 0), and runs `0x632280` with
direction and sweep (0, 0, −1), cap 1.0 and D as the best, keeping the contact planes in a local
list. Only the four bevels can face downward. A D below 1/720 becomes 0. Returns 1. `0x632ba0`
calls it with D = 1.0.

Addresses: `0x632a30`, `0x631be0`, `0x631e70`, `0x632280`, `0x632acc`, `0x632af6`, `0x632b17`, `0x632b23`, `0x632b6c`, `0x632b73`
Confidence: verified
Proof: one
Test: `collision::step_up_difftest`

`ret 0xc`, the list, the float pointer D and the position. `0x632acc` to `0x632aef` set two local
vectors to (0, 0, −1.0) (0xbf800000); `0x632af6` builds the volume, `0x632b17` gathers, and
`0x632b23` stores the zero `eax` as D on failure. `0x632b6c` passes 1.0 (0x3f800000) as the cap,
the facet count as the starting hit and seven local planes as the list. `0x632b73` compares D with
1/720 under `test ah,5; jp`, storing 0 only below. The box faces have normals with no downward
part, so a sweep along −z never has them leading; this function does not try them.
