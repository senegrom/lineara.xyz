# Evidence for the lost-sign corrections to lineara.xyz

This document accompanies commits 16 to 23 and 26 to 30 of [pull request #14](https://github.com/mwenge/lineara.xyz/pull/14) to [mwenge/lineara.xyz](https://github.com/mwenge/lineara.xyz), from the branch `fix/second-errata` of [senegrom/lineara.xyz](https://github.com/senegrom/lineara.xyz). Commits 16 to 23 correct how the site's word arrays write lost and illegible signs, the optional commit 26 reads one of those signs, the optional commit 27 writes four readings that the printed edition and Younger's last page share, the optional commit 28 corrects five more records after an edition or Younger's last page, the optional commit 29 gives PE Wy 5 the two words, the support and the context of its first edition, and the optional commit 30 corrects seven glosses, thirteen fields outside the text and one page link; the evidence for commits 1 to 15, 24 and 25 is [EVIDENCE.md on the branch `pr2-evidence`](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/EVIDENCE.md). For each change this document shows what the record has before it, what each source prints, what the commit writes, and which side it takes where the sources differ. This branch holds only this document and its images; none of it is part of the pull request.

**Commits 16 to 23 depend on commits 1 to 15.** They start at commit 15 (0b34f3c), and 23 of their 81 records carry changes of commits 1 to 15 in their text fields, so they cannot go on master (9c81beb) without them.

In all, commits 16 to 23 change 105 places in 81 records: 119 lost signs written, 3 gaps, 74 divider tokens removed, and 4 sign readings replaced by the lost sign. In `parsedInscription` a divider between two break marks falls from 69 places to 5, and in the transcription from 74 places in 61 records to 6; those that stay are explained under [Checked, not changed](#checked-not-changed). At most of the places below the record has a divider token where Younger prints `[•]` and GORILA `[·]`: the bullet has been stored as the word divider, so that one lost sign cuts a word in two. This list is not complete: the same section says what was looked at and what was not.

**Conventions**

- "Commit 15" (0b34f3c) is the state after the pull request's first 15 commits, from which commits 16 to 23 start; "at commit 15" and "after commit 18" name the state after that commit. "Master (9c81beb)" is upstream's.
- Tokens are given as in `transliteratedWords`, in code spans. `𐄁` is the divider U+10101, `𐝫` the mark U+1076B, and ⏎ a line-break token.
- Word numbers are those of the item pages and of `items_image_map.js`: line breaks and trace-only tokens are not counted.
- Image-map overlays, as in the evidence for commits 1 to 15: red boxes are the `items_image_map.js` entries, labelled "index:label (word)"; blue boxes are the explorer areas of `imagemaps.js`, numbered from 0; green marks the entries a change is about.
- GORILA = L. Godart and J.-P. Olivier, _Recueil des inscriptions en linéaire A_ (Études crétoises 21, 1976–1985), cited by volume and printed page, with the page of the PDF in the site's `papers/` folder. Each text has a normalised copy and a tabular copy; "both copies" means these two. GORILA underdots what it marks as uncertain. Signs in GORILA's copies are drawn: the transliterations below are mine.
- GORILA V pp. 70–80 are its corrigenda, in three columns after the reference: Fac-similé, Normalisée and Tabulaire; the headings stand on p. 70, so most crops below do not show them.
- GORILA V pp. 141–326 are its index of signs. A row of the index is cited by its sign numbers, as printed. A star before a reference (`*HT 87.5`) stands at the readings of the apparatus, at every place below; "unstarred" means the row has none. The index does not list lone illegible signs.
- Younger = J. G. Younger's Linear A texts, as they stand in the site's `commentary/` pages. Underlining marks what is uncertain; a lost sign is `[•]`, and a bare `•` stands both for a divider and for a sign left unread. Six sections also cite Younger's own pages as the Wayback Machine holds them, and say so: those on commits 26 to 30, and the one on Younger's pages after the site's copy, which also names the one bullet cited here that the site's files lack; the section on HT 95b .2 quotes a remark of the last state, and says so.
- Line numbers are GORILA's; where Younger numbers a line otherwise, the text says so.
- Records are named as the editions space them: HT 45b is the site's HT45b. "Both strings" are `parsedInscription` and `transcription`.
- "Not consulted" means that I have not seen the edition.

**Image credits.** GORILA crops are © École française d'Athènes. Most of the site's own pictures are crops of GORILA plates (© École française d'Athènes) and appear here with boxes drawn for this document. Other pictures are named in each caption, with the edition where the record gives one. Crops of the papers in `papers/` are credited to their authors. All images are reproduced here only to document the corrections; none of them goes into the repository.

**Contents**

- [How lost signs are written](#how-lost-signs-are-written)
- [Commit 16: Write apart what editions print apart; drop gap dividers](#commit-16-write-apart-what-editions-print-apart-drop-gap-dividers) (plain, 6 records)
  [AP Za 2](#ap-za-2--two-dividers-in-the-gaps-between-two-fragments) · [KN Zb 35](#kn-zb-35--ja-di-wi-is-three-fragments) · [KN Zf 31](#kn-zf-31--an-isolated-si-joined-to-the-next-word) · [PH(?) 31a .3](#ph-31a-3--a-divider-for-a-lost-element-of-ne) · [PK Za 8 b](#pk-za-8-b--two-fragments-written-as-one-word) · [KH 94](#kh-94--i-za-runs-across-two-broken-lines)
- [Commit 17: Write lost signs in words the site stores whole](#commit-17-write-lost-signs-in-words-the-site-stores-whole) (plain, 9 records)
  [HT 9b .1](#ht-9b-1--wa-ja-pi-becomes-wa-ja-pi-) · [HT 115b .4](#ht-115b-4--a-i-becomes-a-i--) · [KN Zc 6 .3](#kn-zc-6-3--the-lost-sign-before-i-zu) · [MA 4b .1](#ma-4b-1--a-ja-becomes-a----ja) · [PK Za 12 c](#pk-za-12-c--a-gap-in-a-ne) · [PK Za 12 c](#pk-za-12-c--a-gap-in-u-na-ru-ka-ja-si) · [PR Za 1](#pr-za-1--a-gap-inside-ta-na-su-te-ke) · [THE Zb 13](#the-zb-13--ka-a-si-te-becomes-ka-a-si---te) · [TY 2 .1a, .2a, .4](#ty-2-1a-2a-4--three-lost-signs-written-in-place) · [ZA 6a .9-10](#za-6a-9-10--i-se-becomes-i-se-)
- [Commit 18: Join words cut or ended by a divider for a lost sign](#commit-18-join-words-cut-or-ended-by-a-divider-for-a-lost-sign) (plain, 41 records)
  [ARKH 4a .3-4](#arkh-4a-3-4--de-su--47-te-is-one-word) · [ARKH 4a .2-3](#arkh-4a-2-3--a--ju-becomes-a---ju) · [HT 11a .1](#ht-11a-1--a-ru-ra--becomes-a-ru-ra-) · [HT 29 .4](#ht-29-4--the-divider-before-ki-ta-goes) · [HT 29 .2](#ht-29-2--a-divider-for-a-lone-lost-sign) · [HT 31 .1](#ht-31-1--the-divider-before-ti-sa-goes) · [HT 37 .6](#ht-37-6---qe-becomes--qe) · [HT 45b .3](#ht-45b-3--pa--a-is-one-word) · [HT 62+73 .2](#ht-6273-2---na-becomes--na) · [HT 62+73 .3](#ht-6273-3--28b-ti--becomes-28b-ti-) · [HT 62+73 .1](#ht-6273-1--sa-ra-becomes---sa-ra) · [HT 68 .1](#ht-68-1---ju-becomes--ju) · [HT 72 .1](#ht-72-1--the-divider-after-si-vir-goes) · [HT 79+83 .2](#ht-7983-2--tu--becomes-tu-) · [HT 87 .5](#ht-87-5--a-ra--a-tu-is-one-word-in-the-main-text) · [HT 93a .6-7](#ht-93a-6-7--o-ti--becomes-o-ti-) · [HT 94b .5](#ht-94b-5--ra--de-me-te-is-one-word) · [HT 94b .6](#ht-94b-6--21f-tu--becomes-21f-tu-) · [HT 97a .6](#ht-97a-6--de--becomes-de--and-two-line-breaks-move) · [HT 106 .3](#ht-106-3--da--becomes-da-) · [HT 108 .3](#ht-108-3---ra-ti-becomes--ra-ti) · [HT 122a .2-3](#ht-122a-2-3--pa--becomes-pa--) · [HT 126a .2](#ht-126a-2--a-na--becomes-a-na-) · [HT 128b .2](#ht-128b-2--ru-a-divider-and-a-mark-become-ru--) · [HT 135b .1](#ht-135b-1---ta-ne-becomes---ta-ne) · [HT Zb 158a](#ht-zb-158a---tu-se-su-ki-becomes--tu-se-su-ki) · [IO Za 2 .2](#io-za-2-2--the-divider-after-i-goes) · [KH 7a .1](#kh-7a-1--the-divider-between-ne-and-ki-goes) · [KH 7a .4-5](#kh-7a-4-5--ku--ko-e-is-one-word) · [KH 11 .1](#kh-11-1--a-du--za-is-one-word) · [KH 50 .2](#kh-50-2--qe--becomes-qe-) · [KH 90 .1](#kh-90-1---ja-becomes--ja) · [KN 22c .1](#kn-22c-1--a-second-divider-before-na) · [KN Za 10](#kn-za-10--da-wa--du-wa-to-is-one-word) · [KN Za 18](#kn-za-18--three-places-on-one-line) · [KN Zc 7 .2](#kn-zc-7-2--wi-pi--becomes-wi-pi-) · [PH 1b .1](#ph-1b-1---na-becomes--na) · [PH Zb 48](#ph-zb-48--qa-305--becomes-qa-305-) · [PK 1 .1](#pk-1-1--si--ne-ti-is-one-word) · [PK Za 9 .2](#pk-za-9-2--ja-u-pa-ma-i-da--di-is-one-word) · [PK Za 11 a-b](#pk-za-11-a-b--two-dividers-for-the-two-signs-at-the-corner) · [PK Za 11 d](#pk-za-11-d--si-ru-a-divider-and-a-mark-become-si-ru-) · [PL Zf 1](#pl-zf-1--a-mark-a-divider-i-and-a-divider-become--i-) · [SI Zg 1](#si-zg-1--a--da-118-is-one-word) · [TY 3a .3](#ty-3a-3--a-du-a-divider-and-a-mark-become-a-du--) · [ZA 4a .2](#za-4a-2--pi--se-is-one-word) · [ZA 4a .4](#za-4a-4---tu-me-se-becomes--tu-me-se) · [ZA 9 .4-5](#za-9-4-5--two-dividers-become-a-ta-na--and--ma-ju) · [ZA 22 .3](#za-22-3--ra-a-divider-and-a-mark-become-ra-)
- [Commit 19: Write lost signs that stand alone](#commit-19-write-lost-signs-that-stand-alone) (plain, 6 records)
  [HT 95b .2](#ht-95b-2--a-lone-illegible-sign) · [KH 91 .1](#kh-91-1--a-divider-beside-a-lone-illegible-sign) · [KN Za 19 .1](#kn-za-19-1--a-lone-lost-sign) · [MI 2 .3](#mi-2-3--a-divider-for-two-lone-signs) · [PH 1a .1](#ph-1a-1--a-divider-for-the-sign-before-l2) · [PK Za 17](#pk-za-17--a-second-divider-after-i-da)
- [Commit 20: Optional: readings where the editions differ](#commit-20-optional-readings-where-the-editions-differ) (optional, 9 records)
  [HT 29 .4](#ht-29-4--ki-ta-becomes--ki-ta-against-gorila-vs-a-340) · [HT 31 .1](#ht-31-1--ti-sa-becomes--ti-sa-against-gorila-vs-i-ti-sa) · [HT 72 .1](#ht-72-1--si-vir-and-a-mark-become-si-vir--against-gorila-v) · [IO Za 2 .2](#io-za-2-2--i-becomes-i---against-gorila-vs-i-da-) · [KH 7a .1](#kh-7a-1--ne-ki-becomes-ne--ki-against-gorila-vs-a-641) · [ARKH 4a .4-5](#arkh-4a-4-5--pi-ti-ne-a-becomes-pi-ti-ne-a-) · [MI 2 .1](#mi-2-1--pu-becomes-pu-) · [SY Za 1](#sy-za-1--ja-becomes-ja-) · [TY 2 .5a, .5b](#ty-2-5a-5b--two-signs-gorila-v-reads-and-younger-leaves-as-gaps)
- [Commit 21: Lost signs whose first editions were not consulted](#commit-21-lost-signs-whose-first-editions-were-not-consulted) (can be left out, 14 records)
  [GO 2 r.4](#go-2-r4--se-becomes--se) · [IO Za 11 .a](#io-za-11-a--na--da-da--becomes-one-word) · [IO Za 11 .b](#io-za-11-b--i-na-i-da-becomes-i-na-i-da-) · [IO Za 12 .a](#io-za-12-a--a-divider-for-two-lone-signs) · [IO Za 13](#io-za-13---ma-i-becomes--ma-i) · [KAM Zb 1](#kam-zb-1--three-unread-signs-as-two-dividers) · [KAN Za 1](#kan-za-1--a--i-is-one-word) · [KN Wc 43](#kn-wc-43--side-bs-sign-stored-as-a-divider) · [KN Ze 44](#kn-ze-44--i-wa-ja-becomes-i--wa-ja) · [PE 2 .2](#pe-2-2--a-gap-inside-ru-pi-305-mi) · [PE Zg 6](#pe-zg-6--i-na--te-is-one-word) · [PYR Wc 4 a](#pyr-wc-4-a--ti--i-si-is-one-word) · [SY Za 8](#sy-za-8--ja-ja-becomes-ja-ja---) · [SY Za 12](#sy-za-12--a-becomes-a-) · [SY Zb 7](#sy-zb-7--ra-ki-ni-se-becomes--ra-ki--ni-se)
- [Commit 22: Replace signs the records read where the sources read none](#commit-22-replace-signs-the-records-read-where-the-sources-read-none) (can be left out, 4 records)
  [HT 6b .2-3](#ht-6b-2-3--ma-ri-re-i-becomes-ma-ri--i) · [HT 49a .1](#ht-49a-1---ra-du-becomes--ra-du) · [HT 49a .3](#ht-49a-3--su-ki-becomes-su-) · [HT 49a .6](#ht-49a-6--370-becomes-) · [KN Wa 51](#kn-wa-51--mi-becomes-) · [KN Wb 51](#kn-wb-51--the-same-nodule-its-bullet-stored-as-a-divider)
- [Commit 23: Optional: item pages show the lost sign](#commit-23-optional-item-pages-show-the-lost-sign) (optional, code)
- [Commit 26: Optional: read the second sign of IOZa2 .2 as DA: `I-DA-[?]`](#commit-26-optional-read-the-second-sign-of-ioza2-2-as-da-i-da-) (optional, 1 record)
  [IO Za 2 .2](#io-za-2-2--i---becomes-i-da-)
- [Commit 27: Optional: four readings that the edition and Younger share](#commit-27-optional-four-readings-that-the-edition-and-younger-share) (optional, 4 records)
  [HT 154 .1](#ht-154-1--ti-becomes-21f) · [HT 97b](#ht-97b--sa-ra-becomes-sa-332-and-) · [LACH Za 1](#lach-za-1--a-break-before-mi-and-se-je-becomes-se-and-) · [PK Za 27](#pk-za-27--two-dividers-and-u-na-ka-na-si-becomes-u-na-ka)
- [Commit 28: Optional: corrections from editions or Younger's last page](#commit-28-optional-corrections-from-editions-or-youngers-last-page) (optional, 5 records)
  [DRA Zg 1](#dra-zg-1--da-du-301-becomes-da-du-301--) · [THE Zb 15](#the-zb-15--re-sa-becomes-se-332) · [PE Zb 7 .b](#pe-zb-7-b--ja-wa-pi-and-1-become-ja-wa-vir-and-) · [PE Zg 6](#pe-zg-6--a-divider-after-each-word-and-the-lost-line-below) · [THE Zb 5](#the-zb-5--the-gloss-of-je-is-je-not-34)
- [Commit 29: Optional: PE Wy 5 after its first edition](#commit-29-optional-pe-wy-5-after-its-first-edition) (optional, 2 records)
  [PE Wy 5](#pe-wy-5--ole-307-becomes-ole-and-307) · [PE Wy 5 and PE Zg 5](#pe-wy-5-and-pe-zg-5--the-support-nodule-and-pe-wy-5s-context-lmib) · [The doubt of the sources](#the-doubt-of-the-sources-and-the-one-status-of-reading-that-changes)
- [Commit 30: Optional: seven glosses, thirteen fields, one page link](#commit-30-optional-seven-glosses-thirteen-fields-one-page-link) (optional, 19 records)
  [Seven lone signs at a break](#seven-lone-signs-at-a-break--the-gloss-becomes-the-label) · [The four and the 27 NI that keep their gloss](#the-four-lone-signs-and-the-27-ni-that-keep-the-sites-gloss) · [PE Zg 6](#pe-zg-6--support-clay-object-context-mmiii) · [DRA Zg 1](#dra-zg-1--support-clay-object-site-drama) · [LACH Za 1](#lach-za-1--site-tel-lachish) · [MA Zb 15](#ma-zb-15--context-mmiii) · [THE Zg 5](#the-zg-5--support-clay-object) · [KY Zg 1 and TY Zg 1](#ky-zg-1-and-ty-zg-1--support-clay-object) · [TRO Zg 1 and TRO Zg 2](#tro-zg-1-and-tro-zg-2--support-clay-object) · [PH Wy 42](#ph-wy-42--support-nodule) · [PETS Wc](#pets-wc--site-petsophas) · [THE Zb 5](#the-zb-5--the-page-link-is-emptied) · [Known, and not changed](#known-and-not-changed)
- [The notation on the explorer and the item pages](#the-notation-on-the-explorer-and-the-item-pages)
- [What changes elsewhere on the site](#what-changes-elsewhere-on-the-site)
- [Checked, not changed](#checked-not-changed)

## How lost signs are written

The README and the site's help say nothing about this, so here it is in full.

1. **`[?]` stands for a sign lost, or present and unread.** In `transliteratedWords` and `translatedWords` it stands at its place in the hyphenated word, one `[?]` per sign an edition that was read for the change counts: `PA-[?]-A`. A `[?]` joined by a hyphen is a whole lost sign, which is new on the site. `+[?]` stays an unknown part of a complex sign, as in 69 tokens at commit 15 (`VIR+[?]`). A queried estimate such as Younger's `[ 2? ]` at PK Za 12, an estimate across fragments that do not join, or a bare minimum in an apparatus is not a count.
2. **The mark.** In `words`, `parsedInscription` and `transcription` the same place holds one mark `𐝫` (U+1076B) per lost sign. A lost sign at a break takes no second mark: the one mark shows both. A mark at a word's edge that stands for a break alone stays. The divider glyph goes from all three.
3. **A lost sign with no word to join** is a trace-only token whose transliteration is `[?]`, or `[?]-[?]` with two marks for two. A bare mark keeps meaning a break of unknown size.
4. **`[ ]` is a gap that the text prints without a count,** at PR Za 1, PK Za 12's A-NE and PE 2. It keeps its stored marks, and takes no `[?]`, since `[?]` writes one sign per sign that an edition read for the change counts. At PE 2 the gap follows Younger; the first edition, read since, counts four signs there ([PE 2 .2](#pe-2-2--a-gap-inside-ru-pi-305-mi)), which this PR does not write.
5. **Erasure.** An erased group stays one token in `[[ ]]`. A sign-group only partly erased stays one token with the `[[ ]]` inside it, which no token at commit 15 does yet. A lost sign inside either is `[?]`: MA 4b's `[[A-[?]-[?]-[?]-JA]]`, THE Zb 13's `KA-A-SI-[[[?]-[?]-TE]]`.
6. **`wordsInCorpus`** has no entry for a word with a lost sign or gap inside it; its parts' counts still go down. "Inside" is defined on hyphen slots: take off one outer `[[ ]]`, split on `-`, and leave the token out if a part equal to `[?]` or `[ ]` lies between two parts that are neither, at any distance. `A-[?]-[?]-JU` is left out. `A-I-[?]-[?]`, with its lost signs at the end, keeps its key, and so does `[?]-[?]-TA-NE`. Tokens that have `[?]` or `[ ]` between the parts of a complex sign at commit 15, such as `QA2+[?]+PU` and `VIR+[?]-I`, keep theirs: no such part stands alone in a hyphen slot.
7. **Where the record reads a sign and the sources read none,** the letter goes, so its map entry and its explorer area go too.
8. **A word that gets longer or loses a sign** takes its transliteration as its `translatedWords` entry, and the old gloss goes. A part that is a complete known word takes the site's gloss.
9. **A line inside a record's `parsedInscription` that would go empty** once the generator strips the marks loses its line break there, at HT 95b only. KH 91's are leading lines, which the generator strips. `words` keeps its tokens.

The hyphens beside `[?]` and `[ ]` are the notation, not the editions': GORILA prints none at, for example, PK Za 9 or at PK Za 12's second gap, and one side only at PK Za 12's A-NE and PR Za 1.

At KN Ze 44 and PE Zg 6 `[?]` means unidentified, not lost; with commit 28, at DRA Zg 1 and at PE Zb 7's last sign, it is a sign that is there and unread, not lost.

Why the mark: U+1076B is the one character that every letter-counting path of the site already skips, so a mark moves no box. In Chrome, against commit 15, with commits 16 to 23, 16,224 boxes on all 1,721 records keep their letters, and the only 8 that go are commit 22's. The site's font draws each mark as a sign-sized patch, so one patch per lost sign reads right by eye. `[?]` is already the site's word for an unknown part, is no sign label, and does not make the search throw.

## Commit 16: Write apart what editions print apart; drop gap dividers

*Plain: 6 records, 13 files.*

Four tokens that join fragments are split (KN Zb 35, KN Zf 31, PK Za 8, KH 94); two dividers between fragments that do not join (AP Za 2) and one divider for a lost element of NE (PH(?) 31a) go. There is no `[?]` in this commit, so it needs none of the new notation.

At a split both glyph strings stay, as for the splits in commits 1 to 15. `wordsInCorpus`, `annotations.js`, the notebook's inputs `items_analysis/supplement.json` and `items_analysis/inscriptions.json`, the word numbers in `items_image_map.js`, the item pages and KN Zb 35's [Transactions](#transactions) entries follow. No box moves.

### AP Za 2 — two dividers in the gaps between two fragments

At commit 15 the record has a divider token in each of the two gaps (tokens 3 and 9). GORILA IV p. 5 (PDF p. 48) prints, in both copies, `.1 ]NA SI · I PI NA MA[ ]-KU PA3 NA TU NA TE[` and `.2 ]PI MI NA TE · I NA JA RE TA[ ]QA ·`. Nothing stands between the brackets in either gap: no divider and no dot. Its caption on p. 4 (PDF p. 47) reads 'HM 2479[+]2480', with the plus in brackets, and no index row gives a count for either gap (V p. 151, PDF p. 204; V p. 230, PDF p. 283). Younger has `.1 ]NA-SI • I-PI-NA-MA [ • • • • • • ] I-KU-PA3-NA-TU-NA-TE [` and `.2 ]PI-MI-NA-TE • I-NA-JA-RE-TA [ • • • ]-QA •`: no divider in the gaps either. Younger then sets the two fragments in the reverse order, and there the .2 gap is an empty `[  ]`.

This commit drops both divider tokens and the divider glyph from both strings; the words stay apart. It writes no `[?]`: Younger's six and three bullets are estimates across fragments that do not join, not a count.

![GORILA IV p. 5 (PDF p. 48), AP Za 2, normalised copy, apparatus and tabular copy](evidence/commit-1/APZa2_GORILA_IV_5.png)

*GORILA IV p. 5 (PDF p. 48), AP Za 2, normalised copy, apparatus and tabular copy: both copies have an empty gap on each line.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

![GORILA IV p. 4 (PDF p. 47)](evidence/commit-1/APZa2_GORILA_IV_4.png)

*GORILA IV p. 4 (PDF p. 47): the two sherds and the caption 'HM 2479[+]2480'.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### KN Zb 35 — `JA-DI-WI` is three fragments

At commit 15 the record has `JA-DI-WI` (token 0). GORILA IV p. 81 (PDF p. 124) prints in both copies `]JA[   ]DI-[   ]WI[   ]OLE 100` and so on, each fragment in its own brackets with a blank gap between them, no dots in the gaps; WI is underdotted in the tabular copy. Its apparatus reads 'Traces d'au moins 3 signes entre DI-[ et ]WI['. GORILA V indexes the three apart, each unstarred: `]57[` (p. 228, PDF p. 281), `]07-[` (p. 157, PDF p. 210) and `]40[` (p. 206, PDF p. 259). The corrigendum row KN Zb 35 on V p. 80 (PDF p. 133) underdots WI and redraws OLE 100, and says nothing of the gaps. Younger has `]JA[ ]DI-[ ]WI[`.

This commit stores `JA`, `DI` and `WI` as three tokens. Both glyph strings stay, as for the splits in commits 1 to 15, and the later word numbers rise by two. GORILA's 'at least 3' is a bare minimum in its apparatus, not a count, so it takes no `[?]`.

![GORILA IV p. 81 (PDF p. 124), KN Zb 35, turned upright](evidence/commit-1/KNZb35_GORILA_IV_81.png)

*GORILA IV p. 81 (PDF p. 124), KN Zb 35, turned upright: normalised copy, apparatus and tabular copy, the fragments each in their own brackets.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### KN Zf 31 — an isolated SI joined to the next word

At commit 15 the record has `SI-SI-ZA-NE-*310` (token 0). GORILA IV p. 155 (PDF p. 198) prints in both copies `]SI[`, a blank gap with no dots and no hyphen, then `]SI ZA NE *310 ' DA DU MI NE`. V p. 207 (PDF p. 260) indexes the two apart, unstarred: `]41[` and `]41-17-24-310`, each at KN Zf 31. The corrigendum row on V p. 80 (PDF p. 133) starts at the next word and does not reach this place. Younger has `]SI[ ]SI-ZA-NE-*310 •`.

This commit stores `SI` and `SI-ZA-NE-*310` as two tokens. Both glyph strings stay, with their one mark for the gap, and the later word numbers rise by one.

![GORILA IV p. 155 (PDF p. 198), KN Zf 31, turned upright, both copies](evidence/commit-1/KNZf31_GORILA_IV_155.png)

*GORILA IV p. 155 (PDF p. 198), KN Zf 31, turned upright, both copies: ]SI[ apart from ]SI ZA NE \*310.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### PH(?) 31a .3 — a divider for a lost element of NE

At commit 15 the record has a divider token before NE (token 14). GORILA I p. 319 (PDF p. 355) prints in both copies `]` and NE with a small bracket pair stacked under it, then the numeral 1; nothing stands before NE but the break, and neither copy has a divider. V p. 180 (PDF p. 233) lists `]24` at PH(?) 31a.3, unstarred. Younger has `a.3 •]+NE 1`, in the logogram column: Younger's lost element stands to the left of NE, joined by `+`, and GORILA's under it.

This commit drops the divider token and the divider glyph from both strings. NE stays as it is. The lost element is not written, because the editions set it on different sides and no sign in a word is lost.

![GORILA I p. 319 (PDF p. 355), PH(?) 31a, tabular copy](evidence/commit-1/PH31a_GORILA_I_319_tab.png)

*GORILA I p. 319 (PDF p. 355), PH(?) 31a, tabular copy: on row .3, ] and NE over a small bracket pair, then 1; no divider.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### PK Za 8 b — two fragments written as one word

At commit 15 the record has `JA-SA-U-NA-KA-NA-SI` (token 8). GORILA IV p. 26 (PDF p. 69) prints in both copies `JA SA[`, a wide blank with no dot and no divider, then `]U NA KA NA SI[ ]`. V p. 228 (PDF p. 281) indexes `57-31[` at PK Za 8b, and V p. 167 (PDF p. 220) files the right-hand fragment under the whole group `10-06-77-06-41` at KO Za 1c, PK Za 8b, SY Za 2b and TL Za 1b. Younger has `b: JA-SA-[ ] U-NA-KA-NA-SI[ ]`, also two fragments.

This commit stores `JA-SA` and `U-NA-KA-NA-SI` as two tokens; both glyph strings stay. U-NA-KA-NA-SI takes the site's gloss 'requesting', as at its six other occurrences. Word numbers after the split rise by one.

![GORILA IV p. 26 (PDF p. 69), PK Za 8, turned upright, both copies](evidence/commit-1/PKZa8_GORILAIV26.png)

*GORILA IV p. 26 (PDF p. 69), PK Za 8, turned upright, both copies: on line b, JA SA[ and ]U NA KA NA SI[ ] with a wide blank between them.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### KH 94 — `I-ZA` runs across two broken lines

At commit 15 the record has `I-ZA` (token 6). KH 94 is not in GORILA. Its first edition, Hallager, Vlasakis and Markoulakis 1991 (`papers/KH94.pdf`), p. 37 (PDF p. 4), prints `.2 ]17 AB 28[` and `.3 ] AB 17[`: AB 28 (I) closes line 2 at a break, and AB 17 (ZA) stands alone on line 3 between two breaks. Nothing joins them. Younger has `.2-3 I [ ] ZA [`, one entry over two lines, with an uncounted gap and no hyphens, ZA underlined. The layout differs; neither prints I-ZA. The record's own transcription already breaks there.

This commit stores `I` and `ZA` as two tokens. Both glyph strings stay, and the word numbers after token 6 rise by one.

![First edition, p. 37 (PDF p. 4)](evidence/commit-1/KH94_KH94_p37_transliteration.png)

*First edition, p. 37 (PDF p. 4): .2 ]17 AB 28[ and .3 ] AB 17[.* (E. Hallager, M. Vlasakis and S. Markoulakis, 'New and hitherto unpublished Linear A documents from Kastelli, Khania', 1991; lineara.xyz `papers/KH94.pdf`)

## Commit 17: Write lost signs in words the site stores whole

*Plain: 9 records, 3 files.*

The token stays. Its transliteration gains the lost sign, and the marks in `words` and both strings follow the count. No word number moves and no box moves. A token whose lost sign stands inside it loses its key in `wordsInCorpus`; a token whose lost signs stand at its edge keeps its key. Tags stay as they are, except for the two records that have an explicit list.

### HT 9b .1 — `WA-JA-PI` becomes `WA-JA-PI-[?]`

At commit 15 the record has `WA-JA-PI` (token 3). GORILA I p. 19 (PDF p. 55) prints `WA JA PI-[ ]` in both copies, the three signs underdotted, an empty bracket pair after the hyphen, with the apparatus '.1 Traces en fin de ligne' and a sign 'pratiquement exclu'. GORILA V p. 71 (PDF p. 124), row HT 9b.1, amends the tabular column only, to `WA JA PI-[·]`, one dot in the brackets. The index has `54-57-39-[.]` at HT 9b.1, unstarred (V p. 222, PDF p. 275). Younger has `b.1 WA-JA-PI-[ ]`, all three underlined, with no count.

The count of one is GORILA V's alone (V pp. 71, 222): I p. 19 and Younger print an uncounted `[ ]`. This commit takes GORILA V's count and writes `WA-JA-PI-[?]`. Only the two transliteration arrays change: the token already ends in its mark.

![GORILA I p. 19 (PDF p. 55), HT 9b](evidence/commit-2/HT9b_GORILA_I19.png)

*GORILA I p. 19 (PDF p. 55), HT 9b: PI-[ ] in both copies, with an empty bracket pair.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![GORILA V p. 71 (PDF p. 124), corrigenda to volume I](evidence/commit-2/HT9b_GORILA_V71.png)

*GORILA V p. 71 (PDF p. 124), corrigenda to volume I: in row HT 9b.1 the tabular column has WA JA PI-[·].* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### HT 115b .4 — `A-I` becomes `A-I-[?]-[?]`

At commit 15 the record has `A-I` (token 23). GORILA I p. 191 (PDF p. 227) prints `.4 A I-[· ·]` and the numeral 1 in both copies, I underdotted, two dots in one bracket pair, no divider. The apparatus offers two four-sign readings, 'possibles mais assez douteux'; V p. 161 (PDF p. 214) indexes `08-28-[· ·]` at HT 115b.4, unstarred, and the two readings with a star. Younger has `b.4 A-I-[••]` 1, and 'b.4 or: A-I-TI-KI'.

This commit writes `A-I-[?]-[?]`. `words` and `parsedInscription` gain a mark, and the transcription loses its divider.

![GORILA I p. 191 (PDF p. 227), HT 115b, normalised copy and apparatus](evidence/commit-2/HT115b_GORILA_I_191_normalised.png)

*GORILA I p. 191 (PDF p. 227), HT 115b, normalised copy and apparatus: .4 A I-[· ·], two dots.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### KN Zc 6 .3 — the lost sign before I-ZU

At commit 15 the record has `JU-KU-NA-PA-KU-NU-U-I-ZU` (token 7). The sources differ here. GORILA IV p. 121 (PDF p. 164) has two illegible signs and U only in its apparatus: the tabular copy reads `KU NU-[· ·]-I ZU '`, NU underdotted, two dots with a hyphen on each side; the normalised copy draws the seventh sign against a `[`, then `]I ZU`; the apparatus reads '.3 s.7' and sign 10, underdotted, 'possible', and 's.8 non identifiable'. The drawing on p. 120 (PDF p. 163) has the seventh sign in clear strokes and the eighth as a stippled patch one sign wide. GORILA V prints `[..]`: `65-81-06-03-81-55-[..]-28-79` at KN Zc 6.3, unstarred (p. 225, PDF p. 278; p. 243, PDF p. 296), and the pages of sign 10, V pp. 167–168 (PDF pp. 220–221), have no row for KN Zc 6, plain or starred. Younger reads U: `JU-KU-NA-PA-KU-NU-U[-•]-I-ZU •`, NU and U underlined, with the note 'GORILA draws but omits (from its transcription) the 4th sign from the end; if this is U, it is reversed.'

The record reads U, as Younger does. This commit writes `JU-KU-NA-PA-KU-NU-U-[?]-I-ZU`, transliteration only. That is exact for Younger and fits GORILA's apparatus; it is not GORILA's text, which reads two illegible signs. The form that follows GORILA's text, `-NU-[?]-[?]-I-ZU`, needs a glyph and a box taken away against Younger and is not taken. The evidence for commits 1 to 15 leaves this lost sign to this commit.

![GORILA IV p. 121 (PDF p. 164), KN Zc 6, normalised copy of .3 and apparatus](evidence/commit-2/KNZc6_GORILA_IV_121_normalised.png)

*GORILA IV p. 121 (PDF p. 164), KN Zc 6, normalised copy of .3 and apparatus: the seventh sign drawn against the bracket; '.3 s.7' possible, 's.8 non identifiable'.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

![Same page, tabular copy](evidence/commit-2/KNZc6_GORILA_IV_121_tabular.png)

*Same page, tabular copy: NU-[· ·]-I ZU, two dots with a hyphen on each side.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### MA 4b .1 — `[[A-JA]]` becomes `[[A-[?]-[?]-[?]-JA]]`

At commit 15 the record has `[[A-JA]]` (token 0). GORILA I p. 273 (PDF p. 309) prints the whole face between erasure brackets, with `A-[· · ·]-JA` in both copies: three dots, a hyphen on each side. V p. 160 (PDF p. 213) indexes `08-[· · ·]-57` at MA 4⟦b⟧, unstarred, and the rows below it have two dots and one, so the dots count. The row MA 4b.1 on V p. 75 (PDF p. 128) is one tick in the tabular column and touches nothing here. Younger has `b.1 [[A-[...]-JA`, three dots, written so on this page alone.

This commit writes `[[A-[?]-[?]-[?]-JA]]`, and `words` and both strings take the third mark. It keeps its tags: see [Tags](#tags).

![GORILA I p. 273 (PDF p. 309), MA 4b](evidence/commit-2/MA4b_GORILA_I_273_zoom.png)

*GORILA I p. 273 (PDF p. 309), MA 4b: A-[· · ·]-JA, three dots, inside the erasure brackets.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### PK Za 12 c — a gap in `A-NE`

At commit 15 the record has `A-NE` (token 7). GORILA IV p. 38 (PDF p. 81) prints `A[ ]-NE` in the normalised copy and `]A[ ]-NE` in the tabular copy, no dot in the gap, a hyphen only after the closing bracket, with the apparatus 'Traces devant NE compatibles avec' A. V p. 160 (PDF p. 213) indexes `]08[ ]-24`, and its starred row `]08[ ]08-24` holds that A. Younger has `c: ]A-[ 2? ]-NE`, with a hyphen on each side and a query on the 2.

GORILA prints `[ ]` and Younger `[ 2? ]`, an estimate; this commit writes the uncounted form, `A-[ ]-NE`, with the stored marks unchanged. The hyphen after A is Younger's: GORILA prints none there.

![GORILA IV p. 38 (PDF p. 81), PK Za 12, both copies and apparatus. Line c](evidence/commit-2/PKZa12_GORILAIV38.png)

*GORILA IV p. 38 (PDF p. 81), PK Za 12, both copies and apparatus. Line c: A[ ]-NE, and U NA RU KA[ ]JA SI; neither gap holds a dot.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### PK Za 12 c — a gap in `U-NA-RU-KA-JA-SI`

At commit 15 the record has `U-NA-RU-KA-JA-SI` (token 9). On the same line GORILA IV p. 38 (PDF p. 81) prints `U NA RU KA[ ]JA SI` in both copies, a narrow `[ ]` with no dot and no hyphen, and its apparatus has 'traces à droite de' KA[ 'pas incompatibles avec' NA. V p. 167 (PDF p. 220) indexes `10-06-26-77[ ]57-41` at PK Za 12c, and its starred row `10-06-26-77-06-57-41` puts one sign, NA, in the gap. Younger has `c: U-NA-RU-KA[ 1? ]JA-SI •`, and offers the same sign: 'U-NA-RU-KA-NA-JA-SI • possible'.

GORILA prints `[ ]` here too, and Younger `[ 1? ]`; GORILA's apparatus offers NA. Both editions offer one sign, so this commit writes a counted lost sign, `U-NA-RU-KA-[?]-JA-SI`, and not `[ ]`. Neither edition prints a hyphen at this gap. `words`, `parsedInscription` and `transcription` lose one of their two marks.

![GORILA V p. 167 (PDF p. 220), index of sign 10](evidence/commit-2/PKZa12_GORILAV167_index.png)

*GORILA V p. 167 (PDF p. 220), index of sign 10: 10-06-26-77[ ]57-41 at PK Za 12c, and the starred row with one sign, 06 (NA), in the gap.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### PR Za 1 — a gap inside `TA-NA-SU-TE-KE`

At commit 15 the record has `TA-NA-SU-TE-KE` (token 0). GORILA IV p. 48 (PDF p. 91) prints `TA NA SU TE[ ]-KE` in both copies: no dot in the brackets, both brackets underdotted, a hyphen only after the closing bracket. V p. 235 (PDF p. 288) indexes it as one group, `59-06-58-04[ ]-44` at PR Za 1a, with no starred row beside it. Younger has `a: TA-NA-SU-TE[ ]-KE`, and quotes 'Davis 2011, 476, suggests DA or RO for the 5th sign'.

Both editions print a gap that neither counts. This commit writes `TA-NA-SU-TE-[ ]-KE`, with the stored marks unchanged. Neither edition prints the hyphen between TE and the gap: that hyphen is the notation.

![GORILA IV p. 48 (PDF p. 91), PR Za 1, both copies](evidence/commit-2/PRZa1_GORILAIV48.png)

*GORILA IV p. 48 (PDF p. 91), PR Za 1, both copies: on line a, TE[ ]-KE, no dot in the brackets.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### THE Zb 13 — `KA-A-SI-TE` becomes `KA-A-SI-[[[?]-[?]-TE]]`

At commit 15 the record has `KA-A-SI-TE` (token 3). THE Zb 13 is not in GORILA, and Younger has no page for it. Its first edition, Karnava and Nikolakopoulou 2005 (`papers/THEZb13.pdf`), transnumerates it on p. 219 (PDF p. 7) as `'21' '588' 120 77-08-41-[[•-•-04]]`: AB 77 KA, 08 A, 41 SI, 04 TE, with the double brackets opening before the first bullet and closing after 04. On the same page the editors write 'The distortion itself takes up enough space to have allowed for another two signs, the remains of which can be seen inside it' and 'The total length of the inscription, including the erased signs, is 0,138m.' On p. 221 (PDF p. 9): 'The sign-group formed by signs 77-08-41-[[•-•-04]] is a new sign-group.'

This commit writes one token, `KA-A-SI-[[[?]-[?]-TE]]`: a sign-group only partly erased keeps the `[[ ]]` inside the token, which no token at commit 15 does. The glyph strings gain one mark, and no word number moves. The old key goes from `wordsInCorpus` and no new key comes, so the erased TE is not counted. The evidence for commits 1 to 15 leaves the two lost signs and the brackets to this commit.

![First edition, p. 219 (PDF p. 7)](evidence/commit-2/THEZb13_THEZb13_p219_transnumeration.png)

*First edition, p. 219 (PDF p. 7): the transnumeration, 77-08-41-[[•-•-04]].* (A. Karnava and I. Nikolakopoulou, 'A pithos fragment with a Linear A inscription from Akrotiri, Thera', 2005; lineara.xyz `papers/THEZb13.pdf`)

![First edition, p. 221 (PDF p. 9)](evidence/commit-2/THEZb13_THEZb13_p221_signgroup.png)

*First edition, p. 221 (PDF p. 9): 'The sign-group formed by signs 77-08-41-[[•-•-04]] is a new sign-group.'* (A. Karnava and I. Nikolakopoulou, 'A pithos fragment with a Linear A inscription from Akrotiri, Thera', 2005; lineara.xyz `papers/THEZb13.pdf`)

### TY 2 .1a, .2a, .4 — three lost signs written in place

At commit 15 the record has `*309B-*34-PU-PI` (token 0), `*309B-KI-PU` (token 6) and `*309C-DA-JU` (token 24). GORILA V p. 76 (PDF p. 129) replaces the tabular copy of I p. 325 (PDF p. 361): `.1α [·]-*34 PU PI`, `.2α [·]-KI PU`, `.4 RI DA-[·]-JU`. The index has `[.]-34-50-39` at TY 2.1 (V p. 199, PDF p. 252) and `53-01-[.]-65` at TY 2.4 (V p. 243, PDF p. 296), unstarred. GORILA I p. 325 has at .1 an empty `[ ]` over the vase in both copies; at .2 `[·]-KI PU` in the tabular copy, and rays at the vase's head in the normalised copy; at .4 `DA-[·]-JU` in the normalised copy, and in the tabular copy an empty bracket and JU, with no DA. Younger has `.1 *309b+[ ]-34-PU-PI`, `.2 *309b+[•]+KI+PU` and `.4 *309c+DA-[•]-JU`.

This commit writes `*309B-[?]-*34-PU-PI`, `*309B-[?]-KI-PU` and `*309C-DA-[?]-JU`, in the site's tokens and order, with no split; the glyph strings of the last two take a mark. At .1a only GORILA V counts (V pp. 76, 199); Younger and I p. 325 print `[ ]`, and the token takes GORILA V's count. At .4 V pp. 76 and 243 read an underdotted RI before DA, which the token leaves out. GORILA V's layout of the whole text is not taken: see [Checked, not changed](#checked-not-changed). The notebook's copy of TY 2 in `items_analysis/inscriptions.json` has 82 tokens where the record has 84, as on master, so it keeps its word arrays; nothing reads those fields there.

![GORILA V p. 76 (PDF p. 129), the new tabular copy of TY 2, left column](evidence/commit-2/TY2_GORILA_V_76_left.png)

*GORILA V p. 76 (PDF p. 129), the new tabular copy of TY 2, left column: .1α [·]-\*34 PU PI, .2α [·]-KI PU.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

![Same page, right column](evidence/commit-2/TY2_GORILA_V_76_right.png)

*Same page, right column: .4 RI DA-[·]-JU; .5α RI RU KA; .5β RI DA WA JU.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### ZA 6a .9-10 — `I-SE` becomes `I-SE-[?]`

At commit 15 the record has `I-SE` (token 33). GORILA III p. 157 (PDF p. 182) has in its normalised copy `.9 ]= I SE` and `.10 [·][`, and in its tabular copy `.9-10 I SE-[`, with no dot. V p. 188 (PDF p. 241) indexes `28-09-[` at ZA 6a.9-10, no dot, unstarred. Younger has `a.9-10 I-SE-[•`, the bracket left open.

III p. 157's normalised copy and Younger count one sign; GORILA's tabular copy and V p. 188 print a hyphen and a break. The copies differ in counting, not in reading. This commit takes the count and writes `I-SE-[?]`, transliteration only: the glyph token already ends in the mark, and the transcription already has the mark alone on .10.

![GORILA III p. 157 (PDF p. 182), ZA 6a](evidence/commit-2/ZA6a_GORILA_III_157.png)

*GORILA III p. 157 (PDF p. 182), ZA 6a: normalised .9-.10, with [·][ opening .10; tabular .9-10 I SE-[, no dot.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![GORILA V p. 188 (PDF p. 241), index of sign 28](evidence/commit-2/ZA6a_GORILA_V_188.png)

*GORILA V p. 188 (PDF p. 241), index of sign 28: 28-09-[ at ZA 6a.9-10, no dot.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

## Commit 18: Join words cut or ended by a divider for a lost sign

*Plain: 41 records, 62 files.*

A divider token that stands for a lost sign joins its word. In the sections below the divider token goes from the three word arrays and the divider glyph from both strings, both image maps lose a box-less `*900` entry, and the later word numbers fall. Where two words become one, their boxes light up together; no box moves. `wordsInCorpus` loses the divider's count; a word joined across a lost sign also loses its parts' counts and takes no new key, and a word with the lost sign at its edge keeps its key. `annotations.js` takes an explicit list for each record, and the tabulations, the item pages and the [Transactions](#transactions) entries of 15 of the records follow.

**Five places take only the divider here:** HT 29 .4, HT 31, HT 72, IO Za 2 and KH 7a. The divider is false on every reading. The `[?]` or the join takes a side against GORILA V, so it is in commit 20, which is optional.

**A `[?]` at the head of a token does not say that a word began there.** GORILA's tabular copy and index print a break before it at HT 62+73 .2, HT 49a .1, HT 108, HT 135b, HT Zb 158a, KH 90 and KN Za 18's first group. HT 29 .2 is a lone sign, and at HT 29 .4 neither copy prints a break before `[·]`.

A record's other lost signs go with it, so that one record is in one plain commit: HT 62+73's SA-RA, HT 29's and KN Za 18's lone signs. At HT 11a, HT 79+83 and HT 126a the numeral after the lost sign loses its leading mark in `words`, as both strings have it.

### ARKH 4a .3-4 — `DE-SU 𐄁 *47-TE` is one word

At commit 15 the record has `DE-SU` `𐄁` `*47-TE` (tokens 14–16). GORILA III p. 13 (PDF p. 38), tabular copy: `.3-4 DE SU-[·]-*47 TE` 5, one dot with a hyphen on each side, no divider. The normalised copy ends .3 with `SU-[` and opens .4 with `*47 TE`. V p. 212 (PDF p. 265) indexes `45-58-[·]-47-04` at ARKH 4a.3-4, unstarred. V p. 78 (PDF p. 131), row ARKH 4a.3, reads 'apparat: supprimer la note': it takes away III p. 13's note on a possible sign after SU, so this lost sign is left with no alternative reading. Younger has `a.3-4 DE-SU-[•]-*47-TE`, 5 underlined.

This commit writes `DE-SU-[?]-*47-TE`.

![GORILA III p. 13 (PDF p. 38), ARKH 4a](evidence/commit-3/ARKH4a_GORILA_III_13.png)

*GORILA III p. 13 (PDF p. 38), ARKH 4a: normalised .3-.4, the line ending SU-[ and the next opening \*47 TE; tabular .3-4 DE SU-[·]-\*47 TE.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### ARKH 4a .2-3 — `A 𐄁 JU` becomes `A-[?]-[?]-JU`

At commit 15 the record has `A` `𐄁` `JU` (tokens 9–11). The count of two is GORILA V's index and Younger's; III p. 13's tabular copy counts nothing. That copy (PDF p. 38) prints `.2-3 A-[    ]-JU` 4, a blank gap with no dot. The normalised copy ends .2 with `A-[` and opens .3 with small brackets round one short stroke, then JU; the drawing on III p. 12 (PDF p. 37) has one upright stroke at the head of .3. V p. 160 (PDF p. 213) and V p. 243 (PDF p. 296) index `08-[··]-65` at ARKH 4a.2-3, two dots, unstarred; the rows beside it on V p. 160 have three dots and one, so the dots count. Younger has `a.2-3 A-[•]-•-JU` 4. No source has a divider here.

This commit takes that count and writes `A-[?]-[?]-JU`, the first lost sign at the end of .2 and the second at the head of .3. The gloss 'flour' on JU goes.

![GORILA III p. 13 (PDF p. 38), ARKH 4a](evidence/commit-3/ARKH4a_GORILA_III_13-v2.png)

*GORILA III p. 13 (PDF p. 38), ARKH 4a: normalised .2-.3 and tabular .2-3, where the gap holds no dot.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![GORILA V p. 160 (PDF p. 213), index of sign 08](evidence/commit-3/ARKH4a_GORILA_V_160.png)

*GORILA V p. 160 (PDF p. 213), index of sign 08: 08-[· ·]-65 at ARKH 4a.2-3, two dots, between rows with three dots and one.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### HT 11a .1 — `A-RU-RA 𐄁` becomes `A-RU-RA-[?]`

At commit 15 the record has `A-RU-RA` `𐄁`, then the numeral `3` with a leading mark in `words` (tokens 0–2). GORILA I p. 23 (PDF p. 59), normalised copy: `.1 A RU RA-[·]`, the numeral 3 opening .2. The tabular copy has `.1-2 A RU RA-[` in the sign column and `]3` in the numeral column, the bracket open across the table and no dot. The apparatus offers two signs for the last place, and V p. 182 (PDF p. 235) indexes `08-26-60-[.]` at HT 11a.1, unstarred, with those two starred. Younger has `a.1-2 A-RU-RA-[•]`, `]3` underlined, and 'a.1: A-RU-RA-SU or A-RU-RA-TA'.

This commit writes `A-RU-RA-[?]`. The numeral loses its leading mark in `words`, as both strings already have it: the lost sign stands at the break that the tabular copy and Younger print, and the one mark shows both. The numeral's transliteration does not change.

![GORILA I p. 23 (PDF p. 59), HT 11a, normalised copy and apparatus](evidence/commit-3/HT11a_GORILA_I23_normalised.png)

*GORILA I p. 23 (PDF p. 59), HT 11a, normalised copy and apparatus: .1 A RU RA-[·].* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 29 .4 — the divider before `KI-TA` goes

At commit 15 the record has a divider token before `KI-TA` (token 15). GORILA I p. 55 (PDF p. 91) prints `[·]-KI TA[` in both copies (normalised .4, tabular .4-5), a hyphen after the dot, no divider, the numeral 2 after the word. Younger has `.4-5 [•]-KI-TA` 2. GORILA V reads the sign as A 340 ([commit 20](#commit-20-optional-readings-where-the-editions-differ)). On every reading no divider stands here. At this place neither copy prints a break before `[·]`.

Commit 18 takes only the divider, and `KI-TA` keeps its mark. The `[?]`, which takes a side, is in commit 20.

![GORILA I p. 55 (PDF p. 91), HT 29, normalised copy, apparatus and tabular copy](evidence/commit-3/HT29_GORILA_I55.png)

*GORILA I p. 55 (PDF p. 91), HT 29, normalised copy, apparatus and tabular copy: .4-5 [·]-KI TA[; .2 ][·] in the logogram column.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 29 .2 — a divider for a lone lost sign

At commit 15 the record has a divider token on line .2 (token 3). GORILA I p. 55 (PDF p. 91), tabular copy: `.2 ][·]`, the numeral 1 after it, in the logogram column, then `.2 PA JA RE` 2[. The normalised copy draws a damaged sign before the numeral, and the apparatus has '.2 s.1, peut-être' with a sign. Younger has `.2 ][•]` 1, in the logogram column, and '.2 perhaps: ]QI f'. Neither has a divider. HT 29 .2 is a lone sign: `][·]` stands in the tabular copy's logogram column, and the index does not list lone illegible signs.

This commit writes a trace-only token `[?]`; both strings lose the divider glyph and keep one mark. It is here, and not in commit 19, so that the record stays in one commit. The crop above shows this line.

### HT 31 .1 — the divider before `TI-SA` goes

At commit 15 the record has a divider token before `TI-SA` (token 0). GORILA I p. 59 (PDF p. 95) prints `.1 [·]-TI SA · PU KO ·` in both copies, a hyphen after the dot, the first divider only after SA. Younger has `.1 [•]-TI-SA • PU-KO •`. GORILA V reads the sign as I ([commit 20](#commit-20-optional-readings-where-the-editions-differ)). On every reading no divider stands before TI.

Commit 18 takes only the divider. `TI-SA` keeps its mark, and `parsedInscription` and `transcription` keep one mark before TI.

![GORILA I p. 59 (PDF p. 95), HT 31, normalised copy](evidence/commit-3/HT31_GORILA_I59_normalised.png)

*GORILA I p. 59 (PDF p. 95), HT 31, normalised copy: .1 [·]-TI SA · PU KO ·.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 37 .6 — `𐄁 QE` becomes `[?]-QE`

At commit 15 the record has `𐄁` `QE` (tokens 27–28). GORILA I p. 71 (PDF p. 107) prints `.6 [·]-QE` 17 in both copies, a hyphen after the dot, no divider, with the apparatus '.6 Peut-être' JA QE. V p. 72 (PDF p. 125), row HT 37.6, amends only that apparatus. V p. 260 (PDF p. 313) indexes `[.]-78` at HT 37.6, unstarred, and V p. 261 (PDF p. 314) has `57-78` starred. Younger has `.6 [•]-QE` 17, and '.6 or: JA-QE'.

This commit writes `[?]-QE`.

![GORILA I p. 71 (PDF p. 107), HT 37, both copies and apparatus](evidence/commit-3/HT37_GORILA_I71.png)

*GORILA I p. 71 (PDF p. 107), HT 37, both copies and apparatus: .6 [·]-QE.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 45b .3 — `PA 𐄁 A` is one word

At commit 15 the record has `PA` `𐄁` `A` (tokens 23–25). GORILA I p. 87 (PDF p. 123) prints `PA-[·]-A` in both copies (normalised .3, tabular .3-4), a hyphen on each side of the one dot, no divider, then the numeral 20. Its apparatus offers a sign for the place, 'possible'. V p. 146 (PDF p. 199) indexes `03-[.]-08` at HT 45b.3, unstarred, and `03-41-08` with a star. Younger has `b.3-4 PA-[•]-A` 20.

This commit writes `PA-[?]-A`. The real divider on .4, before KU, stays.

![GORILA I p. 87 (PDF p. 123), HT 45b, normalised copy](evidence/commit-3/HT45b_GORILA_I87_normalised.png)

*GORILA I p. 87 (PDF p. 123), HT 45b, normalised copy: PA-[·]-A at the end of .3, a hyphen on each side of the dot.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 62+73 .2 — `𐄁 NA` becomes `[?]-NA`

At commit 15 the record has `𐄁` `NA` (tokens 6–7). GORILA I p. 117 (PDF p. 153) prints `.2 [·]-NA` in the normalised copy and `.2 ][·]-NA` in the tabular copy, GRA 15 after it, one dot, a hyphen, no divider. V p. 155 (PDF p. 208) indexes `][.]-06` at HT 62[+]73.2, unstarred. Younger has `.2 ][•]-NA`.

This commit writes `[?]-NA`. The tabular copy, the index and Younger print a break before the lost sign, so the `[?]` does not say that a word began here. Commit 11 added these lines to the transcription, which takes the same edit as `parsedInscription`.

![GORILA I p. 117 (PDF p. 153), HT 62+73, normalised copy](evidence/commit-3/HT62+73_GORILA_I_117_norm.png)

*GORILA I p. 117 (PDF p. 153), HT 62+73, normalised copy: .1 [· ·]SA RA, .2 [·]-NA, .3 \*28B TI-[·].* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![Same page, tabular copy](evidence/commit-3/HT62+73_GORILA_I_117_tab.png)

*Same page, tabular copy: .1 [· ·]SA RA, .2 ][·]-NA, .3 \*28B TI-[·] 6.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 62+73 .3 — `*28B-TI 𐄁` becomes `*28B-TI-[?]`

At commit 15 the record has `*28B-TI` `𐄁` (tokens 17–18). GORILA I p. 117 (PDF p. 153) prints `.3 *28B TI-[·]`, then 6, in both copies. V p. 73 (PDF p. 126), row HT 62[+]73.3, redraws \*28B and prints `*28B TI-[·]` again in both copies. V p. 200 (PDF p. 253) indexes `28b-37-[.]`, unstarred. Younger has `.3 Ib-TI-[•]` 6.

This commit writes `*28B-TI-[?]`; both strings lose the divider. The crops of HT 62+73 .2 show this line.

### HT 62+73 .1 — `SA-RA` becomes `[?]-[?]-SA-RA`

At commit 15 the record has `SA-RA` (token 0). GORILA I p. 117 (PDF p. 153) prints `.1 [· ·]SA RA · TE · VIN[` in both copies, two dots in one bracket pair. V p. 197 (PDF p. 250) indexes `[..]-31-60` at HT 62[+]73.1, unstarred. Younger has `.1 [•-•]SA-RA • TE • VINa[`.

This commit writes `[?]-[?]-SA-RA`, with one more mark in `words` and both strings. No divider stands at this place; the change is here so that the record's lost signs are in one commit. The crops of HT 62+73 .2 show this line.

### HT 68 .1 — `𐄁 JU` becomes `[?]-JU`

At commit 15 the record has `𐄁` `JU` (tokens 0–1). GORILA I p. 123 (PDF p. 159) prints `.1 [·]-JU ·` and a VIR-type sign in both copies: one dot, a hyphen, the real divider only after JU. V p. 243 (PDF p. 296) indexes `[.]-65` at HT 68.1, unstarred. The row HT 68.2 on V p. 73 (PDF p. 126) is the apparatus of .2. Younger has `.1 [•]-JU • VIR[`.

This commit writes `[?]-JU`. The gloss 'flour' on JU goes.

![GORILA I p. 123 (PDF p. 159), HT 68, both copies](evidence/commit-3/HT68_GORILA_I_123.png)

*GORILA I p. 123 (PDF p. 159), HT 68, both copies: .1 [·]-JU, then the divider.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 72 .1 — the divider after `SI-VIR+[?]` goes

At commit 15 the record has `SI-VIR+[?]` `𐄁` `𐝫` (tokens 0–2). GORILA I p. 125 (PDF p. 161) prints `.1 SI VIR-[·][` in both copies (the second sign a VIR-type sign), the dot inside closed brackets, and no divider. Younger has `.1 SI-VIR-[•][`. GORILA V withdraws the dot ([commit 20](#commit-20-optional-readings-where-the-editions-differ)). On every reading no divider stands here.

Commit 18 takes only the divider; `SI-VIR+[?]` and its trace-only token stay.

![GORILA I p. 125 (PDF p. 161), HT 72, both copies](evidence/commit-3/HT72_GORILA_I_125.png)

*GORILA I p. 125 (PDF p. 161), HT 72, both copies: .1 SI VIR-[·][, the dot inside closed brackets.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 79+83 .2 — `TU 𐄁` becomes `TU-[?]`

At commit 15 the record has `TU` `𐄁`, then the numeral `3` with a leading mark in `words` (tokens 12–14). GORILA I p. 127 (PDF p. 163), tabular copy: `.2 ]TU-[·]` 3, one dot, a hyphen, no divider. The normalised copy prints after `]TU` a sign in half-brackets, then 3, with the apparatus that this sign is 'peut-être sur [[ ]]'. The drawing on I p. 126 (PDF p. 162) has TU whole and then a second sign with its top stippled, and V p. 73 (PDF p. 126), row HT 79[+]83.2, redraws that sign and half-brackets it in the normalised column, and leaves the tabular column blank. V p. 249 (PDF p. 302) indexes `]69-[.]` at HT 79[+]83.2, unstarred. Younger has `.2 ]TU-[•]` 3.

This commit writes `TU-[?]`, as the tabular copy, the index and Younger have it; the normalised copy, the drawing and V p. 73 show remains of the sign, which no edition reads. The numeral loses its leading mark in `words`, as both strings have it: GORILA prints no break there.

![GORILA I p. 127 (PDF p. 163), HT 79+83, tabular copy](evidence/commit-3/HT79+83_GORILA_I_127_tab.png)

*GORILA I p. 127 (PDF p. 163), HT 79+83, tabular copy: .2 ]TU-[·] 3.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![Same page, normalised copy and apparatus](evidence/commit-3/HT79+83_GORILA_I_127_norm.png)

*Same page, normalised copy and apparatus: after ]TU, a sign in half-brackets, then 3.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 87 .5 — `A-RA 𐄁 A-TU` is one word in the main text

At commit 15 the record has `A-RA` `𐄁` `A-TU` (tokens 20–22). GORILA I p. 137 (PDF p. 173) prints `.5 A RA-[·]A TU` 1 in both copies: a hyphen before the bracket, none after it, one dot, no divider. Its apparatus adds '.5 Peut-être A RA-[·]! A TU ! ; le troisième signe n'est plus identifiable', two entries, each with a numeral. The index has the main text as one group, `08-60-[.]08-69`, unstarred, and stars the two entries: `08-60-[.]` on V p. 239 (PDF p. 292), `]08-69` on V p. 250 (PDF p. 303). Younger has `.5 A-RA-[•]-A-TU` 1.

This commit writes `A-RA-[?]-A-TU`, the main text of both editions. GORILA's apparatus allows two entries, A-RA-[?] and A-TU.

![GORILA I p. 137 (PDF p. 173), HT 87, normalised copy and apparatus](evidence/commit-3/HT87_GORILA_I_137_norm.png)

*GORILA I p. 137 (PDF p. 173), HT 87, normalised copy and apparatus: .5 A RA-[·]A TU, and the apparatus's two entries.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 93a .6-7 — `O-TI 𐄁` becomes `O-TI-[?]`

At commit 15 the record has `O-TI` `𐄁` (tokens 38–39). GORILA I p. 147 (PDF p. 183): the normalised copy ends .6 with `O TI` and opens .7 with `[·]` and the numeral; the tabular copy has `.6-7 O TI-[·]` 3, one dot, a hyphen, no divider. The apparatus has O TI and a third sign 'n'est pas impossible', and two other signs 'sont exclus'. V p. 201 (PDF p. 254) indexes `61-37-[.]` at HT 93a.6-7, unstarred, and `61-37-02` with a star; 02 is RO. Younger has `a.6-7 O-TI-[•]` 3, and 'a.6-7 or: O-TI-RO'.

This commit writes `O-TI-[?]`. RO is both editions' alternative; neither reads it in its text.

![GORILA I p. 147 (PDF p. 183), HT 93a, tabular copy](evidence/commit-3/HT93a_GORILA_I_147_tab.png)

*GORILA I p. 147 (PDF p. 183), HT 93a, tabular copy: .6-7 O TI-[·] 3.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 94b .5 — `RA 𐄁 DE-ME-TE` is one word

At commit 15 the record has `RA` `𐄁` `DE-ME-TE` (tokens 24–26). GORILA I p. 153 (PDF p. 189) prints `.5 RA-[·]-DE ME TE` 1 in both copies, a hyphen on each side of the dot; the real divider stands only after \*86. Its apparatus has '.5 Peut-être RA RI DE ME TE.' V p. 239 (PDF p. 292) indexes `60-[.]-45-13-04` at HT 94b.5, unstarred, and `60-53-45-13-04` with a star. Younger, who numbers this line b.4, has `RA-[•]-DE-ME-TE` 1, and 'b.4 or: RA-RI-DE-ME-TE'.

This commit writes `RA-[?]-DE-ME-TE`. RI is both editions' alternative; neither reads it in its text.

![GORILA I p. 153 (PDF p. 189), HT 94b, normalised copy and apparatus](evidence/commit-3/HT94b_GORILA_I_153_norm.png)

*GORILA I p. 153 (PDF p. 189), HT 94b, normalised copy and apparatus: .5 RA-[·]-DE ME TE; .6 \*21F TU-[·]1[.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 94b .6 — `*21F-TU 𐄁` becomes `*21F-TU-[?]`

At commit 15 the record has `*21F-TU` `𐄁` (tokens 29–30). GORILA I p. 153 (PDF p. 189) prints `.6 *21F TU-[·]` and `1[` in both copies, with the apparatus '.6 Peut-être \*21F TU NE.' and '.6 Trace après 1['. V p. 249 (PDF p. 302) indexes `21F-69-[.]` at HT 94b.6, unstarred, and stars 94b.6 under `21F-69-24`. Younger, who numbers this line b.5, has `QIf-TU-[•]` 1, and 'b.5: QIf-TU-NE?'.

This commit writes `*21F-TU-[?]`. NE is both editions' alternative; neither reads it in its text. The crop of HT 94b .5 shows this line.

### HT 97a .6 — `DE 𐄁` becomes `DE-[?]`, and two line breaks move

At commit 15 the record has `DE` `𐄁` ⏎ ⏎ `3` `A` `5` `𐝫` (tokens 37–44). GORILA I p. 159 (PDF p. 195), normalised copy: `.6 DE-[·]3[   ]A 5`; tabular copy: `.6 DE-[·]` 3[, then a new row `.6 ]A` 5. One dot, a hyphen, no divider. V p. 212 (PDF p. 265) indexes `45-[.]` at HT 97a.6, unstarred. Younger has `a.6 DE-[•]` 3[ and `a.6 ]A` 5.

This commit writes `DE-[?]`. The two line-break tokens that stand inside the entry move after the 3 and after the 5, where `parsedInscription` has them and as GORILA's tabular rows run, so the tokens become `DE-[?]` `3` ⏎ `A` `5` ⏎ `𐝫`. Commit 11 corrected the same fault at MI 2 and PH 28b.

![GORILA I p. 159 (PDF p. 195), HT 97a, tabular copy](evidence/commit-3/HT97a_GORILA_I_159_tab.png)

*GORILA I p. 159 (PDF p. 195), HT 97a, tabular copy: .6 DE-[·] 3[, then .6 ]A 5.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 106 .3 — `DA 𐄁` becomes `DA-[?]`

At commit 15 the record has `DA` `𐄁` (tokens 13–14). GORILA I p. 173 (PDF p. 209) prints `.3 DA-[·]` and `8[` in both copies, a hyphen, one dot, no divider. The apparatus has DA ME, ME underdotted, 'difficile mais non impossible'. V p. 141 (PDF p. 194) indexes `01-[·]` at HT 106.3, unstarred, and stars 106.3 under DA-ME. Younger has `.3 DA-[•]` 8[, and '.3 or: DA-ME'.

This commit writes `DA-[?]`. Its two line-break tokens stay: they stand between DA and the 8, where GORILA and `parsedInscription` have the 8 on DA's line. So the line does not print as GORILA has it, and this commit does not claim that it does.

![GORILA I p. 173 (PDF p. 209), HT 106, both copies and apparatus](evidence/commit-3/HT106_GORILA_I_173.png)

*GORILA I p. 173 (PDF p. 209), HT 106, both copies and apparatus: .3 DA-[·] 8[.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 108 .3 — `𐄁 RA₂-TI` becomes `[?]-RA₂-TI`

At commit 15 the record has `𐄁` `RA₂-TI` (tokens 15–16). GORILA I p. 175 (PDF p. 211) prints `.3 [·]-RA2 TI` 10 in the normalised copy and `.3 ][·]-RA2 TI` 10 in the tabular copy, one dot, a hyphen, no divider. The apparatus offers two signs for the place; V p. 74 (PDF p. 127), row HT 108.3, amends that apparatus and leaves the text. V p. 256 (PDF p. 309) indexes `][.]-76-37` at HT 108.3, unstarred, with the break of the tabular copy, and stars the two signs. Younger has `.3 [•]-RA2-TI` 10, and '.3 or: QA-RA2-TI or: ZU-RA2-TI'.

This commit writes `[?]-RA₂-TI`. The tabular copy and the index print a break before the dot, so the lost sign stands before RA2-TI and the `[?]` does not say that a word began here.

![GORILA I p. 175 (PDF p. 211), HT 108, both copies and apparatus](evidence/commit-3/HT108_GORILA_I_175.png)

*GORILA I p. 175 (PDF p. 211), HT 108, both copies and apparatus: .3 [·]-RA2 TI, and ][·]-RA2 TI in the tabular copy.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 122a .2-3 — `PA 𐄁` becomes `PA-[?]-[?]`

At commit 15 the record has `PA` `𐄁` (tokens 10–11). GORILA I p. 207 (PDF p. 243), tabular copy: `.2-3 PA-[· ·][`, no numeral, three short dashes, then `.3 ]-DI` 1. The normalised copy differs: .2 ends in PA, and .3 opens `vest.[ ]-DI`. By I p. XXXV (PDF p. 35) the three dashes between two entries mark a break in the text, 'une solution de continuité — certaine ou possible — dans le texte'. The drawing on I p. 206 (PDF p. 242) has two stroke remains at the head of .3, then broken surface, then DI. V p. 146 (PDF p. 199) indexes `03-[· ·][` at HT 122a.2-3, a row that ends at the bracket. Younger has `a.2-3 PA-[••][` and `a.3 ]-DI` 1.

This commit writes `PA-[?]-[?]`, and `]-DI` 1 stays a word of its own. The count rests on the tabular copy, V p. 146, Younger and the drawing, not on both copies.

![GORILA I p. 207 (PDF p. 243), HT 122a, tabular copy](evidence/commit-3/HT122a_GORILA_I_207_tabular.png)

*GORILA I p. 207 (PDF p. 243), HT 122a, tabular copy: .2-3 PA-[· ·][, three dashes, .3 ]-DI 1.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![Same page, normalised copy](evidence/commit-3/HT122a_GORILA_I_207_normalised.png)

*Same page, normalised copy: .2 ends in PA; .3 opens vest.[ ]-DI.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 126a .2 — `A-NA 𐄁` becomes `A-NA-[?]`

At commit 15 the record has `A-NA` `𐄁`, then the numeral `1` with a leading mark in `words` (tokens 5–7). GORILA I p. 217 (PDF p. 253) prints `.2 A NA-[·]`, the numeral 1 underdotted, and `U[` in both copies: one dot, a hyphen, no divider, no break before the numeral. The apparatus reads 'A NA-[·] : un caillou rend le signe difficilement identifiable'. V p. 74 (PDF p. 127), row HT 126a.2, adds to the apparatus 'A NA' and QA, underdotted, 'possible'. V p. 161 (PDF p. 214) indexes `08-06-[·]` at HT 126a.2, unstarred, and `08-06-16` with a star. Younger has `a.2 A-NA-[•]` 1, and 'a.2 or: A-NA-QA'.

This commit writes `A-NA-[?]`. The numeral loses its leading mark in `words`, as both strings have it: GORILA prints no break there.

![GORILA I p. 217 (PDF p. 253), HT 126a, both copies and apparatus](evidence/commit-3/HT126a_GORILA_I_217.png)

*GORILA I p. 217 (PDF p. 253), HT 126a, both copies and apparatus: .2 A NA-[·].* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 128b .2 — `RU`, a divider and a mark become `RU-[?]-[?]`

At commit 15 the record has `RU` `𐄁` `𐝫` (tokens 7–9). GORILA I p. 221 (PDF p. 257) prints `.2 RU-[· ·]` GRA+KU 6 in both copies: a hyphen, two dots, no divider. Its apparatus has two forms, each RU and two signs; V p. 74 (PDF p. 127), row HT 128b.2, amends it. V p. 182 (PDF p. 235) indexes `26-[· ·]` at HT 128b.2, unstarred, and stars both forms. Younger has `b.2 RU-[••]` GRA+KU 6, and 'b.2: RU-WA-DA or RU-WA-U'.

This commit writes `RU-[?]-[?]`: the word, the divider and the trace-only token become one token.

![GORILA I p. 221 (PDF p. 257), HT 128b, normalised copy and apparatus](evidence/commit-3/HT128b_GORILA_I_221_normalised.png)

*GORILA I p. 221 (PDF p. 257), HT 128b, normalised copy and apparatus: .2 RU-[· ·].* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 135b .1 — `𐄁 TA-NE` becomes `[?]-[?]-TA-NE`

At commit 15 the record has `𐄁` `TA-NE` (tokens 2–3). GORILA I p. 231 (PDF p. 267) prints `.1 [· ·]-TA NE[` in the normalised copy and `.1 ][· ·]-TA NE[` in the tabular copy, two dots, a hyphen, no divider. Its apparatus has '.1 Peut-être' `[·]`, then \*34 underdotted, then TA NE[: one `[·]` and one uncertain sign, still two sign places. V p. 237 (PDF p. 290) indexes `][· ·]-59-24[` at HT 135b.1, unstarred, and `][·]-34-59-24[` with a star. Younger has `b.1 ][••]-TA-NE[`, and 'b.1 or: ][•]-\*34-TA-NE['.

This commit writes `[?]-[?]-TA-NE`. The tabular copy, the index and Younger print a break before the dots, so the `[?]` signs do not say that a word began here.

![GORILA I p. 231 (PDF p. 267), HT 135b, tabular copy](evidence/commit-3/HT135b_GORILA_I_231_tabular.png)

*GORILA I p. 231 (PDF p. 267), HT 135b, tabular copy: .1 ][· ·]-TA NE[.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT Zb 158a — `𐄁 TU-SE-SU-KI` becomes `[?]-TU-SE-SU-KI`

At commit 15 the record has `𐄁` `TU-SE-SU-KI` (tokens 0–1). GORILA IV p. 64 (PDF p. 107) prints `][·]-TU SE SU KI` in both copies, TU underdotted: one dot, a hyphen, no divider. V p. 249 (PDF p. 302) indexes `][.]-69-09-58-67` at HT Zb 158a, unstarred. Younger has `a: ][•]-TU-SE-SU-KI`, TU underlined.

This commit writes `[?]-TU-SE-SU-KI`. GORILA and Younger print a break before the lost sign, so the `[?]` does not say that a word began here.

![GORILA IV p. 64 (PDF p. 107), HT Zb 158a, both copies](evidence/commit-3/HTZb158a_GORILA_IV_64.png)

*GORILA IV p. 64 (PDF p. 107), HT Zb 158a, both copies: ][·]-TU SE SU KI.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### IO Za 2 .2 — the divider after `I` goes

At commit 15 the record has `I` `𐄁` (tokens 15–16). GORILA V p. 19 (PDF p. 72): the normalised copy has `... NU · I` on side b.2 and `DA-[` on side c.2; the tabular copy reads `... NU ' I DA-[`. The only divider stands before I. V p. 188 (PDF p. 241) indexes `28-01-[` at IO Za 2b-c.2, unstarred. Younger has `TA-NA-RA-TE-U-TI-NU • I-•-•[`. On every reading no divider stands after I.

Commit 18 takes only the divider: `I` keeps its mark, and both strings keep one mark after it. Younger's count is in commit 20.

![GORILA V p. 19 (PDF p. 72), IO Za 2, normalised copy by sides](evidence/commit-3/IOZa2_GORILA_V_19_norm.png)

*GORILA V p. 19 (PDF p. 72), IO Za 2, normalised copy by sides: b.2 ends TE U TI NU · I; c.2 DA-[.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### KH 7a .1 — the divider between `NE` and `KI` goes

At commit 15 the record has `NE` `𐄁` `KI` (tokens 0–2). GORILA III p. 29 (PDF p. 54) prints `]NE-[·]-KI` in both copies, NE underdotted, one dot, no divider. Younger has `a.1 ]NE-[•]-KI`. GORILA V replaces the group with a composite sign, with no divider either ([commit 20](#commit-20-optional-readings-where-the-editions-differ)). On every reading no divider stands here.

Commit 18 takes only the divider; `NE` and `KI` stay apart.

![GORILA III p. 29 (PDF p. 54), KH 7a](evidence/commit-3/KH7a_GORILA_III_29.png)

*GORILA III p. 29 (PDF p. 54), KH 7a: normalised .1, tabular .1 and the apparatus on KI.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### KH 7a .4-5 — `KU 𐄁 KO-E` is one word

At commit 15 the record has `KU` `𐄁` `KO-E` (tokens 36–38). GORILA III p. 29 (PDF p. 54): the normalised copy ends .4 with KU and opens .5 with `[·]-KO E`; the tabular copy has `.4-5 KU-[·]-KO E`. One dot, no divider. V p. 267 (PDF p. 320) indexes `81-[·]-70-38` at KH 7a.4-5, unstarred. Younger has `a.4-5 KU-[•]-KO-E`.

This commit writes `KU-[?]-KO-E`.

![GORILA III p. 29 (PDF p. 54), KH 7a](evidence/commit-3/KH7a_GORILA_III_29-v2.png)

*GORILA III p. 29 (PDF p. 54), KH 7a: normalised .4-.5 and tabular .4-5.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### KH 11 .1 — `A-DU 𐄁 ZA` is one word

At commit 15 the record has `A-DU` `𐄁` `ZA` (tokens 0–2). GORILA III p. 39 (PDF p. 64) prints `.1 A DU-[·]-ZA`, then CYP T, in both copies: one dot, a hyphen on each side, no divider. Its apparatus has '.1 A DU RE ZA possible'. V p. 162 (PDF p. 215) indexes `08-51-[·]-17` at KH 11.1, unstarred, and `08-51-27-17` with a star. V p. 78 (PDF p. 131) has rows at KH 11.2 and .4 only. Younger has `.1 A-DU-[•]-ZA`, and '.1: A-DU-RE-ZA possible'.

This commit writes `A-DU-[?]-ZA`. The gloss '"assessment"?' on A-DU goes.

![GORILA III p. 39 (PDF p. 64), KH 11](evidence/commit-3/KH11_GORILA_III_39.png)

*GORILA III p. 39 (PDF p. 64), KH 11: normalised .1, apparatus, tabular .1.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### KH 50 .2 — `QE 𐄁` becomes `QE-[?]`

At commit 15 the record has `QE` `𐄁` (tokens 8–9). GORILA III p. 75 (PDF p. 100) prints `QE-[·]` and the numeral 1 in both copies, one dot, a hyphen, no divider, the closing bracket before the numeral. V p. 260 (PDF p. 313) indexes `78-[·]` at KH 50.2, unstarred. Younger has `.2 QE-[•]` 1.

This commit writes `QE-[?]`.

![GORILA III p. 75 (PDF p. 100), KH 50, both copies](evidence/commit-3/KH50_GORILA_III_75.png)

*GORILA III p. 75 (PDF p. 100), KH 50, both copies: .2 QE-[·] 1.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### KH 90 .1 — `𐄁 JA` becomes `[?]-JA`

At commit 15 the record has `𐄁` `JA` (tokens 2–3). GORILA V p. 43 (PDF p. 96) prints `.1 [·]-JA[` in the normalised copy and `.1 ][·]-JA[` in the tabular copy, no divider, with the apparatus '.1 Traces à droite.' V p. 230 (PDF p. 283) indexes `][.]-57[` at KH 90.1, unstarred. Younger has `.1 ][•]-JA[`.

This commit writes `[?]-JA`, and the stored mark after JA stays. The tabular copy, the index and Younger print a break before the lost sign, so the `[?]` does not say that a word began here.

![GORILA V p. 43 (PDF p. 96), KH 90, both copies](evidence/commit-3/KH90_GORILA_V_43.png)

*GORILA V p. 43 (PDF p. 96), KH 90, both copies: .1 [·]-JA[ and ][·]-JA[.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### KN 22c .1 — a second divider before `NA`

At commit 15 the record has `𐝫` `𐄁` `NA` (tokens 2–4). GORILA I p. 261 (PDF p. 297) prints `.1 ]MA SU MI · [·]-NA[` in the normalised copy, and `.1 ]MA SU MI '` then `.1 [·]-NA[` in the tabular copy: one real divider after MI, one dot, a hyphen. The rows at KN 22c on V p. 75 (PDF p. 128) touch `]MA SU MI` and line .2. V p. 155 (PDF p. 208) indexes `[·]-NA[` at KN 22c.1, unstarred. Younger has `c.1 ]MA-SU-MI • [•]-NA[`.

This commit writes `[?]-NA`: the trace-only token, the second divider and NA become one token. The real divider, token 1, stays, and the token keeps its trailing mark for the break.

![GORILA I p. 261 (PDF p. 297), KN 22c, both copies](evidence/commit-3/KN22c_GORILA_I_261.png)

*GORILA I p. 261 (PDF p. 297), KN 22c, both copies: ]MA SU MI, one divider, [·]-NA[.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### KN Za 10 — `DA-WA 𐄁 DU-WA-TO` is one word

At commit 15 the record has `DA-WA` `𐄁` `DU-WA-TO` (tokens 5–7). GORILA IV p. 9 (PDF p. 52), line b and the tabular copy: `NA · DA WA-[·]-DU WA TO · I JA[`, one dot, a hyphen on each side. V p. 222 (PDF p. 275) indexes one sequence, `01-54-[.]-51-54-05`, at KN Za 10b, unstarred. Younger has `DA-WA-[•]-DU-WA-TO`, DU and TO underlined.

This commit writes `DA-WA-[?]-DU-WA-TO`.

![GORILA IV p. 9 (PDF p. 52), KN Za 10, line b and the tabular copy](evidence/commit-3/KNZa10_GORILA_IV_9.png)

*GORILA IV p. 9 (PDF p. 52), KN Za 10, line b and the tabular copy: DA WA-[·]-DU WA TO.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### KN Za 18 — three places on one line

At commit 15 the record has `𐄁` `JA` (tokens 0–1), `𐝫` `𐄁` `JA` (tokens 3–5) and `𐄁` (token 8), with the dividers at tokens 2 and 6 between them. GORILA IV p. 13 (PDF p. 56) prints in both copies `][· ·]-JA ! [· · ·]-JA ! JA WA-[`, a gap, then `][·][`: two dots, three and one; `!` is a divider tick with a dot under it. V p. 230 (PDF p. 283) indexes `][..]-57` and `[...]-57` at KN Za 18, unstarred. Younger has `][• •]-JA • [• • •]-JA • JA-WA-[ ]`, then `[•][`.

This commit writes `[?]-[?]-JA`, `[?]-[?]-[?]-JA` and a lone trace-only `[?]`, apart from JA-WA. The two dividers between the groups stay; GORILA underdots them, Younger does not. The index does not list lone illegible signs, so the third place rests on IV p. 13 and Younger. GORILA and Younger print a break before the first group, so the `[?]` signs do not say that a word began here.

![GORILA IV p. 13 (PDF p. 56), KN Za 18, both copies](evidence/commit-3/KNZa18_GORILA_IV_13.png)

*GORILA IV p. 13 (PDF p. 56), KN Za 18, both copies: ][· ·]-JA, [· · ·]-JA, JA WA-[, and ][·][ apart.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### KN Zc 7 .2 — `WI-PI 𐄁` becomes `WI-PI-[?]`

At commit 15 the record has `WI-PI` `𐄁` (tokens 9–10). GORILA IV p. 125 (PDF p. 168) prints `.2 ... NE ' WI PI-[·]` in both copies: a hyphen, one dot, the closing bracket, and the text ends. V p. 206 (PDF p. 259) indexes `40-39-[.]` at KN Zc 7.2, unstarred. Younger has `WI-PI-[•]`.

This commit writes `WI-PI-[?]`.

![GORILA IV p. 125 (PDF p. 168), KN Zc 7, both copies](evidence/commit-3/KNZc7_GORILA_IV_125.png)

*GORILA IV p. 125 (PDF p. 168), KN Zc 7, both copies: .2 ends WI PI-[·].* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### PH 1b .1 — `𐄁 NA` becomes `[?]-NA`

At commit 15 the record has `𐄁` `NA` (tokens 0–1). GORILA I p. 287 (PDF p. 323) prints `.1 [·]-NA` in both copies, the dot visible, NA underdotted, a hyphen, no divider, with the apparatus '.1 Peut-être' a sign and NA, 'traces à droite'. V p. 155 (PDF p. 208) indexes `[·]-NA` at PH 1b.1, unstarred. Younger has `b.1 [•]-NA` 1, and 'b.1 perhaps: DU-NA'.

This commit writes `[?]-NA`.

![GORILA I p. 287 (PDF p. 323), PH 1b, normalised copy and apparatus](evidence/commit-3/PH1b_GORILA_I_287_PH1b_norm.png)

*GORILA I p. 287 (PDF p. 323), PH 1b, normalised copy and apparatus: .1 [·]-NA.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### PH Zb 48 — `QA-*305 𐄁` becomes `QA-*305-[?]`

At commit 15 the record has `QA-*305` `𐄁` (tokens 0–1). GORILA IV p. 95 (PDF p. 138) prints QA, \*305 and `[·]` in both copies, both signs underdotted in the tabular copy, one dot, no divider. V p. 172 (PDF p. 225) indexes `16-305-[·]` at PH Zb 48. Younger has `QA-*305-[•]`, QA and \*305 underlined.

This commit writes `QA-*305-[?]`.

![GORILA IV p. 95 (PDF p. 138), PH Zb 48, drawing and both copies](evidence/commit-3/PHZb48_GORILAIV95.png)

*GORILA IV p. 95 (PDF p. 138), PH Zb 48, drawing and both copies: two signs, then [·].* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### PK 1 .1 — `SI 𐄁 NE-TI` is one word

At commit 15 the record has `SI` `𐄁` `NE-TI` (tokens 0–2). GORILA I p. 281 (PDF p. 317) prints `.1 SI-[·]-NE TI` 1, then KA QA 2, in both copies: a hyphen on each side of the dot, no divider. V p. 207 (PDF p. 260) indexes `41-[.]-24-37` at PK 1.1, unstarred, one group, and the row PK 1.1 on V p. 75 (PDF p. 128) prints `SI-[·]-NE TI` again. Younger has `.1 SI-[•]-NE-TI` 1.

This commit writes `SI-[?]-NE-TI`.

![GORILA I p. 281 (PDF p. 317), PK 1, both copies](evidence/commit-3/PK1_GORILA_I_281.png)

*GORILA I p. 281 (PDF p. 317), PK 1, both copies: .1 SI-[·]-NE TI.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### PK Za 9 .2 — `JA-U-PA-MA-I-DA 𐄁 DI` is one word

At commit 15 the record has `JA-U-PA-MA-I-DA` `𐄁` `DI` (tokens 2–4). GORILA IV p. 29 (PDF p. 72) prints `.2 ]JA U PA MA I DA [·] DI[` in both copies, one dot, no divider and no hyphen; the apparatus reads '.2 Septième signe peut-être' \*301, underdotted, so the dot is the seventh sign of the group. V p. 228 (PDF p. 281) indexes `]57-10-03-80-28-01[·]07[` at PK Za 9.2, one group, no hyphen on either side of the bracket, and with a star the same group with 301. Younger has `.2 ]JA-U-PA-MA-I-DA-[•]-DI[`.

This commit writes `JA-U-PA-MA-I-DA-[?]-DI`. The join rests on the one index group, the apparatus's 'seventh sign' and Younger's hyphens; GORILA prints no hyphen here.

![GORILA IV p. 29 (PDF p. 72), PK Za 9, both copies and apparatus](evidence/commit-3/PKZa9_GORILAIV29.png)

*GORILA IV p. 29 (PDF p. 72), PK Za 9, both copies and apparatus: .2 ]JA U PA MA I DA [·] DI[.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### PK Za 11 a-b — two dividers for the two signs at the corner

At commit 15 the record has `A-DI-KI-TE-TE` `𐄁` ⏎ `𐄁` `RE` `𐄁` (tokens 2–7). GORILA IV p. 34 (PDF p. 77): the normalised copy ends face a with `A DI KI TE TE-[·]` and opens face b with `[·]-DA`, DA underdotted, then a tick; the tabular copy runs on, `A DI KI TE TE-[· ·]-DA '`. No divider stands at the corner. V p. 161 (PDF p. 214) indexes `08-07-67-04-04-[··]-01` at PK Za 11a-b, one group, and with a star three groups with U, DU or KU in the first lost place. Younger has `a: ... A-DI-KI-TE-TE-[•`, `b: •]-RE •`, RE underlined, and writes that the second sign 'is probably RE (GORILA reads DA)'.

RE is Younger's reading, DA GORILA's; the record reads RE at commit 15, and it stays. This commit writes `A-DI-KI-TE-TE-[?]-[?]-RE`, the real divider and the line break. `parsedInscription` moves its break after the divider, and the transcription keeps the corner as a line break with one mark on each side. Commit 9 joined A-SA-SA-RA-ME across the next corner in the same way. The word numbers after it fall by three, and the gloss 'from Dikte' on A-DI-KI-TE-TE goes.

![GORILA IV p. 34 (PDF p. 77), PK Za 11, normalised copy, faces a and b](evidence/commit-3/PKZa11_GORILAIV34_normalised.png)

*GORILA IV p. 34 (PDF p. 77), PK Za 11, normalised copy, faces a and b: TE TE-[·] at the end of a, [·]-DA at the head of b.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

![Same page, tabular copy](evidence/commit-3/PKZa11_GORILAIV34_tabular.png)

*Same page, tabular copy: TE TE-[· ·]-DA, then a tick.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### PK Za 11 d — `SI-RU`, a divider and a mark become `SI-RU-[?]`

At commit 15 the record has `SI-RU` `𐄁` `𐝫` (tokens 19–21). GORILA IV p. 34 (PDF p. 77), face d, both copies: `SI RU-[·] ' I NA JA PA QA`, one tick, after the bracket. The apparatus has '.d SI RU DU n'est pas exclu', DU underdotted. V p. 207 (PDF p. 260) indexes `41-26-[·]` at PK Za 11d, and `41-26-51` with a star. Younger has `d: SI-RU-[•] • I-NA-JA-PA-QA`.

This commit writes `SI-RU-[?]`: the word, the false divider and the trace-only token become one token, and the real divider after it stays.

![GORILA IV p. 34 (PDF p. 77), PK Za 11, face d and the apparatus](evidence/commit-3/PKZa11_GORILAIV34_face_d.png)

*GORILA IV p. 34 (PDF p. 77), PK Za 11, face d and the apparatus: SI RU-[·], one tick, I NA JA PA QA.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### PL Zf 1 — a mark, a divider, `I` and a divider become `[?]-I-[?]`

At commit 15 the record has `𐝫` `𐄁` `I` `𐄁` (tokens 12–15). GORILA IV p. 161 (PDF p. 204), set sideways: both copies end `NI NU NI ' [·]-I-[·]`, a hyphen on each side of I, a tick before the group and none after it. The apparatus has `[·]`-I and a sign, underdotted, 'est à la rigueur possible'; V p. 189 (PDF p. 242) indexes `[·]-28-[·]` at PL Zf 1, and `[·]-28-80` with a star. Younger has `NI-NU-NI • [•]-I-[•]`, and no divider after it.

This commit writes the four tokens as one, `[?]-I-[?]`. The real divider before them stays.

![GORILA IV p. 161 (PDF p. 204), PL Zf 1, turned upright, the end of the second copy](evidence/commit-3/PLZf1_GORILAIV161_end_copy2.png)

*GORILA IV p. 161 (PDF p. 204), PL Zf 1, turned upright, the end of the second copy: NI NU NI, a tick, [·]-I-[·].* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### SI Zg 1 — `A 𐄁 DA-*118` is one word

At commit 15 the record has `A` `𐄁` `DA-*118` (tokens 0–2). GORILA IV p. 168 (PDF p. 211) prints `A-[·]-DA *118` in both copies, a hyphen on each side of the dot, no divider; the drawing has one worn sign between A and DA. V p. 160 (PDF p. 213) indexes `08-[·]-01-118` at SI Zg 1, one group. Younger has `A-[•]-DA-*118`, and 'The second sign, according to Mikhaelidou fig. 18b, may be DU'.

This commit writes `A-[?]-DA-*118`.

![GORILA IV p. 168 (PDF p. 211), SI Zg 1, drawing and both copies](evidence/commit-3/SIZg1_GORILAIV168.png)

*GORILA IV p. 168 (PDF p. 211), SI Zg 1, drawing and both copies: A-[·]-DA \*118.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### TY 3a .3 — `A-DU`, a divider and a mark become `A-DU-[?]-[?]`

At commit 15 the record has `A-DU` `𐄁` `𐝫` (tokens 23–25). GORILA I p. 327 (PDF p. 363) prints `.3 A DU-[· ·]`, then OLE+KI 51, in both copies, two dots in one bracket pair, no divider. The apparatus reads '.3 Traces de deux signes après A DU-['. The row TY 3a.3 on V p. 76 (PDF p. 129) prints `A DU-[· ·]` again. Younger has `a.3 A-DU-[••]` OLE+KI 51.

This commit writes `A-DU-[?]-[?]`. The word is longer, so the gloss '"assessment"?' goes.

![GORILA I p. 327 (PDF p. 363), TY 3a, normalised copy and apparatus](evidence/commit-3/TY3a_GORILA_I_327_norm.png)

*GORILA I p. 327 (PDF p. 363), TY 3a, normalised copy and apparatus: .3 A DU-[· ·], and 'Traces de deux signes après A DU-['.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### ZA 4a .2 — `PI 𐄁 SE` is one word

At commit 15 the record has `PI` `𐄁` `SE` (tokens 6–8). GORILA III p. 149 (PDF p. 174) prints `.2 PI-[·]-SE[` in the normalised copy and `.2 ]PI-[·]-SE[` in the tabular copy, one dot, a hyphen on each side, no divider. The apparatus has '.2 PI RU SE[ possible'. V p. 204 (PDF p. 257) indexes `]39-[·]-09[` at ZA 4a.2, unstarred, and `]39-26-09[` with a star. Younger has `a.2 ]PI-[•]-SE[`, and 'a.2: ]PI-RU-SE[ possible.'

This commit writes `PI-[?]-SE`.

![GORILA III p. 149 (PDF p. 174), ZA 4a](evidence/commit-3/ZA4a_GORILA_III_149.png)

*GORILA III p. 149 (PDF p. 174), ZA 4a: normalised .2, apparatus, tabular .2.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### ZA 4a .4 — `𐄁 TU-ME-SE` becomes `[?]-TU-ME-SE`

At commit 15 the record has `𐄁` `TU-ME-SE` (tokens 20–21). GORILA III p. 149 (PDF p. 174): the normalised copy has `[·]-TU ME SE` in .4 after the stroke of the numeral 1, and the tabular copy `.4 [·]-TU ME SE` 18, one dot, no divider. V p. 249 (PDF p. 302) indexes `[·]-69-13-09` at ZA 4a.4, unstarred. Younger has `a.4 [•]-TU-ME-SE` 18.

This commit writes `[?]-TU-ME-SE`.

![GORILA III p. 149 (PDF p. 174), ZA 4a](evidence/commit-3/ZA4a_GORILA_III_149-v2.png)

*GORILA III p. 149 (PDF p. 174), ZA 4a: normalised .4; tabular .3-4 and .4.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### ZA 9 .4-5 — two dividers become `A-TA-NA-[?]` and `[?]-MA-JU`

At commit 15 the record has `A-TA-NA` `𐄁` `𐝫` (tokens 15–17) and `𐄁` `MA-JU` (tokens 21–22). GORILA III p. 167 (PDF p. 192): the normalised copy ends .4 with `A TA NA-[·]` and has in .5 `QI+SI` 2 `[·]-MA JU`; the tabular copy has `.4-5 A TA NA-[·]` QI+SI 2 and `.5 [·]-MA JU` \*21F 2. One dot each, no divider, QI+SI 2 between them. The apparatus has '.4 A TA NA TE possible'. V p. 163 (PDF p. 216) indexes `08-59-06-[·]` at ZA 9.4, and V p. 264 (PDF p. 317) `[·]-80-65` at ZA 9.5, unstarred. Younger has `.4-5 A-TA-NA-[•]` and `.5 [•]-MA-JU`.

This commit writes `A-TA-NA-[?]` and `[?]-MA-JU`, two words.

![GORILA III p. 167 (PDF p. 192), ZA 9](evidence/commit-3/ZA9_GORILA_III_167.png)

*GORILA III p. 167 (PDF p. 192), ZA 9: normalised .4-.6 and apparatus, then the tabular copy.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### ZA 22 .3 — `RA`, a divider and a mark become `RA-[?]`

At commit 15 the record has `RA` `𐄁` `𐝫` (tokens 9–11). GORILA III p. 199 (PDF p. 224) prints `RA-[·]`, then \*21F and the underdotted numeral, in both copies at .3: one dot, a hyphen, the closing bracket before the logogram, no divider. V p. 239 (PDF p. 292) indexes `60-[·]` at ZA 22.3, unstarred. Younger has `.3 RA-[•]`, OVISf.

This commit writes `RA-[?]`.

![GORILA III p. 199 (PDF p. 224), ZA 22](evidence/commit-3/ZA22_GORILA_III_199.png)

*GORILA III p. 199 (PDF p. 224), ZA 22: normalised .3 and tabular .3, RA-[·].* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

## Commit 19: Write lost signs that stand alone

*Plain: 6 records, 13 files.*

A divider that stands for a sign with no word to join becomes a trace-only token with `[?]`. This is new on the site: no token at commit 15 is a bare `[?]`. The token loses its word number and the later numbers fall by one; both maps lose a box-less `*900` entry, and HT 95b's [Transactions](#transactions) entries follow. A lone `[?]` has no glyphs, so hovering or clicking it acts as on a bare break mark: the count and the filter are those of all empty tokens.

### HT 95b .2 — a lone illegible sign

At commit 15 the record has `𐝫` `𐄁` `𐝫` on a line of its own (tokens 6–8). GORILA I p. 155 (PDF p. 191): the normalised copy has `.2 [·]DA ME` 10, and the tabular copy `.2 [·]` alone on its row, then `.2 DA ME` 10. One dot, no divider. The apparatus reads '.2 [·] : difficilement lisible; ou' GRA, 'ou' a ring on a stem, 'ou' KA, all three underdotted: three candidates, GRA, KA and one sign more. The index does not list lone illegible signs. Younger has `b.2 [•]` alone, in the logogram column, then `b.2 DA-ME` 10. In the last archived state of Younger's page ([capture of 2023-12-08](https://web.archive.org/web/20231208100907/http://www.people.ku.edu/~jyounger/LinearA/HTtexts.html)) a remark is added: 'b.2: trace of a sign with curved top, probably GRA, \*315, or KA'.

This commit writes one trace-only token, `[?]`. `parsedInscription` also loses the line break after it: without the break the line would go empty when the generator strips the marks, and the last five lines of the tabulation would run together. `words` keeps its tokens on their lines.

![GORILA I p. 155 (PDF p. 191), HT 95b, tabular copy](evidence/commit-4/HT95b_GORILA_I_155_tab.png)

*GORILA I p. 155 (PDF p. 191), HT 95b, tabular copy: .2 [·] alone on its row, then DA ME 10.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![Same page, normalised copy and apparatus](evidence/commit-4/HT95b_GORILA_I_155_norm.png)

*Same page, normalised copy and apparatus: .2 [·]DA ME, and the three candidates.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### KH 91 .1 — a divider beside a lone illegible sign

At commit 15 the record has `𐝫` `𐄁` `𐝫` (tokens 2–4). GORILA V p. 45 (PDF p. 98): the normalised copy has `.1 [·] GRA ! VIN[`, and the tabular copy `.1 ][·]` on its own row, then GRA 1, then `VIN[`. One dot, no divider. Younger has `.1 ][•]`, then GRA 1.

This commit writes one trace-only token, `[?]`, with one mark: the divider and the bare mark beside it go, because a lost sign at a break takes no second mark, as at HT 95b.

![GORILA V p. 45 (PDF p. 98), KH 91, both copies](evidence/commit-4/KH91_GORILA_V_45.png)

*GORILA V p. 45 (PDF p. 98), KH 91, both copies: .1 [·] GRA, and ][·] on its own row.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### KN Za 19 .1 — a lone lost sign

At commit 15 the record has a divider token on line .1 (token 1). GORILA IV p. 15 (PDF p. 58) prints `.1 ]-KE JU MI[   ][·][` in both copies: one dot, brackets on both sides, nothing joining it to the word, no divider. Younger has `.1 ]-KE-JU-MI[ ][•][`.

This commit writes a trace-only token, `[?]`, apart from KE-JU-MI.

![GORILA IV p. 15 (PDF p. 58), KN Za 19, both copies](evidence/commit-4/KNZa19_GORILA_IV_15.png)

*GORILA IV p. 15 (PDF p. 58), KN Za 19, both copies: .1 ]-KE JU MI[ ][·][.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### MI 2 .3 — a divider for two lone signs

At commit 15 the record has a divider token on line .3 (token 6). GORILA V p. 57 (PDF p. 110) prints `.3 ][· ·] *401+RA[` in both copies, two dots in one bracket pair, no divider. Younger has `.3 ][••] *401VAS+RA[`.

This commit writes a trace-only token of two marks, `[?]-[?]`.

![GORILA V p. 57 (PDF p. 110), MI 2, first copy and apparatus](evidence/commit-4/MI2_GORILA_V_57.png)

*GORILA V p. 57 (PDF p. 110), MI 2, first copy and apparatus: .1 PU[; .3 ][· ·] \*401+RA[. The second copy, below it on the page, prints the same.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### PH 1a .1 — a divider for the sign before L2

At commit 15 the record has a divider token before L2 (token 2). GORILA prints `[ ]`, at every place it has this line: an empty bracket pair over L2 in both copies of I p. 287 (PDF p. 323), where PH 1b's `[·]` on the same page shows its dot; the row PH 1a.1 on V p. 75 (PDF p. 128); and `[ ]L2` at PH 1a.1 on V p. 322 (PDF p. 375). The drawing on I p. 286 (PDF p. 322) has a stippled patch with faint strokes above L2, and no divider tick. Younger prints `[•]`: `a.1 ]DI-RA-DI-NA` \*316 `[•]` L2 `[`.

This commit writes a trace-only token, `[?]`, which takes Younger's count. On every reading no divider stands here. `parsedInscription`, which has no mark here at commit 15, gains one, and the transcription keeps one of its two.

![GORILA I p. 287 (PDF p. 323), PH 1a, normalised copy](evidence/commit-4/PH1a_GORILA_I_287_PH1a_norm.png)

*GORILA I p. 287 (PDF p. 323), PH 1a, normalised copy: .1 ends \*316, then an empty [ ] over L2.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![GORILA V p. 322 (PDF p. 375), index of L2](evidence/commit-4/PH1a_GORILA_V_322.png)

*GORILA V p. 322 (PDF p. 375), index of L2: [ ]L2 at PH 1a.1, with no dot.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### PK Za 17 — a second divider after `I-DA`

At commit 15 the record has `I-DA` `𐄁` `𐄁` (tokens 0–2). GORILA IV p. 43 (PDF p. 86) prints `]I DA ' [·][` in both copies: one divider, one dot, a further `[`. Younger has `]I-DA • [•][`.

This commit writes the second divider as a trace-only token, `[?]`. The first divider is real and stays. The one mark shows the lost sign and the break after it.

![GORILA IV p. 43 (PDF p. 86), PK Za 17, both copies](evidence/commit-4/PKZa17_GORILAIV43.png)

*GORILA IV p. 43 (PDF p. 86), PK Za 17, both copies: ]I DA, a divider, [·][.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

## Commit 20: Optional: readings where the editions differ

*Optional: 9 records, 8 files.*

Each change here takes a side, and each section says which. Five places take their second step: HT 29 .4, HT 31, HT 72, IO Za 2 and KH 7a, where commit 18 took the false divider; KH 7a's [Transactions](#transactions) entries follow the join `NE-[?]-KI`. The others are places where one edition counts a sign and the other does not. The commit can be left out: no false divider and no false word stays, and the marks stay right at all five places. The count lines of commits 21 and 22 above it then need a rebase (3 conflicts in the test, all visible, no wrong line). The optional commit 26 changes this commit's token at IO Za 2 and has to be left out with it, or rebuilt: [Leaving out commit 26, or a commit below it](#leaving-out-commit-26-or-a-commit-below-it).

### HT 29 .4 — `KI-TA` becomes `[?]-KI-TA`, against GORILA V's A 340

After commit 18 the token is `KI-TA`, with its mark. GORILA I p. 55 (PDF p. 91) and Younger print an illegible sign: `[·]-KI TA[` and `.4-5 [•]-KI-TA`. GORILA V reads the sign as A 340: `340-67-59` at HT 29.4, with no star and no bracket (V p. 247, PDF p. 300); sign 340 has a heading of its own with this one entry (V p. 303, PDF p. 356), and a cell in the table of signs (V p. XXIII, PDF p. 24). The corrigenda have no row at HT 29, so only the index shows this reading. The drawing on I p. 54 (PDF p. 90) has a looped trace before KI.

This commit writes `[?]-KI-TA`, which takes I p. 55 and Younger's text against GORILA V. `*340-KI-TA` is not taken: a new glyph and a box no edition forces.

![GORILA V p. 247 (PDF p. 300), index of sign 67](evidence/commit-5/HT29_GORILA_V247.png)

*GORILA V p. 247 (PDF p. 300), index of sign 67: 340-67-59 at HT 29.4, unstarred.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

![GORILA V p. 303 (PDF p. 356)](evidence/commit-5/HT29_GORILA_V303.png)

*GORILA V p. 303 (PDF p. 356): sign 340 with its one entry, HT 29.4.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

![GORILA I p. 54 (PDF p. 90), drawing of HT 29, line .4](evidence/commit-5/HT29_GORILA_I54_facsimile.png)

*GORILA I p. 54 (PDF p. 90), drawing of HT 29, line .4: a looped trace before KI.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 31 .1 — `TI-SA` becomes `[?]-TI-SA`, against GORILA V's I TI SA

After commit 18 the token is `TI-SA`, with its mark. GORILA I p. 59 (PDF p. 95) prints `[·]-TI SA`. GORILA V p. 72 (PDF p. 125), row HT 31.1, reads `I TI SA` in the normalised and the tabular column, with no underdot and no bracket, and V p. 188 (PDF p. 241) and p. 200 (PDF p. 253) index `28-37-31` at HT 31.1, unstarred. Younger's text has `.1 [•]-TI-SA`, and the note '.1: [•]-TI-SA may be I-TI-SA'.

This commit writes `[?]-TI-SA`, which takes I p. 59 and Younger's text against V p. 72's I TI SA. The strings stay as they are. `I-TI-SA` needs a new sign and an image-map box and is not taken.

![GORILA V p. 72 (PDF p. 125), corrigenda to volume I](evidence/commit-5/HT31_GORILA_V72.png)

*GORILA V p. 72 (PDF p. 125), corrigenda to volume I: row HT 31.1 reads I TI SA in both columns.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### HT 72 .1 — `SI-VIR+[?]` and a mark become `SI-VIR+[?]-[?]`, against GORILA V

After commit 18 the record has `SI-VIR+[?]` and a trace-only `𐝫`. GORILA I p. 125 (PDF p. 161) prints `.1 SI VIR-[·][` in both copies, and Younger `.1 SI-VIR-[•][`. GORILA V withdraws the dot: V p. 73 (PDF p. 126), row HT 72.1, prints `SI VIR-[` in both copies, with no dot and no closing bracket, and V p. 208 (PDF p. 261) indexes `41-100/102-[` at HT 72.1, unstarred. The drawing on I p. 124 (PDF p. 160) keeps a looped trace at the broken edge, and V p. 73 leaves the drawing unchanged: its drawing column is empty in that row. The site's photo is too coarse to read that edge.

This commit writes one token, `SI-VIR+[?]-[?]`, which takes I p. 125 and Younger against V pp. 73 and 208. `VIR+[?]` is the site's label for the sign; the last `-[?]` is the lost sign.

![GORILA V p. 73 (PDF p. 126), corrigenda to volume I, rows HT 72.1 and HT 79+83.2](evidence/commit-5/HT72_GORILA_V_73_rows.png)

*GORILA V p. 73 (PDF p. 126), corrigenda to volume I, rows HT 72.1 and HT 79[+]83.2: SI VIR-[ in both copies, with no dot.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

![GORILA V p. 208 (PDF p. 261), index of sign 41](evidence/commit-5/HT72_GORILA_V_208.png)

*GORILA V p. 208 (PDF p. 261), index of sign 41: 41-100/102-[ at HT 72.1, unstarred.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

![GORILA I p. 124 (PDF p. 160), drawing of HT 72](evidence/commit-5/HT72_GORILA_I_124_drawing.png)

*GORILA I p. 124 (PDF p. 160), drawing of HT 72: a looped trace at the broken right edge.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### IO Za 2 .2 — `I` becomes `I-[?]-[?]`, against GORILA V's I DA-[

After commit 18 the token is `I`, with its mark. GORILA V reads I DA-[: the normalised copy of V p. 19 (PDF p. 72) has `I` at the end of b.2 and `DA-[` on c.2, its tabular copy `I DA-[`, and V p. 188 (PDF p. 241) indexes `28-01-[` at IO Za 2b-c.2, unstarred. Younger has `I-•-•[`, and writes 'for the second sign, GORILA reads DA, but it could be something else'.

This commit writes `I-[?]-[?]`, and both strings take the second mark. It takes Younger's count against V p. 19. The first `[?]` is GORILA's DA; the second has no counterpart there, only a hyphen and a break. DA would add a glyph and is not taken. The optional commit 26 writes it, since Younger's page came to read DA too: [IO Za 2 .2 under commit 26](#io-za-2-2--i---becomes-i-da-).

![GORILA V p. 19 (PDF p. 72), IO Za 2, tabular copy, turned upright](evidence/commit-5/IOZa2_GORILA_V_19_tab.png)

*GORILA V p. 19 (PDF p. 72), IO Za 2, tabular copy, turned upright: the end of line .2, ... NU, a tick, I DA-[.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### KH 7a .1 — `NE` `KI` becomes `NE-[?]-KI`, against GORILA V's A 641

After commit 18 the record has `NE` and `KI` apart. GORILA III p. 29 (PDF p. 54) prints `]NE-[·]-KI` in both copies, with the apparatus '.1 KI caractère de plus petit module; inséré après coup ou en ligature ?', and Younger has `a.1 ]NE-[•]-KI`. GORILA V's line is ]NE (underdotted), A 641, 4. V p. 78 (PDF p. 131), row KH 7a.1, prints a tall sign, underdotted, with a small KI against it, and no bracket and no dot: the `[·]` is read as sign 317. The index makes them, with \*334, one composite, A 641, `'317''67'''334'` at KH 7a.1 (V p. 248, PDF p. 301; V p. 296, PDF p. 349; V p. 301, PDF p. 354), and V p. 180 (PDF p. 233) keeps ]NE apart, `]24` at KH 7a.1.

This commit writes `NE-[?]-KI`, which takes III p. 29 and Younger against GORILA V's A 641 (V pp. 78, 248). A 641 would need glyph and map edits and is not taken. Leaving this commit out keeps NE and KI apart, which is closer to GORILA V than the join.

![GORILA V p. 78 (PDF p. 131), corrigenda to volume III, rows KH 7a and KH 7a.1](evidence/commit-5/KH7a_GORILA_V_78.png)

*GORILA V p. 78 (PDF p. 131), corrigenda to volume III, rows KH 7a and KH 7a.1: a tall sign and a small sign, no bracket.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

![GORILA V p. 248 (PDF p. 301), index of sign 67](evidence/commit-5/KH7a_GORILA_V_248.png)

*GORILA V p. 248 (PDF p. 301), index of sign 67: A 641 at KH 7a.1.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

![GORILA V p. 180 (PDF p. 233), index of sign 24](evidence/commit-5/KH7a_GORILA_V_180.png)

*GORILA V p. 180 (PDF p. 233), index of sign 24: ]24 lists KH 7a.1.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### ARKH 4a .4-5 — `PI-TI-NE-A` becomes `PI-TI-NE-A-[?]`

At commit 15 the record has `PI-TI-NE-A` (token 15 after commit 18). GORILA prints a hyphen and a break: normalised `.5 A-[`, tabular `.4-5 PI TI NE A-[` on III p. 13 (PDF p. 38), no dot; V p. 204 (PDF p. 257) and V p. 180 (PDF p. 233) index `39-37-24-08-[` at ARKH 4a.4-5, no dot, unstarred. Younger has `a.4-5 PI-TI-NE-A-•[`. The drawing on III p. 12 (PDF p. 37) has a short wavy stroke after A along the broken edge, which fits that bullet.

This commit writes `PI-TI-NE-A-[?]`, transliteration only. The counted sign is Younger's alone; it takes that count against GORILA's break.

![GORILA III p. 13 (PDF p. 38), ARKH 4a](evidence/commit-5/ARKH4a_GORILA_III_13.png)

*GORILA III p. 13 (PDF p. 38), ARKH 4a: normalised .5 and tabular .4-5: A-[, with no dot.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![GORILA III p. 12 (PDF p. 37), drawing of ARKH 4a, the end of .5](evidence/commit-5/ARKH4a_GORILA_III_12.png)

*GORILA III p. 12 (PDF p. 37), drawing of ARKH 4a, the end of .5: a short wavy stroke after A.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### MI 2 .1 — `PU` becomes `PU-[?]`

At commit 15 the record has `PU` (token 0). GORILA V p. 57 (PDF p. 110) prints `.1 PU[` in both copies, with the apparatus '.1 Trace de signe à droite.' Younger has `.1 PU-•[`, and a note on Brice's readings, PU-RO or PU-TU.

This commit writes `PU-[?]`, transliteration only. Both point to one sign, but GORILA's text prints only the break and the sign is in its apparatus; the count is Younger's. The crop of MI 2 .3 shows this line and the apparatus.

### SY Za 1 — `JA` becomes `JA-[?]`

At commit 15 the record has `JA` (token 4). GORILA V p. 63 (PDF p. 116) prints `]A TA I *301 WA JA · I DA MI · JA-[` in both copies: a hyphen and a break, no `[·]`. The drawing on V p. 62 (PDF p. 115) has JA at the broken edge and nothing after it. Younger has `]A-TA-I-*301-WA-JA • I-DA-MI • JA-•-[`.

This commit writes `JA-[?]`, transliteration only. The sign is Younger's alone: GORILA prints a hyphen and a break, and counts nothing. Younger's page names ArchEph 2008 in its heading and does not say that the bullet comes from it; that edition was not consulted, and I do not attribute the sign to it. The site's drawing is the same as V p. 62, and its photograph is too rough at that end to judge.

![GORILA V p. 63 (PDF p. 116), SY Za 1, both copies](evidence/commit-5/SYZa1_GORILA_V_63.png)

*GORILA V p. 63 (PDF p. 116), SY Za 1, both copies: the line ends JA-[, with no dot.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### TY 2 .5a, .5b — two signs GORILA V reads and Younger leaves as gaps

At commit 15 the record has `*309C-RU-KA` and `*309-RI-WA-JU` (tokens 27 and 30). GORILA V p. 76 (PDF p. 129) prints `.5α RI RU KA` and `.5β RI DA WA JU`, RI underdotted each time, with no lost sign at either place. GORILA I p. 325 (PDF p. 361) has at .5α a hook on the vase, RU, KA, with no gap, and at .5β an empty `[ ]` before WA. Younger has `.5 *309c+[ ]-RU-KA` and `.5 *309a+RI+[ ]-WA-JU`, both with an empty bracket.

This commit writes `*309C-[?]-RU-KA` and `*309-RI-[?]-WA-JU`, in place, with a mark in the glyph strings. The `[?]` takes GORILA V's count and withholds its reading; Younger prints an uncounted `[ ]`.

![GORILA I p. 325 (PDF p. 361), TY 2, tabular rows .4 and .5](evidence/commit-5/TY2_GORILA_I_325_tab_4_5.png)

*GORILA I p. 325 (PDF p. 361), TY 2, tabular rows .4 and .5: at the first .5 row a hook on the vase, RU, KA, and no gap; at the second an empty [ ] before WA.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

## Commit 21: Lost signs whose first editions were not consulted

*Can be left out: 14 records, 13 files.*

I found these records nowhere in GORILA. Each change rests on Younger's text, and its source was not consulted, unless the section says otherwise: KN Wc 43's rests on the site's own picture as well, and KN Ze 44's on a reading that Younger quotes and doubts. They are checked here against that text and the site's pictures only, as HT Zb 162 was in commit 13. Every drawing cited in this commit is the site's. The commit can be left out: none of commits 16 to 20 and 22 touches its records, and the count lines of commit 22 above it need a rebase (2 conflicts in the test, all visible, no wrong line).

### GO 2 r.4 — `SE` becomes `[?]-SE`

At commit 15 the record has `SE` (token 15). Younger has `r04. •-SE[`. GO 2 is not in GORILA, and Younger's source, Watrous et al. 2015, was not consulted. The site's drawing has on the fourth line one long curved stroke, the upper part of a sign, then the slanted strokes of SE, then the break, and no dot between them.

This commit writes `[?]-SE`, transliteration only. The word's two stored marks stand for the lost sign and for the break after SE.

![GO2r-Facsimile.jpg, enlarged](evidence/commit-6/GO2r_site_GO2r_Facsimile.png)

*`GO2r-Facsimile.jpg`, enlarged: on the fourth line, one long curved stroke, then SE, at the broken lower edge.* (lineara.xyz image; the record credits no source)

### IO Za 11 .a — `NA 𐄁 DA-DA 𐄁` becomes one word

At commit 15 the record has `NA` `𐄁` `DA-DA` `𐄁` (tokens 0–3). Younger has `.a (upper line): ]-NA-[•]-DA-DA-[• • •][  ]`, and quotes 'Davis 2011, 449: upper line, sign 2 could be MI or PI, and sign 5 could be KI; lower line, sign 8 could be MI'. The record is not in GORILA, and Younger's source, Karetsou, Godart and Olivier 1985, was not consulted. The site's drawing has in the upper line NA, one full-height curved stroke in stipple, DA, DA, then three separate traces, and no dot.

This commit writes one token, `NA-[?]-DA-DA-[?]-[?]-[?]`. Younger's trailing `[  ]` is not written: it stands at the line's end, where the stored mark shows the break.

![IOZa11-Facsimile.jpg, enlarged](evidence/commit-6/IOZa11_site_IOZa11_Facsimile.png)

*`IOZa11-Facsimile.jpg`, enlarged: upper line NA, a damaged sign, DA, DA, three traces; lower line, read from the right, ...NU, a ring dot, I NA I DA and one trace.* (lineara.xyz image; the record credits no source)

### IO Za 11 .b — `I-NA-I-DA` becomes `I-NA-I-DA-[?]`

At commit 15 the record has `I-NA-I-DA` (token 7). Younger has `.b (lower line, retrograde): ]U-TI-NU • I-NA-I-DA-•[`, U underlined. The site's drawing has one trace after DA, then stipple and the break. Younger's source was not consulted.

This commit writes `I-NA-I-DA-[?]`, transliteration only: the token already ends in its mark. The drawing above shows this line.

### IO Za 12 .a — a divider for two lone signs

At commit 15 the record has a divider token at the head of the record (token 0), then a second divider. Younger has `.a: ][• •] • JA-SA-`. The record is not in GORILA, and Younger's source, Karetsou, Godart and Olivier 1985, was not consulted. The site's drawing has two small traces under the stipple, a clear ring dot, then JA and SA.

This commit writes a trace-only token of two marks, `[?]-[?]`. The second divider, the ring dot, stays.

![IOZa12-Facsimile.jpg, enlarged, face a at the left](evidence/commit-6/IOZa12_site_IOZa12_Facsimile.png)

*`IOZa12-Facsimile.jpg`, enlarged, face a at the left: two traces, a ring dot, JA, SA.* (lineara.xyz image; the record credits no source)

### IO Za 13 — `𐄁 MA-I` becomes `[?]-MA-I`

At commit 15 the record has `𐄁` `MA-I` (tokens 0–1). Younger has `][•]-MA-I-[`, and names 'Kar.-God.-Ol. 1985'. The record is not in GORILA, and that edition was not consulted. The site's drawing has one damaged sign, its top in stipple, then MA, I and the broken edge, and no dot between the damaged sign and MA.

This commit writes `[?]-MA-I`.

![IOZa13-Facsimile.jpg, enlarged](evidence/commit-6/IOZa13_site_IOZa13_Facsimile.png)

*`IOZa13-Facsimile.jpg`, enlarged: a damaged sign, MA, I.* (lineara.xyz image; the record credits no source)

### KAM Zb 1 — three unread signs as two dividers

At commit 15 the record has `𐄁` `𐄁` (tokens 1–2). Younger has `NU-RO •-•-•`, the three bullets underlined and joined to each other by hyphens, with no hyphen to NU-RO; Younger's sources, Festòs I, 831, and Raison and Pope 1994, p. 225, were not consulted. GORILA V's concordance has no KAM (V pp. 128–129, PDF pp. 181–182), and the site has no picture.

This commit writes one trace-only token of three marks, `[?]-[?]-[?]`. All three bullets are underlined.

![GORILA V pp. 128–129 (PDF pp. 181–182), concordance by site](evidence/commit-6/KAMZb1_GORILA_V_128_129_concordance.png)

*GORILA V pp. 128–129 (PDF pp. 181–182), concordance by site: no Kamilari, Kannia, Petras or Gortyn; Pyrgos with tablets only.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### KAN Za 1 — `A 𐄁 I` is one word

At commit 15 the record has `A` `𐄁` `I` (tokens 0–2). This rests on Younger's text alone: `a. A-[•]-I`, `b. [ ] vestigia`, `c. vestigia`, citing Levi 1959 and Raison and Pope 1994. Raison and Pope was not consulted. Levi (`papers/KANZa1.pdf`), p. 249 (PDF p. 13), gives no reading. No picture tests the reading, and neither Levi's figure nor the site's picture is cited here. I did not find the record in GORILA: it has no site heading in V's concordance (V p. 104, PDF p. 157), Younger cites no GORILA page, and GORILA's site lists have no Kannia or Gortyn (V pp. 128–129, PDF pp. 181–182; IV pp. vii–viii, PDF pp. 8–9).

This commit writes `A-[?]-I`.

### KN Wc 43 — side b's sign stored as a divider

At commit 15 the record has `𐝫` `𐄁`: a bare mark and a divider (tokens 0–1). This does not rest on Younger alone. Younger has 'not in GORILA', `a: vestigia`, `b: [•]`, after Brice 1961 and Hallager 1996. The site's own picture, a cut from an edition, prints '[.]' under the drawing of side b and 'vest. [' under side a. The first editions were not consulted.

This commit writes a trace-only token, `[?]`, for side b. Token 0's bare mark stays: it is side a's vestiges. The record's only tabulation row goes, so its page has an empty reading.

![KNWc43-Facsimile.jpg, enlarged](evidence/commit-6/KNWc43_site_KNWc43_Facsimile.png)

*`KNWc43-Facsimile.jpg`, enlarged: 'sup. mut.' and 'vest. [' at side a, '[.]' at side b.* (lineara.xyz image; the record credits no source)

### KN Ze 44 — `I-WA-JA` becomes `I-[?]-WA-JA`

At commit 15 the record has `I-WA-JA` (token 0). KN Ze 44 has no Younger page of its own and is not in GORILA V's concordance (V p. 109, PDF p. 162). Younger's KH Zb 98 page quotes the reading: 'Owens 1993c sees ... and, following Boskamp 1990, the perplexing drawing on a (ProtoPalatial?) stone block at the NW corner of the KN palace (PM I fig. 98) as another inscription, KN Ze 44, I-•-WA-JA.' Younger doubts that it is writing: 'the latter is still to be seen on site and, to JGY, if it must be interpreted as anything, it looks like an architectural plan.' Owens and Boskamp were not consulted.

This commit writes `I-[?]-WA-JA`, transliteration only: the glyph string holds a mark there. `[?]` means unidentified here, not lost. I do not cite the site's pictures as showing the reading, and show none here: the drawing and the photograph do not show the same marks.

### PE 2 .2 — a gap inside `RU-PI-*305-MI`

At commit 15 the record has `RU-PI-*305-MI` (token 5). Younger has `.2 RU-PI[ ]-*305-MI` 1 F, a gap with no count. The first edition, Tsipopoulou and Hallager 1996, was not consulted for this change. I have read it since (the optional commit 29 rests on it for another document, PE Wy 5: [Commit 29](#commit-29-optional-pe-wy-5-after-its-first-edition)). It counts the gap. Its transliteration has 'RU-PI-[ .... ]-\*305-MI', four points between the brackets (p. 30; its line of sign numbers has 'AB 26-39-[ vest ]-A 305-AB 73'); its two drawings of the lines (fig. 12a, p. 32, and the upper drawing of fig. 12b, p. 33) draw four traces between PI and \*305; the lower drawing of fig. 12b, which sets the text out by entries, puts RU-PI[ and ]-\*305-MI on two rows, the numeral and the fraction on the second; and its count, 'at least eight sign groups', agrees with that drawing, where eight of the nine rows hold a sign group or its traces (the 'vest' of line .1 among them). So the edition has two sign groups here, where Younger has one. The gap without a count that commit 21 writes follows Younger; the edition's four signs and its two sign groups are not written by this PR. On the site's drawing the stretch between PI and the next sign is about four sign-widths long and holds broken traces, none a complete sign; on its photo the tablet's upper break dips into the line across that stretch.

This commit writes `RU-PI-[ ]-*305-MI`, with the stored marks unchanged. A stretch of that length can hold more than one sign, so a word end inside it cannot be excluded: SigLA reads two words here. It stays one token, as at commit 15, and follows Younger's hyphen after the gap.

![PE2-Facsimile.jpg, enlarged](evidence/commit-6/PE2_site_PE2_Facsimile.png)

*`PE2-Facsimile.jpg`, enlarged: on the second line RU, PI, a stretch of traces, then the next signs.* (lineara.xyz image; the record credits no source)

### PE Zg 6 — `I-NA 𐄁 TE` is one word

At commit 15 the record has `I-NA` `𐄁` `TE` (tokens 0–2). Younger has `I-NA-[•]-TE`. The record is not in GORILA. Its first edition, Hallager 2012, pp. 267–268 with fig. 3 (cited in full under [Younger's pages after the site's copy](#youngers-pages-after-the-sites-copy)), prints `.1 I-NA-[•]-TE ·` and says: 'The inscription is, with the exception of the third sign in line .1, clearly readable.' The site's drawing and photograph have four sign places in line 1: the third is an incised curved outline with a tail, fairly complete but not identifiable, and no dot stands between NA and TE. The drawing is that of Hallager 2012, fig. 3, and it has a dot after TE and one after JE, the two dividers discussed under [Younger's pages after the site's copy](#youngers-pages-after-the-sites-copy). The optional commit 28 writes them: [PE Zg 6 under commit 28](#pe-zg-6--a-divider-after-each-word-and-the-lost-line-below).

This commit writes `I-NA-[?]-TE`. `[?]` means unidentified here, not lost.

![PEZg6-Facsimile.png, enlarged](evidence/commit-6/PEZg6_site_PEZg6_Facsimile.png)

*`PEZg6-Facsimile.png`, enlarged: line 1 with the unidentified third sign between NA and TE.* (lineara.xyz image, the drawing of Hallager 2012, fig. 3; the record credits no source)

### PYR Wc 4 a — `TI 𐄁 I-SI` is one word

At commit 15 the record has `TI` `𐄁` `I-SI` (tokens 0–2). Younger has `a.1-2: TI-[•]-I-SI`, and asks: 'Might the unknown sign be the right-hand part of DU, written small as a ligature against the right "leg" of TI? Thus: TI+DU ?'. The record is not in GORILA, and the sources, Rehak and Younger 1995 and Hallager 1996, were not consulted. The site's photograph has a small closed loop against the right leg of the large sign, a sign form and not a dot.

This commit writes `TI-[?]-I-SI`. Younger's own TI+DU ? stays open: `[?]` writes the unknown sign as a separate sign. Token 3, `*829`, stays.

![PYRWc4-Inscription.jpg, enlarged](evidence/commit-6/PYRWc4_site_PYRWc4_Inscription.png)

*`PYRWc4-Inscription.jpg`, enlarged: the large sign, with a small closed loop against its right leg.* (lineara.xyz image; the record credits no source)

### SY Za 8 — `JA-JA` becomes `JA-JA-[?]-[?]-[?]`

At commit 15 the record has `JA-JA` (token 2). Younger has `A-TA-]I-*301-WA-JA • JA-JA[-•-]•-•[`. The record is not in GORILA, and Younger's source, ArchEph 2008, was not consulted. The site's drawing has, after the second JA, a stippled stretch about one sign wide, then two separate traces, then the break.

This commit writes `JA-JA-[?]-[?]-[?]`, with two more marks. The first of the three is a sign counted in a gap, not read; the other two are traces.

![SYZa8-Facsimile.jpg, enlarged](evidence/commit-6/SYZa8_site_SYZa8_Facsimile.png)

*`SYZa8-Facsimile.jpg`, enlarged: JA, a dot, JA, JA, a stippled stretch, two traces.* (lineara.xyz image; the record credits no source)

### SY Za 12 — `A` becomes `A-[?]`

At commit 15 the record has `A` (token 1). Younger has `] • A-•[`, the first bullet and A underlined. The record is not in GORILA, and Younger's source, ArchEph 2008, was not consulted. The drawing set into the site's photograph has a slanted stroke, A, and a short horizontal stroke in stipple at the break.

This commit writes `A-[?]`, transliteration only. Token 0's divider stands for Younger's first bullet and stays: see [Checked, not changed](#checked-not-changed).

![The inset drawing of SYZa12-Inscription.jpg, enlarged](evidence/commit-6/SYZa12_site_SYZa12_inset.png)

*The inset drawing of `SYZa12-Inscription.jpg`, enlarged: a slanted stroke, A, a short stroke at the break.* (lineara.xyz image; the record credits no source)

### SY Zb 7 — `RA-KI-NI-SE` becomes `[?]-RA-KI-[?]-NI-SE`

At commit 15 the record has `RA-KI-NI-SE` (token 0). Younger has `•-RA-KI-•-NI-SE`, SE underlined, with 'the first sign could be any with a single upright hastus (DA, A, MU, SA etc.); the 4th sign could be ZU over WA'. The record is not in GORILA, and Younger's source, ArchEph 2008, was not consulted. The site's picture, a cut of an edition's plate, has six places in its drawing and photograph, and no dot. In the drawing the star-like head can look like a seventh sign; in the photograph its stroke runs into the stem of the same sign.

This commit writes `[?]-RA-KI-[?]-NI-SE`, with a mark between KI and NI in `words` and both strings.

![The drawing in SYZb7-Facsimile.jpg, enlarged](evidence/commit-6/SYZb7_site_SYZb7_strip.png)

*The drawing in `SYZb7-Facsimile.jpg`, enlarged: an upright stroke at the left break, RA, KI, an overwritten sign, a branching sign, a trace at the break.* (lineara.xyz image; the record credits no source)

## Commit 22: Replace signs the records read where the sources read none

*Can be left out: 4 records, 10 files.*

HT 6b's RE, HT 49a's KI and `*370`, and KN Wa 51's MI go, with KN Wb 51's divider for the same unread sign and HT 49a's other place. A letter goes, so each needs its map entries and explorer areas taken out, the only change to `imagemaps.js` in commits 16 to 23. This commit removes readings the site shows, so it is the one most likely to be argued. It is the top data commit of commits 16 to 23, so, with commit 23 left out or rebuilt and the optional commits 24 to 30 left out, it drops clean, with no conflict and no wrong line; with commit 24, 25, 26 or 28 kept it does not, and commits 29 and 30 add nothing to that ([EVIDENCE.md on `pr2-evidence`](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/EVIDENCE.md#leaving-out-commits-24-and-25-or-a-commit-below-them) says what 24 and 25 add, and the sections on [commit 26](#leaving-out-commit-26-or-a-commit-below-it) and [commit 28](#leaving-out-commit-28-or-a-commit-below-it) what those add). The overlays show the boxes that go, on the pictures at commit 15, whose files commits 16 to 23 do not change.

### HT 6b .2-3 — `MA-RI-RE-I` becomes `MA-RI-[?]-I`

At commit 15 the record has `MA-RI-RE-I` (token 7). GORILA I p. 13 (PDF p. 49), tabular copy: `.2-3 MA RI-[·]-I` 3. The normalised copy draws the damaged sign, with the apparatus '.3 Signe 2, peut-être Ψ remodelé à partir d'un †, l'appendice à droite étant peut-être palimpsestique', and a note under the tabular copy gives MA RI, Ψ underdotted, I as 'Peut-être'; Ψ is sign 27, RE (V p. 185, PDF p. 238). V p. 70 (PDF p. 123) has a row HT 6b.3, 'Trou accidentel à la fin de la ligne', a note on a hole with no change of reading. V p. 263 (PDF p. 316) and V p. 220 (PDF p. 273) index `80-53-[.]-28` at HT 6b.2-3, unstarred, and `80-53-27-28` with a star. Younger has `b.2-3 MA-RI-[•]-I` 3, and 'b.2-3 or: MA-RI-RE-I'.

This commit writes `MA-RI-[?]-I`. RE's glyph becomes the mark in `words` and both strings, and RE's entry 12 (word 5) and area 12 go from both images. RE is both editions' alternative; neither reads it in its text. Without the `[?]` the change would make a false word, MA-RI-I.

![GORILA I p. 13 (PDF p. 49), HT 6b, both copies, apparatus and the note under the tabular copy](evidence/commit-7/HT6b_GORILA_I13.png)

*GORILA I p. 13 (PDF p. 49), HT 6b, both copies, apparatus and the note under the tabular copy: tabular .2-3 MA RI-[·]-I.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![GORILA V p. 263 (PDF p. 316), index of sign 80](evidence/commit-7/HT6b_GORILA_V263.png)

*GORILA V p. 263 (PDF p. 316), index of sign 80: 80-53-[.]-28 at HT 6b.2-3, and the starred row with sign 27.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

![HT6b-Facsimile, before and after](evidence/commit-7/HT6b-Facsimile_before_after.jpg)

*`HT6b-Facsimile`: before, entry 12 (green), RE, word 5, with explorer area e12 on the same sign; after, both are gone, and the later entries and areas are numbered one lower. No other box moves.* (lineara.xyz image, a crop of the GORILA I plate, © École française d'Athènes; boxes from `items_image_map.js` and `imagemaps.js` before and with this commit)

![HT6b-Inscription, before and after](evidence/commit-7/HT6b-Inscription_before_after.jpg)

*`HT6b-Inscription`: the same on the photo. Its last entry, the fraction, has no box, so it pairs 33 areas with 34 letters before and 32 with 33 after.* (lineara.xyz image, a crop of the GORILA I plate, © École française d'Athènes; boxes from `items_image_map.js` and `imagemaps.js` before and with this commit)

### HT 49a .1 — `𐄁 RA₂-DU` becomes `[?]-RA₂-DU`

At commit 15 the record has `𐄁` `RA₂-DU` (tokens 2–3). GORILA I p. 93 (PDF p. 129) prints `.1 [·]-RA2 DU[` in the normalised copy and `.1 ][·]-RA2 DU[` in the tabular copy, DU underdotted, no divider, with the apparatus '.1 Premier signe incertain' and a sign 'possible'. V p. 256 (PDF p. 309) indexes `][.]-76-51[` at HT 49a.1, unstarred, and `]16-76-51[` with a star. V p. 72 (PDF p. 125) has no row at .1. Younger has `a.1 [•]-RA2-DU[`, and 'a.1 or: ]QA-RA2-DU'.

This commit writes `[?]-RA₂-DU`. The tabular copy and the index print a break before the lost sign, so the `[?]` does not say that a word began here. The right-hand mark stays for the break after DU, apart from the lost sign. This place goes with the rest of the record, so that one record is in one commit.

![GORILA I p. 93 (PDF p. 129), HT 49a, normalised copy and apparatus](evidence/commit-7/HT49a_GORILA_I93_normalised.png)

*GORILA I p. 93 (PDF p. 129), HT 49a, normalised copy and apparatus: .1 [·]-RA2 DU[; .3 SU KI; .6 the U-like sign.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![Same page, tabular copy](evidence/commit-7/HT49a_GORILA_I93_tabular.png)

*Same page, tabular copy: .1 ][·]-RA2 DU[; .3 SU KI[; .6 the two logograms.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

### HT 49a .3 — `SU-KI` becomes `SU-[?]`

At commit 15 the record has `SU-KI` (token 14). GORILA I p. 93 (PDF p. 129) reads `.3 SU KI`, KI underdotted, and in the tabular copy `SU KI[`. GORILA V p. 72 (PDF p. 125), row HT 49a.3, replaces it: normalised `SU-[·]`, tabular `SU-[·][`, and in the apparatus SU KI, SU TU and SU PU2 are 'difficiles'. V p. 233 (PDF p. 286) indexes `58-[.][` at HT 49a.3, unstarred, with no SU-KI row. Younger has `a.3 SU-[•][`.

This commit writes `SU-[?]`, as GORILA V's corrigendum and Younger have it, against I p. 93. KI's glyph goes from `words` and both strings, and the token keeps its one mark, which shows the lost sign and the break after it. KI's entry 11 (word 7) and area 9 go from both images.

![GORILA V p. 72 (PDF p. 125), corrigenda to volume I](evidence/commit-7/HT49a_GORILA_V72.png)

*GORILA V p. 72 (PDF p. 125), corrigenda to volume I: rows HT 49a.3 (SU-[·], SU-[·][, and the apparatus) and HT 49a.6 ([·] in both columns).* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

### HT 49a .6 — `*370` becomes `[?]`

At commit 15 the record has `*370` (token 30). GORILA I p. 93 (PDF p. 129) has at .6 a U-like sign, underdotted, with 1, then an arrow-like sign with 1. GORILA V p. 72 (PDF p. 125), row HT 49a.6, replaces the first by `[·]` in both columns, and its apparatus calls two shapes 'difficiles'. V p. 310 (PDF p. 363) has sign 370 at HT Wa 1854 only. Younger has `a.6 [•]` 1 in the logogram column, then \*312 1.

This commit writes a trace-only token, `[?]`, as GORILA V's corrigendum and Younger have it, against I p. 93. The glyph of `*370`, which no edition reads here, goes from all three glyph fields; its entry 23 (word 15) and area 21 go from both images, and the later word numbers fall. The crops of HT 49a .1 and .3 show this line. The overlays below show the boxes of all three places.

![HT49a-Facsimile, before and after](evidence/commit-7/HT49a-Facsimile_before_after.jpg)

*`HT49a-Facsimile`: before, entries 11 (KI, word 7) and 23 (\*370, word 15), in green, with explorer areas e9 and e21; after, all four are gone. The word numbers fall by one for the divider at the head of the record, and by one more after \*370, whose `[?]` is a trace-only token. No other box moves.* (lineara.xyz image, a crop of the GORILA I plate, © École française d'Athènes; boxes from `items_image_map.js` and `imagemaps.js` before and with this commit)

![HT49a-Inscription, before and after](evidence/commit-7/HT49a-Inscription_before_after.jpg)

*`HT49a-Inscription`: the same on the photo.* (lineara.xyz image, a crop of the GORILA I plate, © École française d'Athènes; boxes from `items_image_map.js` and `imagemaps.js` before and with this commit)

### KN Wa 51 — `MI` becomes `[?]`

At commit 15 the record has `MI` (token 0). KN Wa 51 is not in GORILA. Its first edition, E. Hallager, 'Four inscribed hanging nodules in the Heraklion Museum' (1995; `papers/KNWa50.pdf`), p. 10 (PDF p. 4), prints 'Side C (Fig.3b): two incised lines, Linear A inscription ?: vest.' and writes: 'It is not certain that these incisions are from a Linear A inscription: they do not fit with any known signs on hanging nodules, but AB 73 (MI), with the upper part rather closed as found on several Hagia Triada tablets, would not be incompatible with the remains on Wa 51.' Fig. 3c on p. 11 (PDF p. 5) has two strokes and no complete sign. Younger has no page under this number; the commentary's KN Wb 51 is the same nodule, HM 369, with 'a: •'.

This commit writes `[?]`. It is `[?]` and not a bare mark, which is how the site stores vestiges, because Younger's bullet counts one sign; Hallager prints 'vest.' and counts nothing. The gloss 'liquid?' goes, and the sign's entry and area go from both images, which leaves both lists empty. The page has an empty reading, with commit 23 too: its only sign is unread.

![First edition, p. 10 (PDF p. 4)](evidence/commit-7/KNWa51_Hallager1995_p10_text.png)

*First edition, p. 10 (PDF p. 4): 'two incised lines, Linear A inscription ?: vest.', and the paragraph on the inscription.* (E. Hallager, 'Four inscribed hanging nodules in the Heraklion Museum', Proceedings of the Danish Institute at Athens I, Athens 1995; lineara.xyz `papers/KNWa50.pdf`)

![First edition, p. 11 (PDF p. 5), Fig. 3](evidence/commit-7/KNWa51_Hallager1995_p11_Fig3.png)

*First edition, p. 11 (PDF p. 5), Fig. 3: a, face A with the seal impression; b, face C with the inscription; c, the facsimile.* (E. Hallager, 'Four inscribed hanging nodules in the Heraklion Museum', Proceedings of the Danish Institute at Athens I, Athens 1995; lineara.xyz `papers/KNWa50.pdf`)

![KNWa51-Facsimile, before and after](evidence/commit-7/KNWa51-Facsimile_before_after.jpg)

*`KNWa51-Facsimile`: before, entry 0 (green), MI, and explorer area e0; after, both lists are empty.* (lineara.xyz image, Hallager 1995, Fig. 3c; the record credits 'Hallager'; boxes from `items_image_map.js` and `imagemaps.js` before and with this commit)

![KNWa51-Inscription, before and after](evidence/commit-7/KNWa51-Inscription_before_after.jpg)

*`KNWa51-Inscription`: the same on the photo.* (lineara.xyz image, Hallager 1995, Fig. 3; the record credits 'Hallager'; boxes from `items_image_map.js` and `imagemaps.js` before and with this commit)

### KN Wb 51 — the same nodule, its bullet stored as a divider

At commit 15 the record has a divider token, the record's only token (token 0). Younger has 'KN Wb 51 (HMs 369; findspot unknown)', `a: •`, and a ring impression on side b. Hallager's KN Wa 51 (p. 10, PDF p. 4) is HM 369 too, with the same seal subject. A lone bullet with nothing to divide is no divider. The count of one is Younger's, as at KN Wa 51.

This commit writes a trace-only token, `[?]`, in all three arrays. The record stays. It has no image map, so no box moves; its only tabulation row goes, so its page has an empty reading, with commit 23 too.

## Commit 23: Optional: item pages show the lost sign

*Optional: 63 item pages and 4 other files, 67 files.*

Item pages never read the transliteration: they print the tabulation in `items_analysis/supplement.json`, which has no cell for a lost sign. Without this commit 33 words print without an inner lost sign or gap, 19 of them new: 18 joined words such as PA-A, and HT 6b's MA-RI-I (commit 15 prints PA `*900` A there), and 14 as they already do. 49 more do not show a lost sign at an edge, and 14 lone tokens show nothing.

This commit is the first change to the site's code in this pull request: eight lines added and two removed in the notebook's cells 3 and 8, a row U+1076B `[?]` in `items_analysis/syllables.txt` and `ideograms.js`, 101 tabulation cells in `items_analysis/supplement.json`, and 63 item pages regenerated, all among the 81 records. It touches no map: a lost-sign cell takes no entry, so `items_image_map.js` stays as commit 22 leaves it, and it does not touch `wordsInCorpus`. Each of the 101 cells prints in all four reading blocks, `[?]` in the ASCII blocks and the mark in the Linear A blocks, so PA-A prints PA-[?]-A. Taking the cells out of the 63 pages gives commit 22's pages byte for byte. The screenshots are under [The notation on the explorer and the item pages](#the-notation-on-the-explorer-and-the-item-pages).

The 14 lone tokens (18 signs) and the 3 gaps get no cell and do not print, so KN Wa 51, KN Wb 51 and KN Wc 43 have empty readings with this commit too: their only signs are unread. PE 2's and PR Za 1's pages do not change.

The commit can be left out, with no effect on the data. Its cells stand in the records of commits 17 to 22, so each of these can be left out only with it left out or rebuilt. Keeping it with one of those left out gives no reliable warning. Without commit 21, `supplement.json` has 5 conflicts, and 5 more records merge clean and wrong, with 8 lost-sign cells for signs those records do not hold. Without commit 20 it has 1 conflict, and 8 more records merge so, with 10 such cells. Commit 22's 3 cells all conflict. Commit 17 never touches `supplement.json`, so its 14 cells merge clean and wrong, in 8 records. Without commit 19, MI2's one cell conflicts, in `supplement.json` and on MI2's page. I can provide that rebuild.

## Commit 26: Optional: read the second sign of IOZa2 .2 as DA: I-DA-[?]

*Optional: 1 record, 7 files.*

Commit 20 wrote the last word of IO Za 2 .2 as `I-[?]-[?]`. It followed Younger's `I-•-•[` against GORILA V's `I DA-[`, and it left DA out, which 'would add a glyph'. That was Younger's page as the site copied it. The page changed afterwards: in the last state that the Wayback Machine holds it reads `I-DA-•[`, with DA underlined. Another of Younger's pages of texts, 'Presumably Religious Inscriptions', has `I-DA-[` at this place, with no mark of doubt, in its [capture of 2013-11-11](https://web.archive.org/web/20131111225324/http://www.people.ku.edu/~jyounger/LinearA/religioustexts.html), and the archive's index gives the same content for every later capture, the last of 2023-06. The two editions no longer differ on the second sign, so this commit writes DA and gives it its box. It and the optional commits 27 to 30 are the only commits of this pull request that rest on a later state of Younger's pages than the site's `commentary/` files; [Younger's pages after the site's copy](#youngers-pages-after-the-sites-copy) says how far the two states were compared and what else differs.

The commit is optional; commit 27, which comes after it, does not need it. It changes the token that commit 20 wrote, after commit 18 removed the false divider behind it, so it needs both. Left out, IO Za 2 keeps commit 20's `I-[?]-[?]`, and nothing else changes.

### IO Za 2 .2 — `I-[?]-[?]` becomes `I-DA-[?]`

At commit 25 the last token of the record is `I-[?]-[?]` (token 15, word 14), `𐘚𐝫𐝫` in `words`: commit 18 removed the divider after I ([its section](#io-za-2-2--the-divider-after-i-goes)), and commit 20 wrote the two lost signs ([its section](#io-za-2-2--i-becomes-i---against-gorila-vs-i-da-)).

GORILA V p. 19 (PDF p. 72) reads DA, with no dot under it: the normalised copy has `I` at the end of b.2 and `DA-[` on c.2, the tabular copy `I DA-[`, and V p. 188 (PDF p. 241) indexes `28-01-[` at IO Za 2b-c.2, unstarred. The drawing on V p. 18 (PDF p. 71) has strokes at the foot of side c, where the photograph beside it shows little.

Younger's text in the site's commentary file is `.2: SI-RU-TE • TA-NA-RA-TE-U-TI-NU • I-•-•[`, and the Wayback Machine's [capture of 2019-04-16](https://web.archive.org/web/20190416192926/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html) of Younger's page has the same. Its [capture of 2023-11-03](https://web.archive.org/web/20231103092052/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html) has `.2: SI-RU-TE • TA-NA-RA-TE-U-TI-NU • I-DA-•[`, with DA underlined, Younger's mark for what is uncertain. That is the last capture with the page's text: the archive's index shows this content from 2023-08-05 to 2024-01-09, and error pages from 2024-02-24 on. Both states keep the remark 'Line 2 is problematic, but probably ended with a word of 6 signs, the first of which is I- (for the second sign, GORILA reads DA, but it could be something else)'. So Younger now prints GORILA's sign and keeps the doubt, in the underline and in the remark.

This commit writes `I-DA-[?]`. In `words` and both strings DA's glyph (U+10600) stands after I, and one mark stays for the one lost sign: `𐘚𐘀𐝫`. The `[?]` stays as commit 20 wrote it: it is the sign after DA that Younger's last bullet counts, where GORILA prints a hyphen and a break. `translatedWords` repeats the reading, as it did at commit 20; the site's gloss of the whole word I-DA, 'Mt Ida' in five records, is not used for a word that goes on.

A letter is added, so each image gets a map entry and an explorer area, the reverse of commit 22's removals. `items_image_map.js` gains an entry for DA in word 14, after I, on both images (43 entries where commit 25 has 42), and `imagemaps.js` a 36th area for the 36th letter. On the drawing the box is on the strokes at the foot of side c. On the photograph it marks the same place, though little can be made out there. No other box moves.

The record's tabulation in `supplement.json` has a row for each stretch of a line on one side of the vessel, and a word that runs round a corner is cut between two rows: TA-NA-RA-TE-U-TI-NU is cut after RA, where GORILA's a.2 ends. GORILA has I at the end of b.2 and DA on c.2, so DA and the cell of the lost sign after it open a seventh row, where commit 23 put two cells behind I in the sixth. The item page prints word 14 on two lines, I and then DA [?], as it prints the record's four other words that run round a corner. Commit 23's 101 cells are 100 with this commit: of the 119 lost signs that commits 16 to 23 write, one is now read. DA's Status of Reading is left empty, like every cell of this record; `doubtful` would follow Younger's underline, and GORILA prints no dot.

![GORILA V p. 19 (PDF p. 72), IO Za 2, normalised copy by sides](evidence/commit-3/IOZa2_GORILA_V_19_norm.png)

*GORILA V p. 19 (PDF p. 72), IO Za 2, normalised copy by sides, shown under commit 18 too. The first line shown is b.2, whose 'b' stands above the crop: it ends TE U TI NU · I. Then c.1, and c.2 with DA-[ and no dot under DA.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

![GORILA V p. 18 (PDF p. 71), IO Za 2, side c: photograph and drawing](evidence/commit-26/IOZa2_GORILA_V_18_side_c.png)

*GORILA V p. 18 (PDF p. 71), IO Za 2, side c, photograph and drawing: the drawing has strokes at the foot of the side, under the two SA; V p. 19 reads DA on c.2.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

![IO Za 2, the drawing's map at commit 25 and with commit 26](evidence/commit-26/IOZa2-Facsimile_before_after.jpg)

*The drawing's map, sides b and c, at commit 25 and with commit 26. Each box is an entry of `items_image_map.js`, labelled "index:label (word)", and the explorer's areas in `imagemaps.js` are the same boxes in the same order. The new entry 42, DA (word 14), which is also the explorer's new area 35 ("e35"), is green, on the strokes at the foot of side c. No other box moves.* (lineara.xyz image `IOZa2-Facsimile.jpg`, a crop of the GORILA V plate, © École française d'Athènes; boxes from `items_image_map.js` at commit 25 and with commit 26)

![IO Za 2, the photograph's map at commit 25 and with commit 26](evidence/commit-26/IOZa2-Inscription_before_after.jpg)

*The photograph's map, the same two sides: the new entry and area are at the same place, where the photograph shows little.* (lineara.xyz image `IOZa2-Inscription.jpg`, a crop of the GORILA V plate, © École française d'Athènes; boxes from `items_image_map.js` at commit 25 and with commit 26)

### What follows for counts, tags and search

The site counts and tags a word that ends in a lost sign as its read signs: commit 20's `I-[?]-[?]` stood under I's key and carried I's tags, 'logogram' and 'Appears at 7 find sites'. With DA read, the same rule puts the token with I-DA:

- **`wordsInCorpus`.** I goes from 38 to 37 and I-DA from 5 to 6, and I-DA's line moves to the words counted six times. These are the table's counts: for I it stands one below the records, on master too.
- **Tags.** The token gets the tags that the file gives I-DA at NE Za 1, PK Za 17 and PK Za 18: 'place name', 'word', 'Appears at 3 find sites', 'word or logoram' and 'head word elsewhere', with 'lacuna at end'. At ZA 21b and ZA 24a the file has 'head word' and 'recurring head word' in place of 'head word elsewhere'. 'Appears at 3 find sites' is the file's count for I-DA; Iouktas would be a fourth site, and corpus-wide tags stay as computed, here as in the rest of the pull request.
- **Explorer.** The token's tooltip shows '5 other instances of this word', and the five I-DA tokens (NE Za 1, PK Za 17, PK Za 18, ZA 21b, ZA 24a) show 5 where they showed 4. A click on the token, or on I-DA in PK Za 18 or ZA 21b, shows the six records. The word chart takes its heading from the first match in the file, which is now IO Za 2, so the chart of the six is headed `I-DA-[?]`.
- **Search.** `I-DA` finds 39 records where it found 38. `"I-DA"` in quotes still finds the five records with the whole word, `"I-DA-[?]"` finds IO Za 2, and `"I-[?]-[?]"` finds nothing.

If an incomplete word should not be counted with I-DA, this commit should be left out. The commentary on the item page is the site's copy of Younger's page and still shows `I-•-•[`: this pull request edits no commentary file.

### Leaving out commit 26, or a commit below it

Commit 26 can be left out with no other change. It needs commits 18 and 20, whose token it changes. It comes after commit 25 and needs neither it nor commit 24: `git merge-tree` picks it onto commit 23 with no conflict; the picked files, parsed, are commit 23's with IO Za 2's record, maps, tags, tabulation and page as commit 26 has them and the two count lines moved, and nothing else; and commits 24 and 25 picked on top of that give commit 26's files. Commit 25's message says that no commit is written on it, and with commit 26 alone that still held in effect: reverting commit 24 or 25 with commit 26 kept conflicts nowhere. Commit 27 changes it: [Leaving out commit 27, or a commit below it](#leaving-out-commit-27-or-a-commit-below-it).

With commit 26 kept, leaving out an earlier commit costs more for six commits. Each of commits 1 to 25 was reverted with `git merge-file`, once on commit 25 and once on commit 26, in the seven files that commit 26 changes. The conflicts were as many on both for commits 1 to 15, 17, 19, 24 and 25. Reverting commit 23 conflicts six times in two files where it did not conflict: in five places of `items/IOZa2.html` and in IO Za 2's last two rows in `supplement.json`, which hold commit 23's lost-sign cell. Reverting commit 20 conflicts nine times more, in IO Za 2's lines of `LinearAInscriptions.js`, of the notebook's copy and of `annotations.js`. Reverting commit 18 conflicts three times more, in IO Za 2's two maps and in its tabulation. Reverting commit 16, 21 or 22 conflicts once more, in a count line of `wordsInCorpus`: I's line for commits 16 and 21, and for commit 22 a line next to I-DA's new place. So commit 23, which otherwise reverts with no conflict, needs commit 26 left out or rebuilt as well, and commit 22 does not drop clean with commit 26 kept. The same reverts with commits 24 and 25 left out, on commit 23 and on commit 26 picked onto it, give the same six increases. No rebase by picks was run. I can provide commit 26 rebuilt for a series without commit 23, or for one without commit 20, where it would write `I-DA-[?]` on commit 18's `I`.

### What was run for commit 26

The reading was read on the printed pages and in both captures of Younger's page, and a second time, independently, after the build. The built commit was checked against commit 25 by script, in 50 checks, none failing: only IO Za 2 differs, its arrays stay in step, the glyph fields hold one mark for the one lost sign, the maps and explorer lines equal commit 25's with the one entry and the one area added, each of the 36 letters pairs with its own area on both images, the count table moves by the two lines, and the tabulation and the item page change in IO Za 2's last word only.

In Chrome 157, on a local copy of the site with the real pictures, at commit 25 and with commit 26: IO Za 2 and seven other records in the explorer (the five with I-DA, IO Za 11 and KH 94), clicks on the tokens of IO Za 2, PK Za 18 and ZA 21b, the item pages of IO Za 2 and four other records, and 15 search terms. No page error comes from this commit. The search pass ran with pictures blocked, and the `drawImage` errors logged in it, at commit 25 too, did not arise when the three terms were run again with real pictures. Not opened for this commit: the charts pages, the network page and `relations/`. IO Za 2 is in no transaction; on `relations/` the same 129 labels occur in no record with commit 26 as at commit 25, and on `inscriptionsandwords` the five words on IO Za 2's seven edges still occur in it.

## Commit 27: Optional: four readings that the edition and Younger share

*Optional: 4 records, 10 files.*

At four records the printed edition and the last state of Younger's pages that the Wayback Machine holds agree in a reading that the record does not have: other signs at HT 154 .1 and HT 97b, a break and a division at LACH Za 1, two dividers, two breaks and a shorter last word at PK Za 27. The printed edition is, at HT 154 .1, GORILA V's corrigenda and index, which replace GORILA I's TI; at HT 97b, GORILA I's own three signs, which V's corrigenda and index keep; and at LACH Za 1 and PK Za 27, which are not in GORILA, their first editions, which the site serves in `papers/`. The site's copy of Younger's pages, of 2019, read `TI-[` at HT 154 .1 and `SA-RA2` at HT 97b, and had no entry for LACH Za 1 or PK Za 27. This commit writes the signs, breaks and dividers that the two share.

The four are the places where, when the commit was drawn up, I had read the printed edition against Younger's last page and found the two to agree against the record. They are not a full list of the rows in which Younger's later text differs from the record: [Younger's pages after the site's copy](#youngers-pages-after-the-sites-copy) names those at the records of this pull request, there are more at records that it does not touch (PH 22 a, PH 9 and ZA Zg 34 among them), and nothing is proposed for any of them here. At HT 8b GORILA V's corrigenda set \*188 apart from the word before it, as Younger's last page does, against the record; GORILA V's index keeps the groups, and that row is left too. Two more are of the same kind as the four: at PE Zb 7 .b and at PE Zg 6 the first edition, which I read after this commit had been drawn up, and Younger's last page agree against the record. The optional commit 28 writes them: [Commit 28](#commit-28-optional-corrections-from-editions-or-youngers-last-page).

Where the two differ, each section below says which is written: at HT 97b the division into three items is GORILA's, and Younger joins SA and \*332 with a hyphen; at LACH Za 1 and PK Za 27 what only the edition prints is not written. Like commit 26, the commit rests on a later state of Younger's pages than the site's `commentary/` files: [Younger's pages after the site's copy](#youngers-pages-after-the-sites-copy) says how the two states were compared.

The commit is optional; the optional commit 28 comes after it. No earlier commit touches the four records: at commit 26 each record, its maps and its explorer areas are as on master (9c81beb), and so are their tags, tabulations and item pages. Left out, the four records keep the text of commit 26, and nothing else changes, but for a count line of commit 28 and a region of count lines of commit 29 if those are kept. It does not need commit 26, and it needs earlier commits only through count lines of `wordsInCorpus`: [Leaving out commit 27, or a commit below it](#leaving-out-commit-27-or-a-commit-below-it).

The editions' marks of doubt are quoted below, not left out. Both sources mark \*21F at HT 154, \*332 and E at HT 97b and U at PK Za 27 as doubtful. The site writes no underdot or underline in the word fields, and its place for doubt, the Status of Reading of each tabulation cell in `items_analysis/supplement.json`, stays empty in the four records, as every cell of their tabulations is; `doubtful` would follow both sources at those four signs.

### HT 154 .1 — `TI` becomes `*21F`

At commit 26 the token of line .1 is `TI` (token 3), `𐘠𐝫` in `words`: TI and a break mark. The record has no image map; its explorer pairs six letters with six areas on each picture.

GORILA I p. 243 (PDF p. 279) prints `.1 *516 · TI-[ ]100[` in the normalised copy, the 100 underdotted too, and `.1 TI-[` in the tabular copy, TI underdotted in both. GORILA V p. 75 (PDF p. 128), in the corrigenda, has a row HT 154.1 with `21f-[` in the normalised and in the tabular column, the sign underdotted, and V p. 176 (PDF p. 229), the index of sign 21f, lists `21f-[` at HT 154.1 in its class D, the 1 of the reference underdotted. So GORILA V replaces TI with \*21F, and doubts the sign as GORILA I doubted TI.

Younger's text in the site's commentary file is `.1 TI-[`, TI underlined, under the heading '(GORILA I: 242-243)', and the Wayback Machine's [capture of 2019-04-16](https://web.archive.org/web/20190416193018/http://www.people.ku.edu/~jyounger/LinearA/HTtexts.html) of Younger's Haghia Triada page has the same. Its [capture of 2023-12-08](https://web.archive.org/web/20231208100907/http://www.people.ku.edu/~jyounger/LinearA/HTtexts.html), the last with the page's text, has `.1 QIf-[`, QIf underlined, and the heading cites 'V: 75' beside GORILA I. QIf is Younger's name for sign 21f, as in `A-SE-TU-QIf` at PH 2 .1, where GORILA reads A-SE-TU-\*21F. Both now read \*21F and a break, and both mark the sign as doubtful.

This commit writes `*21F` for TI: U+10610 in `words` and in both strings, where U+10620 stood, and `*21F` in `transliteratedWords` and `translatedWords`. The break mark stays: `𐘐𐝫`. No other token changes, and the explorer keeps its six areas. The gloss is the label `*21F`, not 'ewe', the site's gloss of the 16 other \*21F tokens: here the sign opens a group whose end is lost, `21f-[`. The token takes the tags that `annotations.js` gives the lone \*21F elsewhere, 'commodity', 'Haghia Triada' and 'Phaistos', with 'lacuna at end' and 'head word elsewhere', where TI's were 'logogram', 'transaction sign', 'Appears at 6 find sites' and 'word or logoram'. 'commodity' comes with the word's key, as 'place name' did with commit 26's I-DA-[?]; it is not a reading of the sign.

![GORILA I p. 243, V p. 75 and V p. 176, HT 154 .1](evidence/commit-27/HT154_GORILA_I_243_V_75.png)

*Top: GORILA I p. 243 (PDF p. 279), HT 154 .1 in the normalised and the tabular copy: TI-[, TI underdotted. Middle: GORILA V p. 75 (PDF p. 128), the corrigenda, row HT 154.1: 21f-[, underdotted, in the normalised and the tabular column. Bottom: GORILA V p. 176 (PDF p. 229), the index of sign 21f: class D, 21f-[ at HT 154.1.* (GORILA I and V (L. Godart and J.-P. Olivier 1976, 1985), © École française d'Athènes)

### HT 97b — `SA-RA₂` becomes `SA`, `*332` and `¹⁄₄`

At commit 26 side b of HT 97b is one token, `SA-RA₂`, `𐘞𐘽` in `words` and in `parsedInscription`; on each picture SA has a box, and a second box, labelled RA₂, covers the two signs after it. The record's `transcription` already stores three glyphs, SA, A332 and the fraction E, `𐘞𐙸𐝃`, so the record disagrees with itself.

GORILA I p. 159 (PDF p. 195) draws three signs in both copies, SA, 332 and the fraction E, with no hyphen and no dot. GORILA V p. 73 (PDF p. 126), in the corrigenda, has a row HT 97 b with the same three signs in the tabular column, each underdotted. GORILA V's index files each of them by itself at HT 97b. On p. 196 (PDF p. 249) SA stands in class A as 'A [2?]', which by the key on V pp. 138–139 is a one-sign word ('[2] « Mot monosyllabique »'), with a query, where the same page files HT 27b's SA as '[4?]', a logogram ('[4] « logogramme »'); the group 31-76, SA-RA₂, names no HT 97b. On p. 301 (PDF p. 354) 332 stands as 'A [4]', a logogram, at HT 97b and HT 107.3. On p. 317 (PDF p. 370) E is listed at '97.b'.

Younger's text in the site's commentary file is `b. SA-RA2`, both signs underlined, with the note 'GORILA seems to read SA \*332 E (fraction)', and the [capture of 2019-04-16](https://web.archive.org/web/20190416193018/http://www.people.ku.edu/~jyounger/LinearA/HTtexts.html) has the same. The [capture of 2023-12-08](https://web.archive.org/web/20231208100907/http://www.people.ku.edu/~jyounger/LinearA/HTtexts.html) has `b. SA-*332 E` in the logogram column, \*332 and E underlined, and the note: 'I give the reading that GORILA draws (GORILA 1, pp. 158) but the resulting signgroup \*31-\*332 \*704/E is not listed in its "Index des Signes", vol. 5, p. 197; it is cited as if sign \*332 were by itself, GORILA 5, p. 301', and further on: 'Is it possible that the signgroup on HT 97b is a badly written \*31-\*76 SA-RA2'. So both now print the three signs and both doubt them, and Younger keeps the record's SA-RA₂ as an open question. I. Tzachili and A. Karnava, 'An inscribed lychnos base from Akrotiri, Thera', *Minos* 39, 2016, 27–40 (the site's `papers/THEZb15.pdf`), p. 34, call 332 'attested only twice in Ayia Triada, once as a syllabogram (HT 97b) and once as a logogram (HT 107b.3)', and note 11 says: 'Although in HT 97b A 332 appears as a part of a group of signs, the editors of GORILA consider it as a logogram. Here, it is taken as a syllabogram, as I believe it functions in the above tablet.'

The two do not share the division. GORILA prints the three signs with no hyphen and indexes each by itself; Younger joins SA and \*332 with a hyphen into a group. The site's fields cannot hold the three signs without dividing them, so this commit takes GORILA's division, after its corrigendum and its index and after Younger's own statement that the line gives what GORILA draws: three tokens, `SA`, `*332` and `¹⁄₄` in `transliteratedWords` and `translatedWords`, `𐘞` `𐙸` `𐝃` in `words`, and `𐘞𐙸𐝃` in `parsedInscription`, which now equals the transcription. The glosses are the labels. `SA` is not glossed 'flax', the site's gloss of SA as a logogram, since GORILA's index files this SA as a one-sign word, with a query, and not as the logogram; for the same reason SA is tagged as a word, 'word', 'Haghia Triada', 'Arkhalkhori' and 'word or logoram', with 'head word', and not with the lone SA's 'logogram', 'commodity' and 'transaction sign'. `*332` keeps HT 107's 'logogram' and 'word or logoram', with 'assigned number', since the fraction follows it, and takes 'Unique to find site, occurs repeatedly', since it now stands twice at one site; `¹⁄₄` takes 'number', 'fraction' and 'head word elsewhere'.

A letter is added. On both pictures the RA₂ box (x 197–299 on the drawing, x 251–360 on the photograph) covers the two signs after SA, and it is cut where they meet, at x 250 on the drawing and at x 310 on the photograph, into the boxes of `*332` (word 1) and `¹⁄₄` (word 2), each with the old box's top and height. SA keeps its box. `imagemaps.js` follows: three areas for three letters on each picture, where commit 26 has two. The item page prints three words for one.

![GORILA I p. 159 and V p. 73, HT 97b](evidence/commit-27/HT97b_GORILA_I_159_V_73.png)

*GORILA I p. 159 (PDF p. 195), HT 97b in both copies: three signs, SA, 332 and the fraction E, with no hyphen. GORILA V p. 73 (PDF p. 126), the corrigenda, row HT 97 b: the three signs, each underdotted.* (GORILA I and V (L. Godart and J.-P. Olivier 1976, 1985), © École française d'Athènes)

![HT 97b, the drawing's map at commit 26 and with commit 27](evidence/commit-27/HT97b-Facsimile_before_after.jpg)

*`HT97b-Facsimile.jpg`, the site's drawing: the image-map entries of commit 26 (left) and commit 27 (right), each labelled index:label (word) and its explorer area, on a strip under the picture joined to the box by a line; entries that commit 27 changes or adds in green; box-less entries listed in the header. The RA₂ box covered both signs after SA; with commit 27 it is cut between them into `*332` (word 1) and `¹⁄₄` (word 2).* (lineara.xyz image `HT97b-Facsimile.jpg`, a crop of the GORILA I plate, © École française d'Athènes; boxes drawn from `items_image_map.js` and `imagemaps.js`)

![HT 97b, the photograph's map at commit 26 and with commit 27](evidence/commit-27/HT97b-Inscription_before_after.jpg)

*`HT97b-Inscription.jpg`, the site's photograph, image-map entries of commit 26 (left) and commit 27 (right), each labelled index:label (word) and its explorer area, on a strip under the picture joined to the box by a line; entries that commit 27 changes or adds in green; box-less entries listed in the header. The cut stands in the gap between the two signs.* (lineara.xyz image `HT97b-Inscription.jpg`, a crop of the GORILA I plate, © École française d'Athènes; boxes drawn from `items_image_map.js` and `imagemaps.js`)

### LACH Za 1 — a break before `MI`, and `SE-JE` becomes `SE` and `³⁄₄`

At commit 26 the record has five tokens: `MI` (glossed 'liquid?'), a divider, `RI-DA-U`, a divider and `SE-JE`, `𐘈𐝕` in `words`, SE and the glyph A732, which the site labels ³⁄₄. Nothing marks a break.

The record is not in GORILA. Its first edition, M. Finkelberg, A. Uchitel and D. Ussishkin, 'A Linear A Inscription from Tel Lachish (LACH Za 1)', *Tel Aviv* 23, 1996, 195–207 (the site's `papers/LACHZa1.pdf`), says that the inscription 'is presently broken on both sides' (p. 195). P. 197 (PDF p. 3) counts 'five signs, a numeral, and two word divider marks (')' and prints `-*7]3(?) ' *53-*01-*10 ' *09 *732`, 'Or, using the Linear B phonetic values, as: `-m]i(?) ' ri-da-u ' SE JE[`', with SE in italics. P. 198 (PDF p. 4): 'The first sign is badly broken, only its lower sharp angle being visible', and it 'should be regarded as the last syllable of the first word of the inscription'; '\*732 (JE) is a fractional sign, the numeric value of which is probably 3/4', 'a regular combination of two signs (\*707 =J + \*704 = E) written one above the other. Of the two components of the sign only the lower one has fully survived'.

The site's commentary has no entry for LACH Za 1, and the [capture of 2019-04-16](https://web.archive.org/web/20190416192926/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html) of Younger's page of the other sites has none. Its [capture of 2023-11-03](https://web.archive.org/web/20231103092052/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html), the last state, has an entry under the heading 'LACH Za 1 (Del Freo & Zurbach 2011 89 "doubtful inscription"; Finbkelber et al. 1996, 195-207, fig. 1-2)', so spelt, with one row: `a.1`, `]MI* RI-DA-U` in the column of the text, `SE` in the logogram column, nothing in the number column and `J E` in the fraction column. The asterisk after MI stands where the edition has its first divider; the page does not say what it stands for.

Both print a break before MI, and both set SE and the fraction apart: the edition writes `SE JE[` with a space and no hyphen, and Younger puts SE in the logogram column and the fraction in its own. This commit writes these two things. MI gets the break mark, `𐝫𐘻` in `words` and in both strings, and stays `MI` in `transliteratedWords`. `SE-JE` becomes two tokens, `SE` (`𐘈`) and `³⁄₄` (`𐝕`), with the record's glyph and label for the fraction.

What the two do not share is not written. The break after the fraction is the edition's alone: its Linear B line ends `JE[`, while its line of sign numbers ends `*732` with no bracket, and Younger prints none. J and E as two signs are Younger's alone: the edition reads one sign, \*732, made of J over E, and the record keeps its one glyph, A732. The record's two dividers, which the edition prints, stay; Younger has the asterisk at the place of the first and nothing at the second. The doubt on MI, the edition's '(?)' and 'badly broken', is not written.

The gloss of MI is the label, `MI`, not 'liquid?', the site's gloss of MI as a logogram, since the edition reads MI as the end of a word; HT 135a's lone MI keeps 'liquid?'. MI keeps the tags of the lone MI ('logogram', 'commodity', 'Appears at 5 find sites', 'word or logoram'), gains 'lacuna at start' and loses 'head word', since the record now begins with a mark; 'logogram' and 'commodity' come with the word's key and are not a reading. SE takes 'word', 'Appears at 4 find sites', 'word or logoram' and 'assigned number', since the fraction follows it, and `³⁄₄` takes 'number' and 'fraction'.

On both pictures the fraction's map entry moves from word 4 to word 5; no box moves, and the explorer keeps its six areas for six letters. On the item page SE and `³⁄₄` are words 4 and 5; the page at commit 26 printed word 4 across two lines with an unclosed `<word>` tag. RI-DA-U still runs over three lines, as on master, since the record's tabulation, whose rows this commit keeps, holds RI, DA and U in three rows.

![LACH Za 1, first edition, p. 197](evidence/commit-27/LACHZa1_first_edition_p197.png)

*Finkelberg, Uchitel and Ussishkin 1996, p. 197 (PDF p. 3 of the site's `papers/LACHZa1.pdf`), LACH Za 1: 'five signs, a numeral, and two word divider marks', `-*7]3(?) ' *53-*01-*10 ' *09 *732`, and in Linear B values `-m]i(?) ' ri-da-u ' SE JE[`.* (M. Finkelberg, A. Uchitel and D. Ussishkin, 'A Linear A Inscription from Tel Lachish (LACH Za 1)', Tel Aviv 23, 1996; lineara.xyz `papers/LACHZa1.pdf`)

![LACH Za 1, the drawing's map at commit 26 and with commit 27](evidence/commit-27/LACHZa1-Facsimile_before_after.jpg)

*`LACHZa1-Facsimile.jpg`, the site's drawing, image-map entries of commit 26 (left) and commit 27 (right), each labelled index:label (word) and its explorer area, on a strip under the picture joined to the box by a line; entries that commit 27 changes or adds in green; box-less entries listed in the header. Entry 7, the fraction, moves from word 4 to word 5; the two dividers are box-less entries, as before, and no box moves.* (lineara.xyz image `LACHZa1-Facsimile.jpg`, which the record credits to 'Finkelberg', with `papers/LACHZa1.pdf`; boxes drawn from `items_image_map.js` and `imagemaps.js`)

![LACH Za 1, the photograph's map at commit 26 and with commit 27](evidence/commit-27/LACHZa1-Inscription_before_after.jpg)

*`LACHZa1-Inscription.jpg`, the site's photograph, image-map entries of commit 26 (left) and commit 27 (right), drawn in the same way: the same change.* (lineara.xyz image `LACHZa1-Inscription.jpg`, which the record credits to 'Finkelberg', with `papers/LACHZa1.pdf`; boxes drawn from `items_image_map.js` and `imagemaps.js`)

### PK Za 27 — two dividers, and `U-NA-KA-NA-SI` becomes `U-NA-KA`

At commit 26 the record has `JA-SA-SA-RA-ME` ('this dedication'), a line break and `U-NA-KA-NA-SI` ('requesting'), with no divider and no mark; each picture has ten boxes, one for each sign, and ten explorer areas.

The record is not in GORILA. Its first edition, C. Knappett, M. Del Freo and J. Zurbach, 'A fragmentary libation table with inscription in Linear A from Petsophas, Palaikastro (PK Za 27)', *SMEA* NS 3, 2017, 73–82 (the site's `papers/PKZa27.pdf`), counts 'eight signs ... separated by a word divider into two groups of five and three signs respectively. Just before the five-signs sequence there is another word divider. The three-sign sequence is followed by a small, somewhat curved incision just before the lacuna. Such a small incision could be either a word divider or a part of a missing fourth sign', and 'The first sequence begins on the small side of the fragment (side a) and continues on the longer side (side b)' (pp. 73–74). P. 78 (PDF p. 6) prints `.a ] , JA SA SA` and `.b RA ME , U NA KA -[`, U underdotted, with the note '.b Traces at right compatible with NA', NA underdotted; in sign numbers, `.a-b ] , AB 57-31-31-60-13 , 1̣0̣-06-77-[`, and 'one should not exclude the reading AB 1̣0̣-06-77-0̣6̣['. P. 79 says that the group 'can be restored as AB 1̣0̣-06-77-[06-41] (Ụ-NA-KA-[NA-SI]) or AB 1̣0̣-06-77-0̣6̣[-41] (Ụ-NA-KA-ṆẠ[-SI])'.

The site's commentary has no entry for PK Za 27, and neither has the [capture of 2019-04-16](https://web.archive.org/web/20190416192926/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html). The [capture of 2023-11-03](https://web.archive.org/web/20231103092052/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html), the last state, has an entry, 'PK Za 27 (Knappett et al. 2017), frgmentary Libation Table, surface find, Petsophas.', so spelt, which reads `a-b:] • JA-SA-SA-RA-ME • U-NA-KA-[`, U underlined.

Both print a break at the start, a divider before JA-SA-SA-RA-ME and one after it, and U-NA-KA followed by a break, and both doubt the U. This commit writes that: a token of its own for the lost text before the first divider, `𐝫` in every array, as at HT 135a, then `𐄁`, `JA-SA-SA-RA-ME`, `𐄁`, the line break, and `U-NA-KA` with a break mark, `𐘉𐘅𐘾𐝫` in `words`. Both strings are the words joined.

What the two do not share is not written. NA-SI is a restoration, which the edition offers on p. 79 and Younger does not make; at IO Za 9, where Younger restores the same two signs, they stay: [Marks that are not lost signs](#marks-that-are-not-lost-signs). Neither prints a sign after KA in its text: the edition has a trace there, the incision just before the lacuna, which it transcribes as the break and allows to be a dotted NA; Younger has none. The edition divides the text into .a and .b, with the corner after JA-SA-SA; Younger writes one line, a-b. The record keeps its line break where it stood, now after the second divider, at the word boundary, where KO Za 1 and IO Za 16 have theirs. The doubt on U is not written.

The glosses: JA-SA-SA-RA-ME keeps 'this dedication', and U-NA-KA takes its label, as at PK Za 20, the only other U-NA-KA; 'requesting' is the site's gloss of the whole word U-NA-KA-NA-SI. The lost-text token takes 'lacuna', 'lacuna at start' and 'lacuna at end', the dividers 'word separator'. JA-SA-SA-RA-ME, no longer the record's first token, keeps 'word', 'Appears at 5 find sites' and 'word or logoram', loses 'head word' and 'recurring head word', and takes 'head word elsewhere', as at IO Za 16, where the word stands in the same place. U-NA-KA takes 'word' and 'word or logoram', with 'lacuna at end', and 'Unique to find site, occurs repeatedly', since it now stands twice at Palaikastro.

The maps follow on both pictures. Each divider gets a box-less `*900` entry, words 0 and 2, like every divider entry of the site's maps, and no explorer area: the explorer skips divider tokens when it pairs areas with letters, so an area for a divider would shift every later pairing. JA to ME are word 1 and U, NA and KA word 3, with their boxes unchanged. The entries and areas of NA and SI go with the restored signs: the NA box sat on the trace that the edition allows to be a dotted NA, and the SI box on empty ground. `imagemaps.js` has eight areas for eight letters, where commit 26 has ten. The item page prints the two dividers, JA-SA-SA-RA-ME and, on its second line, U-NA-KA; like every item page, it prints no break mark.

![PK Za 27, first edition, p. 78](evidence/commit-27/PKZa27_first_edition_p78.png)

*Knappett, Del Freo and Zurbach 2017, p. 78 (PDF p. 6 of the site's `papers/PKZa27.pdf`), PK Za 27: `.a ] , JA SA SA` / `.b RA ME , U NA KA -[`, U underdotted, and '.b Traces at right compatible with' NA, NA underdotted; then the same in a normalised font.* (C. Knappett, M. Del Freo and J. Zurbach, 'A fragmentary libation table with inscription in Linear A from Petsophas, Palaikastro (PK Za 27)', SMEA NS 3, 2017; lineara.xyz `papers/PKZa27.pdf`)

![PK Za 27, the drawing's map at commit 26 and with commit 27](evidence/commit-27/PKZa27-Facsimile_before_after.jpg)

*`PKZa27-Facsimile.jpg`, the site's drawing, image-map entries of commit 26 (left) and commit 27 (right), each labelled index:label (word) and its explorer area, on a strip under the picture joined to the box by a line; entries that commit 27 changes or adds in green; box-less entries listed in the header. With commit 27 every entry is renumbered: the two dividers are box-less entries 0 and 6; JA to ME are word 1 and U, NA, KA word 3, in the same boxes; the NA and SI entries on the right go. The vertical stroke between ME and U is the divider that the edition prints.* (lineara.xyz image `PKZa27-Facsimile.jpg`, which the record credits to 'Knappet', with `papers/PKZa27.pdf`; boxes drawn from `items_image_map.js` and `imagemaps.js`)

![PK Za 27, the photograph's map at commit 26 and with commit 27](evidence/commit-27/PKZa27-Inscription_before_after.jpg)

*`PKZa27-Inscription.jpg`, the site's photograph, image-map entries of commit 26 (left) and commit 27 (right), drawn in the same way: the same change.* (lineara.xyz image `PKZa27-Inscription.jpg`, which the record credits to 'Knappet', with `papers/PKZa27.pdf`; boxes drawn from `items_image_map.js` and `imagemaps.js`)

### What commit 27 changes in counts, tags and search

- **`wordsInCorpus`.** TI goes from 11 to 10, \*21F from 16 to 17, SA-RA₂ from 20 to 19, SA from 6 to 7, \*332 from 1 to 2, ¹⁄₄ from 56 to 57, SE from 6 to 7, ³⁄₄ from 27 to 28, U-NA-KA-NA-SI from 7 to 6, U-NA-KA from 1 to 2, the divider from 403 to 405, and the empty key from 2738 to 2739; SE-JE's line goes. MI keeps its count: the mark is stripped from the key. The empty key is the one that the pull request moves with the tokens that hold a mark alone: the records hold 558 such tokens with this commit, and the table's figure is 2,181 higher, as on master.
- **Tags.** The new tokens take the tags that `annotations.js` gives the same word elsewhere, as commit 26 did, with the position tags set for their place, but for three things that this commit itself changes. \*332 and U-NA-KA, each now twice at one site, take 'Unique to find site, occurs repeatedly', as earlier commits of the pull request tagged a second instance (PK Za 14's TU-ME-I in commit 9, HT 96a's \*323 in commit 11). HT 97b's SA is tagged as a word, after GORILA's index, without the lone SA's 'logogram', 'commodity' and 'transaction sign'. PK Za 27's JA-SA-SA-RA-ME takes 'head word elsewhere'. 'commodity' on \*21F, and 'logogram' and 'commodity' on MI, come with the word's key and are not a reading.
- **Tags of other records.** Corpus-wide tags stay as computed, here as in the rest of the pull request, and some of them no longer hold with this commit: HT 107's \*332 and PK Za 20's U-NA-KA keep 'Only instance of word'; IO Za 9's JA-SA-SA-RA-ME keeps 'recurring head word', though it is now the word's only token tagged 'head word'; and the five MI tokens of HT 113ter, HT 135a, KH 9, ZA 20 and ZA Wc 2 keep 'head word elsewhere', though LACH Za 1's MI, the one MI tagged 'head word', is no longer a head word.
- **Explorer.** At HT 97b and LACH Za 1 the fraction now stands in the explorer's right-hand column, as amounts do on the site; at commit 26 LACH Za 1's stood inside the word SE-JE and HT 97b showed none, each on a line that spans both columns.
- **Search.** At commit 26 and with commit 27: SA-RA₂ finds 21 records, then 20, and "SA-RA₂" in quotes 20, then 19 (HT 97b leaves both); SE-JE 1, then 0; U-NA-KA-NA-SI 7, then 6; "U-NA-KA" 1, then 2, PK Za 20 and PK Za 27; TI 118, then 117, and "TI" 10, then 9 (HT 154 leaves); "SA" 2, then 3; "SE" 5, then 6; liquid? 25, then 24; ¹⁄₄ 46, then 47; ³⁄₄ 20, then 21. A term that begins with `*`, such as \*332 or \*21F, throws 'Invalid regular expression ... Nothing to repeat' at both states: the site's search builds a regular expression from the term.

### Leaving out commit 27, or a commit below it

Commit 27 can be left out with no other change: the four records then keep the text of commit 26, and HT 97b keeps the old disagreement between its `transcription` and its words. No earlier commit touches its records, so nine of its ten files apply onto every earlier commit with `git merge-tree`, master included, and in `LinearAInscriptions.js` only count lines of `wordsInCorpus` conflict. It picks onto commit 25 with no conflict, so it does not need commit 26: the picked files, parsed, are commit 25's with the four records, their maps, explorer areas, tags, tabulations and pages as commit 27 has them and the count changes as commit 27's, and nothing else. Onto commit 24 one count line conflicts, TI's, beside the A510 line that commit 25 adds; onto commits 22 and 23 a second region conflicts too, the line of the empty key, which commit 24 changes, with the divider's line next to it; onto earlier commits more count lines do: 3 regions onto commits 18 to 21, 6 onto 16 and 17, 7 onto 13 to 15, 8 onto 11 and 12, 9 onto 10, and 10 onto master and commits 1 to 9. So it needs earlier commits only through count lines of `wordsInCorpus`. I can provide it rebuilt on an earlier commit. With commit 28 kept, leaving out commit 27 conflicts once, in a count line: [Leaving out commit 28, or a commit below it](#leaving-out-commit-28-or-a-commit-below-it). With commit 29 kept as well it conflicts once more, in the count lines that commit 29 moves: [Leaving out commit 29, or a commit below it](#leaving-out-commit-29-or-a-commit-below-it).

With commit 27 kept, leaving out an earlier commit costs more for five commits. Each of commits 1 to 26 was reverted with `git merge-file`, once on commit 26 and once on commit 27, in the ten files that commit 27 changes. Reverting commit 11, 16, 24 or 25 conflicts once more, and commit 18 twice more, each time in count lines of `wordsInCorpus`; every other commit, 26 included, conflicts as often as before. So with commit 27 kept, commits 24 and 25, which can otherwise each be left out with no other change (commit 25's message says that no commit is written on it), each need a count line rebased. No rebase by picks was run.

### What was run for commit 27

The four readings were read on renders of the printed pages that the site serves and in both captures of Younger's pages before the build, and a second time, independently, against the built commit. The built commit was checked against commit 26 by script, in 132 checks, none failing: only the four records, six maps and four explorer lines differ; the arrays stay in step and both strings are the words joined; every divider entry is box-less, every other entry has a box, and area i is the box of letter i on all six pictures; the two new HT 97b boxes tile the old one; the count table moves by the lines above and nothing else; the tags, the notebook's copy and the tabulations change for the four records only; and each item page's reading spec is its tabulation.

In Chrome 158, on a local copy of the site, at commit 26 and with commit 27: the four records and two neighbours of each (HT 147 and HT 154a; HT 97a and HT 98a; ZO Za 1 and PH 54; IN Zb 1 and HT Zf (HM 767)) in the explorer with the real pictures, their boxes and tokens hovered, 0 page errors; with pictures blocked, clicks on their tokens, 158 at commit 26 and 170 with commit 27, each leaving the clicked record shown and the token lit, and 25 search terms, 5 prefixes in the search box and 4 search links; and the twelve item pages, with the real pictures, with no page or console error. The item pages of HT 98a and LACH Za 1 close a line inside a word at both states, LACH Za 1's four times where commit 26's page did so six times. Not opened for this commit: the charts pages, the network page and `relations/`. None of the four records is in a transaction.

`relations/` and `inscriptionsandwords` are not edited, and three of their edges still give PK Za 27 the word U-NA-KA-NA-SI: on `relations/` one edge joins JA-SA-SA-RA-ME to U-NA-KA-NA-SI under PK Za 27's name, and on `inscriptionsandwords` two edges join PK Za 27 to IO Za 2 and to IO Za 9 under the label JA-SA-SA-RA-ME, U-NA-KA-NA-SI. On `relations/` the same 129 node labels occur in no record at commit 26 and with commit 27; HT 154, HT 97b and LACH Za 1 are on neither page. The commentary files are not edited either: the commentary files of HT 154 and HT 97 still hold Younger's `TI-[` and `SA-RA2`; HT 97b's item page shows it, and HT 154's item page has an empty commentary block, as on master. LACH Za 1 and PK Za 27 have no commentary.

## Commit 28: Optional: corrections from editions or Younger's last page

*Optional: 5 records, 10 files.*

At five records this commit writes what the sources say and the record does not: two unread signs for a break at DRA Zg 1, other signs at THE Zb 15 and PE Zb 7 .b, two dividers and the lost third line at PE Zg 6, and a gloss at THE Zb 5. The five rest on different ground, and each part below names it:

- **DRA Zg 1 and THE Zb 15** rest on the record's own edition alone, the paper that the record links in `papers/`, with no second source: Younger's page prints no text for either. The edition of THE Zb 15 calls its transcription tentative and its second sign doubtful ('The inscription can be tentatively transcribed as follows', p. 33; 'a doubtful A 332', p. 35), and prints A 332 in italics; the edition of DRA Zg 1 dots the three signs it reads.
- **PE Zb 7 .b and PE Zg 6** rest on their first edition, E. Hallager, 'Literacy at Petras and three hitherto unpublished Linear A inscriptions', in M. Tsipopoulou (ed.), *Petras, Siteia: 25 years of excavations and studies* (Monographs of the Danish Institute at Athens 16, 2012), 265–275, which the site does not serve (the volume is open access at [tidsskrift.dk](https://tidsskrift.dk/MoDIA/article/download/127204/173518/268446): the address downloads the whole volume, a PDF of 182 MB, in which the chapter is PDF pp. 267–277; it is quoted here, not cropped), and on the last state of Younger's page of the other sites that the Wayback Machine holds, its [capture of 2023-11-03](https://web.archive.org/web/20231103092052/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html). That state is later than the one the site copied into `commentary/`, of 2019 ([capture of 2019-04-16](https://web.archive.org/web/20190416192926/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html)). Hallager calls A 100/102 at PE Zb 7 'The most tempting interpretation' of the third sign of b.
- **THE Zb 5**: that its sign is no fraction rests on Younger's remark, which the site's own `commentary/THEZb5.html` carries, and on A. Michailidou, 'Indications of literacy in Bronze Age Thera', *Minos* 35–36, 2000–2001, 7–30 (open access at [revistas.usal.es](https://revistas.usal.es/dos/index.php/0544-3733/article/download/16423/17036/56785); quoted, not cropped), who reads another sign there, A 318. The label JE is Younger's and the record's.

Like commits 26 and 27, the commit rests in part on a later state of Younger's pages than the site's `commentary/` files: [Younger's pages after the site's copy](#youngers-pages-after-the-sites-copy) says how the two states were compared. The PE Zb 7 .b and PE Zg 6 that the section on commit 27 names as of the same kind as its four are two of these five.

The editions' marks of doubt are quoted below, not left out: the underdots of DRA Zg 1's edition, the italics, 'tentatively' and 'doubtful' of THE Zb 15's, and Hallager's '(if rightly interpreted here)' at PE Zb 7. Younger underlines nothing in the four entries that the page has. The word fields have no mark for doubt, and the site's place for it, the Status of Reading of each tabulation cell in `items_analysis/supplement.json`, which could say `doubtful`, stays empty in the five records, as in commits 26 and 27; `doubtful` would follow the editions at THE Zb 15's \*332 and at DRA Zg 1's three signs.

Not changed by this commit, though they are the same case or a known fault, and named in the parts below: KH 1's and KH 50's `JE`, which keep the gloss '3/4' until the optional commit 30 (under THE Zb 5); THE Zb 5's GORILA link, which commit 6 of this pull request set, which opens another vessel's page, and which the optional commit 30 empties (under THE Zb 5); PE Zb 7's line .a and the record's second photograph, which shares the map key of the first (under PE Zb 7 .b); the Status of Reading; and the commentary files, which this pull request does not edit, so that PE Zb 7's item page still prints Younger's `JA-WA-PI 1`.

The commit is optional; the optional commits 29 and 30 come after it. No earlier commit touches the text of DRA Zg 1, THE Zb 15, PE Zb 7 or THE Zb 5; commit 6 changed THE Zb 5's GORILA link. PE Zg 6's word is the one that commit 21 wrote, `I-NA-[?]-TE`, and its tabulation row and item page hold commit 4's ruling labels and commit 23's lost-sign cell. Left out, the five records keep the text of commit 27, and nothing else changes, unless commit 30 is kept, whose lines at PE Zg 6 and DRA Zg 1 then conflict. It needs commits 21 and 23 for PE Zg 6, and earlier commits otherwise only through count lines of `wordsInCorpus`: [Leaving out commit 28, or a commit below it](#leaving-out-commit-28-or-a-commit-below-it).

### DRA Zg 1 — `DA-DU-*301` becomes `DA-DU-*301-[?]-[?]`

At commit 27 the record has one token, `DA-DU-*301`, `𐘀𐘬𐙕𐝫` in `words` and in both strings: DA, DU, \*301 and a break mark. The drawing's map has three entries, DA, DU and \*301, with three explorer areas; the photograph has neither.

The record is not in GORILA. Its edition, the record's source, A. Fol and R. Schmitt, 'A Linear A Text on a Clay Reel from Drama, South-East Bulgaria?', *Praehistorische Zeitschrift* 75, 2000, 56–62 (the site's `papers/DRAZg1.pdf`, whose PDF p. 1 is p. 56), reads on p. 61 (PDF p. 6): 'Thus this new Linear A text, to which we may give the label "DRA Zg 1", is to be read in its entirety as AB 01-51-301-[•]-[•]', with a dot under each digit of 01, 51 and 301. P. 60 (PDF p. 5) gives the reason for the dots: 'one should indicate by the dots customary in such cases that in view of the unusual character of the medium and consequently of the inscription itself the document is somewhat uncertain'. The abstract on p. 56 has 'five signs are engraved retrograde' and 'The last two signs remain problematic, however', and p. 60 says of them: 'The damaged sign no. 4 eludes any assessment for the time being', and of sign no. 5 'One might suppose that it bears a vague resemblance to (particular variants of) the sign AB 79. This idea remains so uncertain, however, that it should not be pursued any further.' The object is 'a pierced clay reel with irregular ends', 'which was completely preserved' (pp. 56–57).

The site has no commentary file for DRA Zg 1, and the [capture of 2019-04-16](https://web.archive.org/web/20190416192926/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html) of Younger's page has no entry for it. The [capture of 2023-11-03](https://web.archive.org/web/20231103092052/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html) has the heading 'DRA Zg 1 (A. Fol, R. Schmitt , « A Linear A Text on a Clay Reel from Drama, South-East Bulgaria? », Prähistorische Zeitschrift 75, p. 56-62; Del Freo & Zurbach 2011, p. 86: "doubtful inscription")', so spaced, and no line of text under it. So the edition stands alone here.

This commit writes `DA-DU-*301-[?]-[?]` in `transliteratedWords` and in `translatedWords`, and `𐘀𐘬𐙕𐝫𐝫` in `words` and in both strings: one mark for each of the two signs that the edition counts and does not read. The reel is whole, so no break is written: the record's break mark becomes the first of the two. The gloss is the transliteration, `[?]` included, as at every `[?]` token of the site. The token keeps its tags, 'lacuna at end' among them: that is the tag of the mark at its end, and here the signs are there and unread, not lost.

The two unread signs take no map entry and no explorer area, since the explorer skips the mark: the drawing keeps its three entries and three areas. The record's tabulation gains two lost-sign cells after \*301, as commit 23 gives a lost sign at a word's end, and the item page prints `DA DU *301 [?] [?]`, the mark in its Linear A blocks. In `wordsInCorpus` the word keeps its line under DA-DU-\*301: its two unread signs stand at the end of the word, where the key drops the marks.

![DRA Zg 1, the edition, p. 61](evidence/commit-28/DRAZg1_first_edition_p61.png)

*Fol and Schmitt 2000, p. 61 (PDF p. 6 of the site's `papers/DRAZg1.pdf`), DRA Zg 1: 'Thus this new Linear A text, to which we may give the label "DRA Zg 1", is to be read in its entirety as AB 01-51-301-[•]-[•]', with a dot under each digit of the three numbers.* (A. Fol and R. Schmitt, 'A Linear A Text on a Clay Reel from Drama, South-East Bulgaria?', Praehistorische Zeitschrift 75, 2000, © Walter de Gruyter 2000; lineara.xyz `papers/DRAZg1.pdf`)

### THE Zb 15 — `RE-SA` becomes `SE-*332`

At commit 27 the record has `RE-SA` and the numeral `2`, `𐘙𐘞` and `𐄈` in `words`. Each picture has three boxes, RE and SA (word 0) and 2 (word 1), with three explorer areas.

The record is not in GORILA. Its edition, the record's source, I. Tzachili and A. Karnava, 'An inscribed lychnos base from Akrotiri, Thera', *Minos* 39, 2016, 27–40 (the site's `papers/THEZb15.pdf`, whose PDF p. 7 is p. 33), which writes 'After personal autopsy of the object a number of comments can be offered' (p. 32), reads on p. 33: 'The inscription can be tentatively transcribed as follows: AB 09-A 332 2', with A 332 in italics, a hyphen between the two signs and the 2 set apart. P. 34: 'Admittedly, only the first sign (from the left) can be said to be readily recognisable', and 'As far as the second sign is concerned, the only remotely close candidate among the already recorded Linear A signs is A 332'; p. 35: 'then we are entitled to suggest a doubtful A 332'; and of the third sign, 'These two very clear vertical and parallel strokes recall the strokes for units' (p. 35).

The edition names the inscription's first mention on p. 32: 'The first time that the inscription is actually mentioned is in a second publication of the French School's archaeological collection: a drawing appears and a brief comment accompanies the catalogue entry (Maffre 1972, p. 26, no. 33 ...)'. J.-J. Maffre, 'Collection de l'École française d'Athènes. III. Céramique', *BCH* 96, 1972, p. 26, no. 33 (read on Persée's image of the page), has 'Colonne creuse (sans doute support)' and 'L'anneau inférieur porte un graffite incisé composé apparemment de trois signes', and no reading. Tzachili 2006 and Karnava 2008b, which the edition names for the inscription on the same page, were not seen, nor the two earlier publications of the object that Maffre cites. Younger's page has no entry for THE Zb 15, or for THE Zb 14, the record's other name, in either state, and the site has no commentary file for it. No source seen reads RE-SA.

This commit writes `SE-*332` for `RE-SA`: `𐘈𐙸` in `words` (SE, U+10608, and A332, U+10678), and `𐘈𐙸𐄈` in both strings; the numeral 2 stays. The gloss is the label. On both pictures the two boxes of word 0 keep their places and take the labels SE and \*332: the first box holds the pronged sign, the second the two upright strokes with the oblique one. No box, word number or explorer area moves, and the item page prints SE \*332 2. The token takes the tags that RE-SA had, those of a word new to the corpus: 'word', 'Only instance of word', 'word or logoram', 'assigned number', 'place name' and 'head word'. 'place name' is the tag that the rule of the lost-sign commits gives a new word with a number after it; it is not a reading.

![THE Zb 15, the edition, p. 33](evidence/commit-28/THEZb15_edition_p33.png)

*Tzachili and Karnava 2016, p. 33 (PDF p. 7 of the site's `papers/THEZb15.pdf`), THE Zb 15: 'The inscription can be tentatively transcribed as follows: AB 09-A 332 2', A 332 in italics.* (I. Tzachili and A. Karnava, 'An inscribed lychnos base from Akrotiri, Thera', Minos 39, 2016, © Ediciones Universidad de Salamanca, CC BY-NC-ND; lineara.xyz `papers/THEZb15.pdf`)

![THE Zb 15, the drawing's map at commit 27 and with commit 28](evidence/commit-28/THEZb15-Facsimile_before_after.jpg)

*`THEZb15-Facsimile.jpg`, the site's drawing: the image-map entries of commit 27 (left) and commit 28 (right), each labelled index:label (word) and its explorer area, on a strip under the picture joined to the box by a line; entries that commit 28 changes in green. The boxes stay; RE and SA become SE and \*332.* (lineara.xyz image `THEZb15-Facsimile.jpg`, which the record credits to 'Karnava', with `papers/THEZb15.pdf`; boxes drawn from `items_image_map.js` and `imagemaps.js`)

![THE Zb 15, the photograph's map at commit 27 and with commit 28](evidence/commit-28/THEZb15-Inscription_before_after.jpg)

*`THEZb15-Inscription.jpg`, the site's photograph, image-map entries of commit 27 (left) and commit 28 (right), drawn in the same way: the same change.* (lineara.xyz image `THEZb15-Inscription.jpg`, which the record credits to 'Karnava', with `papers/THEZb15.pdf`; the edition: fig. 4, 'courtesy of the French School in Athens'; boxes drawn from `items_image_map.js` and `imagemaps.js`)

### PE Zb 7 .b — `JA-WA-PI` and `1` become `JA-WA-VIR+[?]` and `[?]`

At commit 27 the record has `A` (line .a, with a break mark before it, `𐝫𐘇`), a line break, `JA-WA-PI` and the numeral `1`, `𐘱𐘮𐘢` and `𐄇` in `words`. The photograph `PEZb7-Inscription.jpg` has a map of five entries, A, JA, WA, PI and 1 (word 2), with five explorer areas; the drawing `PEZb7-Facsimile.png` has no map and five explorer areas; the second photograph, `PEZb7-Inscription.png`, has no explorer line. The record credits no source for its pictures: the drawing and the second photograph are those of Hallager 2012, fig. 4 (p. 270), and Younger's entry names a photograph by Kim Raymoure.

The record is not in GORILA. Younger's entry cites Hallager 2008, 359, which was not consulted; Del Freo and Zurbach 2011, 91, give Hallager 2012, p. 271, fig. 4, as the first edition ([Younger's pages after the site's copy](#youngers-pages-after-the-sites-copy)). Hallager 2012, p. 271 (PDF p. 273 of the volume), prints 'a AB 08 A' and 'b AB 57-54-100/102 [•] JA-WA-100/102 [•]', the last `[•]` after a space and with no hyphen, and no underdots; the drawing is fig. 4 on p. 270, 'Pithos P89/533 (SM 12069) and PE Zb 7a, b'. Of side b it writes: 'The third sign is enigmatic.' Three sentences on its strokes follow, and then: 'The most tempting interpretation of this sign is A 100/102.' 'Other possible interpretations of the sign could be a variant of AB 21f or A 306, for which no good epigraphic parallels, however, can be found.' 'The last sign appears to be a bit isolated, with a much larger distance to the previous sign than is seen between the first three signs.' 'The distance between the last two signs makes it possible, perhaps likely, that the final one might in fact be an ideogram. These uncertainties, however, make it difficult to suggest any interpretation for this last sign.' On p. 273 (PDF p. 275) it sets the sign beside PE Zb 3's: 'The A 100/102 found on both Zb 3 and Zb7 (if rightly interpreted here)'.

Younger's text in the site's commentary file is `]-A` and `JA-WA-PI 1`, with the note 'the number 1 is a tall vertical stroke, perhaps too tall to be a number', and the [capture of 2019-04-16](https://web.archive.org/web/20190416192926/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html) has the same. The [capture of 2023-11-03](https://web.archive.org/web/20231103092052/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html), the last state, has `.a: ]-A` and `.b: JA-WA-VIR (100/102) [•]`, and the note 'line b, last sign is a tall vertical stroke, perhaps too tall to be a number; a small arc at its base might refer to sign \*60, RA?', which goes on, as in 2019, 'the PI looks similar to those on PK Za 8b and 10'. So both now read A 100/102 as the third sign of b, and a sign after a space that neither reads.

This commit writes `JA-WA-VIR+[?]` for `JA-WA-PI`: `𐘱𐘮𐙇` in `words`, with A 100/102 (U+10647) for PI, under the label that the site gives A 100/102 in all its 38 tokens at commit 27, `VIR+[?]`. The nearest case is PE Zb 3, from the same site, whose word ends `-SE-VIR+[?]-ZA`, and which Hallager sets beside it. The last sign becomes a token of its own, `[?]`, the mark `𐝫` in every glyph field, since both sources print it after a space and with no hyphen: a sign with no word to join, as rule 3 under [How lost signs are written](#how-lost-signs-are-written) has it and as commit 22 writes HT 49a .6 ([its section](#ht-49a-6--370-becomes-)). The numeral 1, which neither source now reads, goes from all three glyph fields. The glosses are the labels. JA-WA-VIR+[?] takes 'word', 'Only instance of word' and 'word or logoram', and does not keep JA-WA-PI's 'assigned number' and 'place name', since no number follows it. The `[?]` takes the tags of a trace-only token, 'lacuna', 'lacuna at start' and 'lacuna at end'; these are the mark's tags, and here the sign is there and unread, not lost.

Line .a is not changed. The edition prints a whole A, 'one complete sign the reading of which, 08 (A), is almost certain', and takes the strokes before it for 'accidental scratches'; Younger's page, in both states, and the record have a break before A.

On the photograph the PI box is labelled VIR+[?] and stays on the third sign. The entry of the numeral (word 2) goes, with its explorer area: the sources read no numeral there, and commit 22 removes in the same way the entries of signs that the sources do not read, as `*370`'s at HT 49a .6. The numeral's box lay left of the tall stroke, on the top of the third sign's right stroke and on bare surface, so no box marked the last sign on the photograph before this commit, and none does with it. On the drawing, which has no map, the fifth explorer area, which framed the last sign, goes. Each picture has four areas for four letters. The record's second photograph, `PEZb7-Inscription.png`, shares the map key `PEZb7-Inscription` of the first, so its boxes, the relabelled one among them, fall wrong on it, before this commit and with it; it is left as it is.

The tabulation's PI cell becomes A 100/102 and the numeral's cell goes. The unread sign, a trace-only token, gets no cell, as at HT 49a .6, so the item page prints `JA WA VIR+[?]` and nothing for the last sign. The commentary on the item page is the site's copy of Younger's page of 2019 and still reads `JA-WA-PI 1`: this pull request edits no commentary file.

![PE Zb 7, the photograph's map at commit 27 and with commit 28](evidence/commit-28/PEZb7-Inscription_before_after.jpg)

*`PEZb7-Inscription.jpg`, the site's photograph, whole: the image-map entries of commit 27 (left) and commit 28 (right), each labelled index:label (word) and its explorer area, on a strip under the picture joined to the box by a line; entries that commit 28 changes in green. Entry 4, the numeral 1 (word 2), lay left of the tall stroke at the top right, on the top of the third sign's right stroke and bare surface; it goes with area a4, and nothing marks the last sign, before or after. PI becomes VIR+[?] in the same box.* (lineara.xyz image `PEZb7-Inscription.jpg`; the record credits no source; Younger's entry names a photograph by Kim Raymoure; boxes drawn from `items_image_map.js` and `imagemaps.js`)

![PE Zb 7, the drawing's explorer areas at commit 27 and with commit 28](evidence/commit-28/PEZb7-Facsimile_before_after.jpg)

*`PEZb7-Facsimile.png`, the site's drawing, which has no image-map entries: its explorer areas at commit 27 (left) and with commit 28 (right), each labelled with the letter that the explorer pairs with it, on a strip under the picture joined to the box by a line; the area that commit 28 relabels in green. The fifth area, on the unread last sign, goes.* (lineara.xyz image `PEZb7-Facsimile.png`, the drawings of Hallager 2012, fig. 4 (p. 270); the record credits no source; areas drawn from `imagemaps.js`)

### PE Zg 6 — a divider after each word, and the lost line below

At commit 27 the record has `I-NA-[?]-TE`, a line break, a ruling, a line break, `TA-NA-MA-JE`, a line break and a ruling: no divider, and nothing after the last ruling. Commit 21 wrote the first word ([its section](#pe-zg-6--i-na--te-is-one-word)), where `[?]` stands for a sign that is there and unidentified. The record has no image map; its explorer has eight areas on each picture for nine letters, the second ruling having none.

Hallager 2012, p. 267 (PDF p. 269 of the volume), prints '.1 AB 28-06-[•]-04 · I-NA-[•]-TE ·', a dashed line, '.2 AB 59-06-80-46 · TA-NA-MA-JE ·', a dashed line, and 'inf. mut.', in italics; fig. 3 on p. 268, 'Terracotta rod, P00/139, PE Zg 6', has the same copy. P. 269: 'At the end of each sign group is found an intentionally made deep dot which is considered an "end of word", as it is usually found on Linear A tablets as "word dividers".' P. 267: 'Part of a ruler is seen in the fracture below the inscription of line 2, which means that the complete object with a third inscribed line would have measured at least 8 cm.'

Younger's text in the site's commentary file, and in the [capture of 2019-04-16](https://web.archive.org/web/20190416192926/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html), is `I-NA-[•]-TE` and `TA-NA-MA-JE`, each followed by a line of underscores: no dot, and no 'inf mut'. In the [capture of 2023-11-03](https://web.archive.org/web/20231103092052/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html), the last state, the entry is 'PE 6, folded half, page tablet (Del Freo & Zurbach 2011, p. 91; Hallager 2012, p. 267-269, fig. 3, "terracotta rod")', with `.1: I-NA-[•]-TE •`, a ruling, `.2: TA-NA-MA-JE •` and then 'inf mut', in italics, with no ruling after .2. The site's drawing is that of Hallager 2012, fig. 3, and it has a dot after TE and one after JE (the figure under commit 21's section shows it).

So the first edition and Younger's last page both print a divider after each word and a loss below the second line. This commit writes both. A divider token, `𐄁`, follows each word, before its line break, in all three arrays. After the last ruling come a line break and a lone mark, `𐝫`, in all three arrays: that is how the site writes a text broken below after a ruling, at HT 75, HT 78, HT 96a and PH 8a. Both strings follow: `𐘚𐘅𐝫𐘃𐄁\n—\n𐘳𐘅𐙁𐘧𐄁\n—\n𐝫`. Both rulings stay: the edition prints one under each line, and Younger's last page none under .2.

The record has no image map, so the dividers take no `*900` entry: PE Zg 6 is the first record without a map that gains a divider in this pull request. The explorer skips dividers and marks when it pairs areas with letters, so its eight areas stay, for nine letters, as before. The tabulation gains two divider cells, one after each word, and the item page prints them, so the words after them are renumbered; the lost line gets no cell, as at HT 75, and the page does not show it. The dividers take 'word separator', and the lone mark 'lacuna', 'lacuna at start' and 'lacuna at end'.

The figure below marks the two dots and the broken lower edge on the site's drawing. The photograph, `PEZg6-Inscription.png`, is not marked: its dots cannot be told from the pits of the surface with certainty.

![PE Zg 6, the site's drawing: the two dividers and the broken lower edge](evidence/commit-28/PEZg6-Facsimile_dividers_and_lower_edge.png)

*`PEZg6-Facsimile.png`, the site's drawing of PE Zg 6 (Hallager 2012's fig. 3), enlarged 2.5 times: the two deep dots that commit 28 writes as dividers after I-NA-[?]-TE and TA-NA-MA-JE (circled), and the broken lower edge, the dashed outline under line .2, below which commit 28 writes the lost third line (marked with a line). The record has no image map, so neither has a map entry or an explorer area.* (lineara.xyz image `PEZg6-Facsimile.png`, the drawing of Hallager 2012, fig. 3; the record credits no source; marks drawn by hand from a gridded enlargement)

### THE Zb 5 — the gloss of `JE` is `JE`, not '3/4'

At commit 27 the record has one token, `JE`: the glyph AB 46 (U+10627, `𐘧`), labelled JE in `transliteratedWords` and glossed '3/4' in `translatedWords`. The site's fraction ³⁄₄ is another glyph, A732, labelled ³⁄₄. The photograph has one box, JE, with one explorer area; the record has no drawing.

GORILA edits no text of the record (see below). Younger's text, under THE Zb 6, is the same in the site's `commentary/THEZb5.html`, in the [capture of 2019-04-16](https://web.archive.org/web/20190416192926/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html) and in the [capture of 2023-11-03](https://web.archive.org/web/20231103092052/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html): 'THE Zb 6 (NMA 1110), jug (Raison-Pope 1994, 291: Z4)' and 'JE (sign, not fraction)'. Michailidou 2000–2001 writes, p. 9 (PDF p. 7): 'some Linear A signs have been recognised amongst the potter's marks (meaning in general any marks made before the vase was fired). This is the case of A 318 (PLATE IIB) on the shoulder of a jug'; pp. 13–14 (PDF pp. 14–15): 'A 318 has been found at Akrotiri as a regular potter's mark (in the sense that it is found alone and was incised before firing) on the shoulder of a jug (PLATE IIB)'; and p. 23 (PDF p. 24): 'the jug inv. no. 1110 with the A 318 mark (PLATE IIB)'. The plate's caption is 'B. Jug Inv. no. 1110'. The article names neither JE nor AB 46; its own 'THE Zb 5' is another object, the ostrakon inv. no. 2839 of its plate III A, and the jug inv. no. 1110 has no THE Zb number in it. So the two differ on the sign, and neither reads a fraction.

This commit writes the label as the gloss, `JE`. Only `translatedWords` changes, in the record and in the notebook's copy: the tags, the map, the tabulation and the item page stay as they are (the page prints no gloss), and the explorer's row of translations shows JE.

**KH 1 and KH 50 are the same case, and this commit does not change them.** Each holds a lone `JE` on the same glyph, glossed '3/4': KH 1's token 0 and KH 50's token 5. GORILA III p. 23 (PDF p. 48) prints KH 1 .1 `]JE` before a word divider, and III p. 75 (PDF p. 100) KH 50 .2 `]-JE`, and the site's own commentary files of both have the sign in Younger's column of the text, not in the column of the fractions. This commit holds five records, and those two keep '3/4' with it; the optional commit 30 writes `JE` at both ([Seven lone signs at a break](#seven-lone-signs-at-a-break--the-gloss-becomes-the-label)).

**THE Zb 5's GORILA link opens another vessel's page, and this commit leaves it.** Commit 6 of this pull request moved the record's `imageRightsURL` from `papers/GORILA-Vol4.pdf#page=145`, GORILA IV p. 102, the page of THE Zb 2, to `#page=146`, GORILA IV p. 103, the page of THE Zb 3 alone: a wrong link moved to another wrong page. GORILA IV edits no text of the jug inv. no. 1110: it holds four vases from Thera, THE Zb 1 to 4. Michailidou, p. 7, writes that 'four examples of Linear A on vases from Thera (THE Zb 1-4) had been published in the corpus of Godart and Olivier', with note 4, 'GORILA 4, pp. 101-105'. GORILA IV has no entry for the jug. Its p. XXI lists a 'TE Z 4 (inscription douteuse)' among the numbers of Raison and Pope that it leaves out. Younger's entry gives Z4 as the jug's number in Raison and Pope; Del Freo and Zurbach 2011 (p. 93, nn. 85 and 86) give TE Z 4 to a 'THE fr. vase' among the doubtful documents, the amphora sherd of Michailidou's pp. 12–15, which the site has as THEZb7 with the names TEZ4 and THEfr.vase (the jug's record has TEZ5). I have not seen Raison and Pope. So neither the page that the link opened before commit 6 (p. 102, THE Zb 2) nor the page that commit 6 set (p. 103, THE Zb 3) is right, and no page of GORILA shows the jug. The row for THE Zb 5 in commit 6's list, [GORILA-links/links.md](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/evidence/GORILA-links/links.md), which put the record's entry on p. 103 under THE Zb 3, was wrong, and now says so. The link is left here: this commit holds the text of five records and edits no other field of them. The optional commit 30 empties it ([THE Zb 5 under commit 30](#the-zb-5--the-page-link-is-emptied)).

### What commit 28 changes in counts, tags and search

- **`wordsInCorpus`.** The numeral 1 goes from 310 to 309, the divider from 405 to 407, and the empty key from 2739 to 2741, for PE Zb 7's `[?]` and PE Zg 6's lost line (the key's tokens in the records, the tokens of marks alone and the one empty token, are 560 with this commit, and the table's figure is 2,181 higher, as at commit 27); RE-SA's and JA-WA-PI's lines go, and SE-\*332 and JA-WA-VIR+[?] come in at the end of the words counted once. DA-DU-\*301 keeps its line, since its two unread signs stand at the end of the word, where the key drops the marks, and THE Zb 5's JE keeps its count.
- **Tags.** The new tokens take the tags of a word new to the corpus, with the position tags set for their place, as in the lost-sign commits; 'place name' on SE-\*332 is the rule's, not a reading. I found no tag of another record that this commit makes false: RE-SA and JA-WA-PI stood once each, and SE-\*332 and JA-WA-VIR+[?] stand once each.
- **Explorer.** At PE Zb 7 the numeral stood in the explorer's right-hand column; with this commit line .b spans both columns, `JA-WA-VIR+[?]` and `[?]`. At PE Zg 6 the line of each word ends with its divider, and a last line holds the lone mark. THE Zb 5's row of translations shows JE.
- **Search.** At commit 27 and with commit 28: RE-SA finds 2 records, then 1, and "RE-SA" in quotes 1, then 0 (THE Zb 15 leaves both); "SE-\*332" 0, then 1; JA-WA-PI 1, then 0; JA-WA-VIR+[?] 0, then 1; "DA-DU-\*301" 1, then 0, and DA-DU-\*301-[?]-[?] 0, then 1; 3/4 3, then 2 (THE Zb 5 leaves; KH 1 and KH 50 stay); SE 76, then 77; `[?]` 168, then 170 (DRA Zg 1 and PE Zb 7 join); JE 16 at both.

### Leaving out commit 28, or a commit below it

Commit 28 can be left out with no other change if commit 30 is left out too: the five records then keep the text of commit 27. With commit 30 kept, leaving it out conflicts in four regions, at PE Zg 6's and DRA Zg 1's lines in `LinearAInscriptions.js` and in the notebook's copy ([Leaving out commit 30, or a commit below it](#leaving-out-commit-30-or-a-commit-below-it)); commit 29 adds nothing to it. `git merge-tree` picks it onto no earlier commit without a conflict. Onto commits 23 to 26 one region of count lines in `wordsInCorpus` conflicts, the first three lines, two of which commit 27 moves too. Onto commit 22 PE Zg 6's item page and its tabulation row conflict as well, which hold commit 23's lost-sign cell; onto commit 21 two regions of count lines, with the page and the row; onto commit 20 and earlier three, with the page, the row and PE Zg 6's lines in the records and in the notebook's copy, which hold commit 21's word. So it needs commits 21 and 23 for PE Zg 6, and earlier commits otherwise only through count lines. I can provide it rebuilt on an earlier commit.

With commit 28 kept, leaving out an earlier commit costs more for four commits. Each of commits 1 to 27 was reverted with `git merge-file`, once on commit 27 and once on commit 28, in the ten files that commit 28 changes. Reverting commit 21 conflicts seven times more: four times in `LinearAInscriptions.js`, in PE Zg 6's lines and in count lines, and three times in the notebook's copy of PE Zg 6. Reverting commit 23 conflicts five times more, four times on PE Zg 6's item page and once in its tabulation; reverting commit 22 or 27 once more, in a count line. Every other commit conflicts as often as with commit 27 on top. So with commit 28 kept, commit 27, which can otherwise be left out with no other change, needs a count line rebased, and so does commit 22, which drops clean with commits 23 to 30 left out. No rebase by picks was run.

### What was run for commit 28

The five readings were read before the build: DRA Zg 1's and THE Zb 15's on renders of the editions that the site serves, PE Zb 7's and PE Zg 6's on renders of Hallager 2012, THE Zb 5's in Michailidou's text, Maffre 1972 on Persée's image of the page, and Younger's entries in both captures and in the site's commentary files. They were read a second time, independently, against the built commit; GORILA III pp. 23 and 75 and GORILA IV p. 103 were read then too, for KH 1, KH 50 and THE Zb 5's link. The built commit was checked against commit 27 by script, in 134 checks, none failing: only the five records, three maps and two explorer lines differ, and no other field of the five; the arrays stay in step and both strings are the words joined; each `[?]` that stands for a sign has one mark; every divider entry of a map is box-less, every other entry has a box, and area i is the box of letter i on every picture with a map; the count table moves by the lines above and nothing else; the tags change for four of the five records (THE Zb 5's do not), the notebook's copy for the five, and the tabulations for four; and each item page's reading spec is its tabulation.

In Chrome 158, on a local copy of the site, at commit 27 and with commit 28: the five records and two neighbours of each (PHWa52 and INZb1; ZAZb39 and KNsceau; PEZb3 and PEZb8; PEZg5 and PETSWc; THEZg5 and THEZb7) in the explorer with the real pictures, their boxes and tokens hovered, 0 page errors, with KNsceau's drawing missing from the site at both states; with pictures blocked, clicks on their tokens, 60 at commit 27 and 66 with commit 28, each leaving the clicked record shown and the token lit, and 25 search terms, 6 prefixes in the search box and 5 search links, with no error at either state; and the fifteen item pages, with the real pictures, with no page or console error that commit 27 lacks; the site's own faults on these pages are the same at both states: KNsceau's drawing and an image that PE Zb 7's commentary names are missing; PE Zb 3's page closes a line inside a word six times; and on the twelve pages with a reading the page's reading editor adds an empty word to the parsed reading when it reads its spec again. Not opened for this commit: the charts pages, the network page and `relations/`. None of the five records is in a transaction.

`relations/` and `inscriptionsandwords` are not edited. On `relations/` JA-WA-PI, PE Zb 7's old word, is a node with no edge, and with this commit it occurs in no record: 130 node labels occur in no record, where commit 27 has 129. PE Zg 6's three edges there, labelled with the record's name, join I-NA to TE, I-NA to TA-NA-MA-JE and TE to TA-NA-MA-JE, and have been stale since commit 21, when I-NA and TE became one word. None of the five records is a node of `inscriptionsandwords`. The commentary files are not edited either: PE Zb 7's still reads `JA-WA-PI 1`, PE Zg 6's has no dot and no 'inf mut', and THE Zb 5's already says 'JE (sign, not fraction)'; DRA Zg 1 and THE Zb 15 have none.

## Commit 29: Optional: PE Wy 5 after its first edition

*Optional: 2 records, 7 files.*

The site holds one object from Petras twice. PEWy5 is a 'Tablet' without a context, whose text opens with the one word `OLE-*307`; PEZg5 is a 'Stone object' of LMIB, whose text opens with the two words `OLE` and `*307`. The two records show one photograph and one drawing: `images/PEWy5-Inscription.jpg` and `images/PEZg5-Inscription.jpg` are the same bytes, and so are the two `-Facsimile.jpg`, the drawing of fig. 15 of the first edition. This commit gives PEWy5 the two words, the support 'Nodule', the context 'LMIB' and, at `*307`, PEZg5's Status of Reading 'doubtful', and it gives PEZg5 the support 'Nodule'. PEZg5 is otherwise left as it is, and it stays as a record: the two are not merged ([One object, several records](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/EVIDENCE.md#one-object-several-records)).

Commit 28 left this change out. It rests on the first edition of the Petras inscriptions, which I have read since, on a later article of one of its two editors, and on Younger's page:

- **The first edition** is M. Tsipopoulou and E. Hallager, 'Inscriptions with Hieroglyphs and Linear A from Petras, Siteia', *Studi Micenei ed Egeo-Anatolici* 37, 1996, 7–46, which the site does not serve; it is quoted here, not cropped. Its entry for the object, headed 'PE Wy 5' and with fig. 15, is on pp. 38–39; pp. 7 and 18 give the kind, the find place and the date.
- **The later article** is Hallager 2012, p. 267: the article on PE Zb 7 and PE Zg 6 that is cited in full, with its open-access address, under [commit 28](#commit-28-optional-corrections-from-editions-or-youngers-last-page). It is quoted, not cropped.
- **Younger's page** of the sites other than Haghia Triada, in the state that the site copied into `commentary/`, of 2019 ([capture of 2019-04-16](https://web.archive.org/web/20190416192926/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html)), and in its last state ([capture of 2023-11-03](https://web.archive.org/web/20231103092052/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html)), and the list of supports on Younger's Haghia Triada page, which names the class Wy in its last state alone ([capture of 2023-12-08](https://web.archive.org/web/20231208100907/http://www.people.ku.edu/~jyounger/LinearA/HTtexts.html); not in the [capture of 2019-04-16](https://web.archive.org/web/20190416193018/http://www.people.ku.edu/~jyounger/LinearA/HTtexts.html)).

PE Zg 5 is the number that Younger's page gave the object in 2019; its last state has 'PE Wy 5, object (stone?) unspecified (formerly PE Zg 5)' and, lower down, 'PE Zg 5 (see PE Wy 5, above)'. The site's commentary file is the entry of 2019 and stays with PEZg5; PEWy5 has no commentary file, so Younger's entry shows on PEZg5's page alone. Del Freo and Zurbach 2011 (*BCH* 135), p. 90, list the document as PE Wy 5, with pp. 38–39 and fig. 15 of the first edition (read on Persée's image of the page).

The edition itself is not sure of the object: its description begins 'Nodulus?', and it is not sure that the incisions are an inscription ('if correctly interpreted as such'). The fields of a record cannot carry that doubt, so it is set out [below](#the-doubt-of-the-sources-and-the-one-status-of-reading-that-changes), quoted and not left out.

The commit is optional. No other commit of the pull request touches either record, in any file. Left out, the two records stay as master (9c81beb) has them, and nothing else changes. It needs commit 27 for one region of count lines in `wordsInCorpus`, and it does not need commit 28: [Leaving out commit 29, or a commit below it](#leaving-out-commit-29-or-a-commit-below-it).

### PE Wy 5 — `OLE-*307` becomes `OLE` and `*307`

At commit 28 the record PEWy5 has three tokens, `OLE-*307`, `1` and `¹⁄₂`: `𐙖𐙛`, `𐄇` and `𐝆` in `words`, the first glossed by its own transliteration. PEZg5 has four tokens on the same four glyphs: `OLE`, glossed 'olive oil', `*307`, `1` and `¹⁄₂`. Both records have `𐙖𐙛𐄇𐝆` in `parsedInscription` and in `transcription`.

The edition's entry (p. 38) is headed 'PE Wy 5 (Excavation no: P 89/189; Mus.no: 8606). Fig. 15.' Of the text it says: 'The inscription, if correctly interpreted as such, consists of an ideogram, a «transaction sign», number and fractional sign:', and it prints '1. A 302, A 307 1 A707.', with a comma after 302, no hyphen, and a dot under each digit of 302, 307 and 707 and under the numeral. P. 39: 'The first sign A 302 has very reasonably been identified as the ideogram for olive oil while the second has been interpreted as a «transaction» sign.' A 302 is the sign that the site labels OLE, and A707 the fraction that it labels ¹⁄₂.

Younger's page reads `OLE *307 1 J`, with OLE and 307 underlined, in both states. In 2019 the line stands under 'PE Zg 5 (Siteia Mus. 8606; Tsipopoulou & Hallager 1996: 38-39), Room K, magazine (LM IB context)', which is the site's `commentary/PEZg5.html`, and the page has no entry PE Wy 5. In the last state it stands under 'PE Wy 5, object (stone?) unspecified (formerly PE Zg 5) (Siteia Mus. 8606; Tsipopoulou & Hallager 1996: 38-39), Room K, magazine (LM IB context)'.

So the edition, Younger's page in both states and the site's own record PEZg5 have two signs where PEWy5 has one word. This commit gives PEWy5 the four tokens of PEZg5: `OLE`, with the site's gloss 'olive oil', `*307`, `1` and `¹⁄₂`, and `𐙖` and `𐙛` as two entries of `words`. No glyph changes: `parsedInscription` and `transcription` are untouched.

In `annotations.js` the four tokens of PEWy5 take the four tag lists of PEZg5's entry, token for token, written as an explicit list: OLE has 'logogram', 'commodity', 'Appears at 7 find sites', 'word or logoram' (the file's spelling), 'head word' and 'recurring head word'; `*307` has 'logogram', 'transaction sign', 'Haghia Triada', 'Petras', 'word or logoram', 'assigned number' and 'head word elsewhere'; the numeral and the fraction keep their lists. The rule of the lost-sign commits gives the same lists but for 'recurring head word' on OLE, which the file gives the OLE tokens that open a text, at PEZg5 and at KH103. 'logogram' and 'commodity' on OLE, and 'logogram' and 'transaction sign' on `*307`, are the tags that the file gives these two signs at PEZg5 and elsewhere, not a reading of this commit. 'Appears at 7 find sites' is the file's count, which every OLE token of the file carries; it is copied with PEZg5's list and not recounted, as the find-site counts are left as computed in the rest of the pull request ([Smaller notes](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/EVIDENCE.md#smaller-notes)). Of the six tags of the old token `OLE-*307`, 'word', 'Only instance of word' and 'place name' no longer stand in the entry; 'word or logoram' stands on both new tokens, 'assigned number' on `*307` and 'head word' on OLE. No tag of another record changes.

Both pictures keep their four boxes and their four labels, OLE, `*307`, 1 and ¹⁄₂. In `items_image_map.js` the word numbers of the last three entries follow the tokens: 0, 0, 1, 2 becomes 0, 1, 2, 3. `imagemaps.js` does not change: four areas for four letters, before and after. PEZg5's boxes, which are drawn on the same two pictures up to 20 pixels apart from PEWy5's, are not copied. The record's tabulation in `items_analysis/supplement.json` keeps its one row, with four words for three, and the item page prints four words: its reading spec and its four readings become those of PEZg5's page.

![PE Wy 5, the drawing's map at commit 28 and with commit 29](evidence/commit-29/PEWy5-Facsimile_before_after.jpg)

*`PEWy5-Facsimile.jpg`, the site's drawing, whole and at three times its size (the same bytes as `PEZg5-Facsimile.jpg`): the image-map entries of commit 28 (left) and commit 29 (right), each labelled index:label (word) and its explorer area, on a strip under the picture joined to the box by a line; entries that commit 29 changes in green. The word numbers of entries 1 to 3 change (0, 0, 1, 2 becomes 0, 1, 2, 3); boxes, labels and explorer areas do not.* (lineara.xyz image `PEWy5-Facsimile.jpg`, the drawing of the first edition's fig. 15; the record credits no source; boxes drawn from `items_image_map.js` and `imagemaps.js`)

![PE Wy 5, the photograph's map at commit 28 and with commit 29](evidence/commit-29/PEWy5-Inscription_before_after.jpg)

*`PEWy5-Inscription.jpg`, the site's photograph, whole and at three times its size (the same bytes as `PEZg5-Inscription.jpg`), image-map entries of commit 28 (left) and commit 29 (right), drawn in the same way: the same change.* (lineara.xyz image `PEWy5-Inscription.jpg`; the record credits no source; boxes drawn from `items_image_map.js` and `imagemaps.js`)

### PE Wy 5 and PE Zg 5 — the support 'Nodule', and PE Wy 5's context 'LMIB'

At commit 28 PEWy5's `support` is 'Tablet' and PEZg5's 'Stone object'; PEWy5's `context` is empty and PEZg5's is 'LMIB'. This commit writes 'Nodule' in both records and 'LMIB' in PEWy5. Both are values that the site has: at commit 28, 890 records have the support 'Nodule' and 1,310 the context 'LMIB'.

**The kind.** The edition's description begins 'Nodulus? Almost completely preserved clay lump of rough / irregular dome shape.' (p. 38; the slash is the edition's). Its first page has 'a possible inscribed nodulus (PE Wy 5)' (p. 7), and its discussion '«nodulus(?)»' (p. 39). Hallager 2012, p. 267, has 'an inscribed nodulus(?) without seal impression' and, in a list of the finds, 'a nodulus'. Younger's last state has 'object (stone?) unspecified' at the entry, and 'Wy = miscellaneous nodules (KN Wy 43; PE Wy 5; PH Wy 42; KAST Wy 1)' in the list of supports on the Haghia Triada page. No source has a tablet, and none a stone object but Younger's guess with its query. The edition's own gloss of the class Wy is wider than Younger's: 'The designation Wy has been given to miscellaneous inscribed Linear A documents' (p. 38 n. 23).

**The date.** The edition, p. 18: 'PE Wy 5. Lump of clay with three signs.', 'It came to light in Room K, the magazine' and 'A fire from the kitchen area may have baked the «nodulus», which might therefore be dated to the LM IB period'; p. 7: 'the remaining inscriptions were found in sealed LM IB deposits'. Hallager 2012, p. 267: 'The nodulus(?) and the inscribed sherd were found in LM IB contexts in House II.1'. Younger, in both states: 'Room K, magazine (LM IB context)'. So the date is an inference from the find place on the edition's p. 18 ('might therefore be dated'), and it is plain on its p. 7, in Hallager 2012 and on Younger's page. PEZg5 has 'LMIB' already. The room is not written: the site fills `findspot` at Haghia Triada and Malia only.

`items/PEWy5.html` changes in eleven lines: both descriptions ('A Linear A Tablet from Petras.' becomes 'A Linear A Nodule from Petras.'), Support, Context, which read 'Unavailable' and now reads 'Late Minoan IB' with its dates, three lines of the reading spec and the four readings. `items/PEZg5.html` changes in three: both descriptions and Support. The notebook's copy of the two records follows. After the commit the two records agree in every field but their names and their picture files.

### The doubt of the sources, and the one Status of Reading that changes

The doubt of the sources is not written into the fields, so it is said here. The edition doubts the kind ('Nodulus?', 'nodulus(?)') and the inscription itself: 'Top incised with probably an inscription in Linear A.'; 'The inscription, if correctly interpreted as such'; 'We are not happy about this inscription, but the incisions taken one by one may be read as Linear A signs.' (p. 38). It prints a dot under every digit of A 302, A 307 and A707 and under the numeral. Its conclusion (p. 39): 'an inscribed clay lump found in a store room is not without parallels and seen in this light the incisions on PE Wy 5 do make sense interpreted a Linear A inscription', 'although not done by a «master scribe»'. P. 18 speaks of 'three signs', where the entry lists four elements. Younger underlines OLE and 307. No value of `support`, `site` or `context` on the site carries a query, and the two values are written plain.

**One Status of Reading changes.** Until this commit PEWy5's cells are master's, which mark OLE 'doubtful' and the other three 'certain'; PEZg5's mark OLE and `*307` 'doubtful'. PEWy5's cell of `*307` takes PEZg5's 'doubtful', as its tokens, its gloss and its tags are PEZg5's: the edition dots the sign and Younger underlines it. The numeral and the fraction keep 'certain' in both records, though the edition has dots under both as well. The two records of the one object then agree in every cell. The pull request sets no status anywhere else: a cell that stays keeps its status, and a corrected sign has the status of the sign that it replaces, or none. `items_analysis/supplement.json` has 219 cells marked 'doubtful' on master and at each of commits 1 to 28, and 220 from this commit on.

### What commit 29 changes in counts, tags and search

- **`wordsInCorpus`.** OLE goes from 23 to 24 and `*307` from 6 to 7, each moved to the end of its count group, and the line of `OLE-*307` goes. Both records now hold the same four tokens, so the counts hold the one object twice: of the seven `*307`, five are at Haghia Triada (HT 5, HT 27a, HT 32, HT 89 and HT 127b) and two are this one lump.
- **Tags.** PEWy5's entry alone changes, as said above.
- **Explorer.** PEWy5 shows `OLE` and `*307` as two words where it showed one, and the labels under the two records follow their new fields.
- **Search.** At commit 28 and with commit 29, by the records that the explorer shows: `OLE-*307` finds 1 record, then none; "OLE" in quotes 22, then 23; 'olive oil' 66, then 67; the glyph of `*307` in quotes 6, then 7; 'Stone object' 19, then 18; 'Tablet' 435, then 434; 'Nodule' 890, then 892; 'LMIB' 1310, then 1311. The label `*307`, typed plain or in quotes, throws the site's regular-expression error at both states, as every term that begins with `*` does.

### Leaving out commit 29, or a commit below it

Commit 29 can be left out with no other change: the two records then stay as master has them. `git merge-tree` picks it onto commit 27 without a conflict, so it does not need commit 28. Onto commit 26 and every earlier commit, master included, one region of count lines in `wordsInCorpus` conflicts, and nothing else: the line of `*307` comes to stand between the lines of SE and of U-NA-KA-NA-SI, both of which commit 27 changed. So it needs commit 27 through that one region. I can provide it rebuilt on an earlier commit.

With commit 29 kept, leaving out an earlier commit costs more for commit 27 alone. Each of commits 1 to 28 was reverted with `git merge-tree`, once on commit 28 and once on commit 29. Reverting commit 27 conflicts once more, in those count lines: two regions for one. At commits 1, 13 and 16 a region of count lines that conflicts without this commit takes in the line of `*307`, and the number of regions is the same. Every other commit conflicts as often as on commit 28. Commit 30 does not need this commit: reverting commit 29 with commit 30 kept conflicts nowhere.

### What was run for commit 29

The pages of the first edition (pp. 7, 18, 38 and 39) and of Hallager 2012 (p. 267) were read on renders before the build, with Younger's entries in the four captures and in the site's commentary file, and Del Freo and Zurbach's list on Persée's image of the page. They were read a second time, independently, against the built commit. The built commit was checked against commit 28 by script, in 57 checks, none failing: only the two records differ, PEWy5 in its three word arrays, its support and its context and PEZg5 in its support; both strings are unchanged and are the words joined; PEWy5's two maps keep their boxes and labels, entry i is letter i's label and area i its box, and `imagemaps.js` is unchanged; the count table moves by the three lines above and nothing else; the tags change in PEWy5's entry only, to PEZg5's lists; PEWy5's tabulation row is PEZg5's, cell for cell, and the file has one 'doubtful' cell more and one 'certain' cell less; the notebook's copy follows; and each of the two item pages is master's page with the lines named above rewritten.

The two records were opened in Chrome with the records of commit 30, in one pass at commit 28, with commit 29 and with commit 30: [What was run for commit 30](#what-was-run-for-commit-30) has it. No page error comes from this commit.

`relations/` and `inscriptionsandwords` are not edited. On `relations/` the node `OLE-*307`, which has no edge, names a word of no record with this commit: 131 node labels occur in no record, where commit 28 has 130. Neither record is a node of `inscriptionsandwords`. PEZg5's key, names, pictures, maps, tags, tabulation and commentary file are not edited, and neither record has a credit or a link for the edition's pictures, as before.

## Commit 30: Optional: seven glosses, thirteen fields, one page link

*Optional: 19 records, 14 files.*

This commit makes three kinds of change in nineteen records. None touches a glyph, a label, a word, a count line, a map, a tabulation or a tag.

- **(a) Seven glosses.** The gloss of seven lone signs at a break becomes the sign's label, in `translatedWords` alone: at HT 56a, HT 108, HT 113ter, IO Za 3, KH 1, KH 50 and KN Zb 4.
- **(b) Thirteen fields outside the text**, `support`, `site` and `context`, in eleven records take what the records' sources say.
- **(c) One page link.** THE Zb 5 loses a link that opens another object's page.

The changes rest on different ground, and each part below names its own. (a) rests on the corpus edition, GORILA, and on Younger. (b) rests on one of six kinds of source: the first edition (PE Zg 6, DRA Zg 1, LACH Za 1, MA Zb 15); a later article of the editor (THE Zg 5); the corpus edition and Younger (KY Zg 1, TY Zg 1); one sentence of a paper on another object (TRO Zg 1, TRO Zg 2); a printed reclassification with Younger's gloss (PH Wy 42); and Younger alone (PETS Wc). (c) rests on GORILA IV, which edits no text of the jug. Where a source doubts, differs or was not seen, the part says so. Among these: the kind of PE Zg 6 is disputed; the title of DRA Zg 1's edition ends with a question mark; MA Zb 15's date is the editor's, for a sherd without a stratum; the edition of TRO Zg 1 and 2, the first edition of THE Zg 5 and Hallager 1996, which Younger cites for PH Wy 42's class, were not seen; the word 'nodule' at PH Wy 42 and the whole of PETS Wc's change are Younger's alone.

KH 1's and KH 50's gloss and THE Zb 5's link are among the things that the section on commit 28 names as not changed ([under THE Zb 5](#the-zb-5--the-gloss-of-je-is-je-not-34)); this commit changes these three.

**This commit is not a census of the three fields.** It was built from a list of corrections that was drawn up before the build, and it holds, of that list, the fields that the sources read for it showed wrong or empty. What was noticed beside that list while the commit was built and checked is named under [Known, and not changed](#known-and-not-changed), and left.

The commit is optional, and it does not need commit 29. Nine of its nineteen records are in no earlier commit of the pull request (HT 56a, HT 113ter, IO Za 3, MA Zb 15, PETS Wc, PH Wy 42, THE Zg 5, TRO Zg 1 and TRO Zg 2). Left out, the nineteen records keep the values of commit 28, and nothing else changes. It needs commit 28 at PE Zg 6 and DRA Zg 1 and commit 6 at THE Zb 5's link: [Leaving out commit 30, or a commit below it](#leaving-out-commit-30-or-a-commit-below-it).

### Seven lone signs at a break — the gloss becomes the label

Each of the seven tokens is a lone sign at a break, and the site glosses it as the logogram or the fraction of the same shape: SA as 'flax', JU as 'flour', MI as 'liquid?', AU as 'pig' and JE as '3/4'. GORILA prints six of them with the hyphen of a broken sign-group, and KH 1's with no hyphen, before a word divider. Younger's page reads each as GORILA does, in 2019 and in the last state: HT 56, HT 108 and HT 113ter on the Haghia Triada page (captures of [2019-04-16](https://web.archive.org/web/20190416193018/http://www.people.ku.edu/~jyounger/LinearA/HTtexts.html) and [2023-12-08](https://web.archive.org/web/20231208100907/http://www.people.ku.edu/~jyounger/LinearA/HTtexts.html)), the other four on the page of the other sites (captures of [2019-04-16](https://web.archive.org/web/20190416192926/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html) and [2023-11-03](https://web.archive.org/web/20231103092052/http://www.people.ku.edu/~jyounger/LinearA/misctexts.html)); the site's commentary files hold the lines of 2019. In the tables of the five tablets Younger sets the sign in the column 'statement', not in the column 'logogram'. The gloss becomes the label, as commit 27 did at LACH Za 1's MI and commit 28 at THE Zb 5's JE.

| Record | Token | Gloss | GORILA | Younger, both states |
|---|---|---|---|---|
| HT 56a | 3, `SA[` | 'flax' → `SA` | I p. 109 (PDF p. 145): `.1 [A 188] · SA-[`, SA underdotted; in the tabular copy `SA-[` stands on a row of its own among the sign-groups | `a.1 SA-[` in the column 'statement', SA underlined; `*188 •` in the column 'logogram' |
| HT 108 | 18, `JU[` | 'flour' → `JU` | I p. 175 (PDF p. 211): `.3 JU-[` on a row of its own among the sign-groups | `.3 JU-[` in the column 'statement' |
| HT 113ter | 0, `]MI[` | 'liquid?' → `MI` | I p. 185 (PDF p. 221): `.1 ]-MI-[`; V p. 252 (PDF p. 305), under sign 73: `]-73-[ HT 113ter.1` | `.1 ]-MI-[` in the column 'statement' |
| IO Za 3 | 3, `AU[` | 'pig' → `AU` | V p. 21 (PDF p. 74): `· A-TA-I-*301-WA-JA · AU-[` | `• A-TA-I-*301-WA-JA • AU-[` |
| KH 1 | 0, `]JE` | '3/4' → `JE` | III p. 23 (PDF p. 48): `.1 ]JE` before a word divider, with no hyphen; V p. 213 (PDF p. 266), under sign 46: `]46 KH 1.1` | `.1 ]JE •` in the column 'statement' |
| KH 50 | 5, `]JE` | '3/4' → `JE` | III p. 75 (PDF p. 100): `.2 ]-JE`; V p. 213 (PDF p. 266), under sign 46: `]-46 KH 50.2` | `.2 ]-JE` in the column 'statement' |
| KN Zb 4 | 0, `]JU` | 'flour' → `JU` | IV p. 75 (PDF p. 118): `]-JU · JA-SI · SI[`, JU underdotted | `]-JU • JA-SI • SI[`, JU underlined |

The numeral after KH 50's `]-JE` is not changed: the record has 2, with Younger, and GORILA has one stroke ([Other things seen on the way](#other-things-seen-on-the-way)).

Only `translatedWords` changes, in one line per record in `LinearAInscriptions.js` and in the notebook's copy of the records. The item pages of the seven records do not change: an item page prints no gloss. `annotations.js` does not change either: a token that stays keeps its tags. So `SA[`, `JU[`, `]MI[`, `AU[` and `]JU` still carry 'logogram' and 'commodity', and HT 56a's `SA[` also 'transaction sign'. As at LACH Za 1's MI in commit 27, these tags come with the word's key and are not a reading. HT 68's `[?]-JU` carries the tags of KN Zb 4's `]JU` and is not touched. The two `]JE` carry 'word'. With the commit the corpus has 4 tokens glossed 'flax' where commit 29 has 5, 2 glossed 'flour' for 4, 2 glossed 'pig' for 3, 39 glossed 'liquid?' for 40, and none glossed '3/4' for 2.

Not edited: `network/commodities.js`, which names the glyphs of SA, JU, MI and AU 'flax', 'flour', 'liquid?' and 'pig' for the Transactions graph. Of the seven records HT 108 alone has a transactions file, and its `JU[` has no description there.

![GORILA I p. 109 (PDF p. 145), HT 56a, both copies](evidence/commit-30/HT56a_GORILA_I_109.png)

*GORILA I p. 109 (PDF p. 145), HT 56a, the normalised copy (above) and the tabular copy (below): '.1 [A 188] · SA-[', SA underdotted; in the tabular copy SA-[ stands on a row of its own among the sign-groups.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![GORILA I p. 175 (PDF p. 211), HT 108, both copies](evidence/commit-30/HT108_GORILA_I_175.png)

*GORILA I p. 175 (PDF p. 211), HT 108, the normalised copy (left) and the tabular copy (right): in the tabular copy '.3 JU-[' stands on a row of its own among the sign-groups, after '.3 ][·]-RA2-TI 10'.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![GORILA I p. 185 (PDF p. 221), HT 113ter, both copies](evidence/commit-30/HT113ter_GORILA_I_185.png)

*GORILA I p. 185 (PDF p. 221), HT 113 ter, both copies: '.1 ]-MI-[', '.2 ]4['.* (GORILA I (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![GORILA V p. 21 (PDF p. 74), IO Za 3, both copies of the line](evidence/commit-30/IOZa3_GORILA_V_21.png)

*GORILA V p. 21 (PDF p. 74), IO Za 3, both copies of the line: '· A-TA-I-\*301-WA-JA · AU-['.* (GORILA V (L. Godart and J.-P. Olivier 1985), © École française d'Athènes)

![GORILA III p. 23 (PDF p. 48), KH 1, both copies](evidence/commit-30/KH1_GORILA_III_23.png)

*GORILA III p. 23 (PDF p. 48), KH 1, the normalised copy (left) and the tabular copy (right): '.1 ]JE' with no hyphen, before a word divider, then the logogram and 70[.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![GORILA III p. 75 (PDF p. 100), KH 50, both copies](evidence/commit-30/KH50_GORILA_III_75.png)

*GORILA III p. 75 (PDF p. 100), KH 50, both copies: '.2 ]-JE' and one stroke after it; the record has the numeral 2, which commit 30 does not change. The same page is shown under commit 18 for `QE-[·]`.* (GORILA III (L. Godart and J.-P. Olivier 1976), © École française d'Athènes)

![GORILA IV p. 75 (PDF p. 118), KN Zb 4, both copies of the line](evidence/commit-30/KNZb4_GORILA_IV_75.png)

*GORILA IV p. 75 (PDF p. 118), KN Zb 4, 'HM 2631. Frag. de pithos.' and both copies of the line: ']-JU · JA-SI · SI[', JU underdotted.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### The four lone signs and the 27 NI that keep the site's gloss

Four more lone signs at a break keep the site's gloss: HT 135a's `]MI`, KH 9's `MI[` and ZA 20's `]MI[` ('liquid?'), and HT 23b's `]MU[` ('bovine'). GORILA prints none of the four with a hyphen. HT 135a.4 (I p. 231, PDF p. 267) has `]MI`, underdotted, to the right of the sign-groups and before the number 2. HT 23b.2 (I p. 41, PDF p. 77) `]MU[`, underdotted, KH 9.2 (III p. 35, PDF p. 60) `MI[` and ZA 20.2 (III p. 193, PDF p. 218) `]MI[` each stand alone on a row, to the right of the column of the sign-groups and not in it. Younger's page sets each of the four in the column 'logogram', in both states.

ZA 20 is the least certain of the four. A note under GORILA's copy (III p. 193) prints the sign-group of .1-2 with this sign as its last and calls that 'n'est pas entièrement impossible', and Younger's page has '.1-2: ]DU-RE-ZA-SE-MI[ not impossible'.

The 27 lone NI at a break keep 'figs' as well: Younger's tables have every one of the 27 as a broken FIC in the column 'logogram', in 2019 and in the last state. These eleven signs, the seven above and the four here, and the 27 NI are all the lone syllabograms at a break that the site glosses as a logogram or a fraction.

### The new values 'Clay object', 'Drama', 'Tel Lachish' and 'Petsophas'

'Clay object' is a new value of `support`, formed as the site's 'Stone object' and 'Metal object' are. It is written for seven objects that the sources call clay or terracotta (THE Zg 5: a sherd) and neither a vessel nor, but at PE Zg 6, where the kind is disputed, a tablet: a rod, a reel, an ostrakon, two spindle whorls, a weight and a figurine. All seven had the support 'Stone object' and have the class Zg in the key; 'Stone object' goes from 18 records to 11. 'Drama', 'Tel Lachish' and 'Petsophas' are new values of `site`, each for one record. 'MMIII' and 'Nodule' are values that the site has.

Nothing in the site's code reads `support` or `site` from a list: the explorer builds its labels, search hints and filters from the records, and the item pages print the values as written. `context` is read through two lists, in `tags.js` and in the notebook, and both hold MMIII. So no new value needs a list, a colour or a coordinate.

### PE Zg 6 — support 'Clay object', context 'MMIII'

`support` 'Stone object' becomes 'Clay object', and `context`, which was empty, 'MMIII'.

The first edition, Hallager 2012 (cited in full under [commit 28](#commit-28-optional-corrections-from-editions-or-youngers-last-page); quoted, not cropped), p. 267: 'PE Zg 6 is a terracotta rod with Linear A inscriptions. The rod was discovered in the only pure MM III deposit from Petras excavated to date, in a refuse pit in Sector III.' Younger's page of 2019, which is the site's `commentary/PEZg6.html`, has '"unique" clay rod found in House II "in an MM III pit with possible remains from cult activities."'

The kind is disputed. Hallager chose 'to label it "terracotta rod" instead of tablet or bar' (p. 267); Del Freo and Zurbach 2011 (*BCH* 135), p. 91 n. 75, write 'nous préférons considérer ce document comme une tablette' (read on Persée's image of the page); and Younger's last state has 'PE 6, folded half, page tablet'. No source has stone. 'Clay object' follows the editor and the record's key against Del Freo and Zurbach's list and Younger's last state, and a search for the support 'Tablet' will not find the record.

The item page changes in four lines: both descriptions, Support and Context. Commits 4, 21, 23 and 28 touch the record before this one.

### DRA Zg 1 — support 'Clay object', site 'Drama'

`support` 'Stone object' becomes 'Clay object', and `site`, which was empty, 'Drama'.

The record's own link is its edition, Fol and Schmitt 2000 (`papers/DRAZg1.pdf`, cited in full under [commit 28](#dra-zg-1--da-du-301-becomes-da-du-301--)). P. 56 (PDF p. 1), in the abstract: 'During the excavations at Drama, district of Yambol (SE Bulgaria) in 1996 there was uncovered a clay reel, in the middle section of which five signs are engraved retrograde'; and in the text: 'a pierced clay reel with irregular ends'. Younger's last state has the entry under the heading DRAMA; the page of 2019 has no entry. The article's title ends with a question mark, and Younger's heading quotes Del Freo and Zurbach 2011, p. 86, for a 'doubtful inscription'.

The item page changes in four lines: both descriptions, Support and Location. Its description read 'A Linear A Stone object from .' and now reads 'A Linear A Clay object from Drama.' Commit 28 touches the record before this one.

![DRA Zg 1, the edition, p. 56](evidence/commit-30/DRAZg1_first_edition_p56.png)

*Fol and Schmitt 2000, p. 56 (PDF p. 1 of the site's `papers/DRAZg1.pdf`, the file that the record DRAZg1 links): 'During the excavations at Drama, district of Yambol (SE Bulgaria) in 1996 there was uncovered a clay reel' (the abstract, above) and 'a pierced clay reel with irregular ends' (the text, below).* (A. Fol and R. Schmitt, 'A Linear A Text on a Clay Reel from Drama, South-East Bulgaria?', Praehistorische Zeitschrift 75, 2000, © Walter de Gruyter 2000; lineara.xyz `papers/DRAZg1.pdf`)

### LACH Za 1 — site 'Tel Lachish'

`site` 'Larani' becomes 'Tel Lachish'.

The record's own link is its edition, Finkelberg, Uchitel and Ussishkin 1996 (`papers/LACHZa1.pdf`, cited in full under [commit 27](#lach-za-1--a-break-before-mi-and-se-je-becomes-se-and-)). P. 195 (PDF p. 1): 'The vessel fragment bearing the inscription (Reg. No. 70574/50) was discovered in the 1987 excavation season at Tel Lachish'. Younger's last state has the entry under the heading 'LACHISH, ISRAEL'; the next heading, 'LARANI', 'a village about 6 km SE of Ayia Varvara', stands over LA Zb 1 (bis), whose record keeps 'Larani'. The page of 2019 has no entry for LACH Za 1.

The item page changes in three lines: both descriptions and Location. Commit 27 touches the record before this one.

![LACH Za 1, the edition, p. 195](evidence/commit-30/LACHZa1_first_edition_p195.png)

*Finkelberg, Uchitel and Ussishkin 1996, p. 195 (PDF p. 1 of the site's `papers/LACHZa1.pdf`, the file that the record LACHZa1 links): the title, and 'The vessel fragment bearing the inscription (Reg. No. 70574/50) was discovered in the 1987 excavation season at Tel Lachish'.* (M. Finkelberg, A. Uchitel and D. Ussishkin, 'A Linear A Inscription from Tel Lachish (LACH Za 1)', Tel Aviv 23, 1996; lineara.xyz `papers/LACHZa1.pdf`)

### MA Zb 15 — context 'MMIII'

`context`, which was empty, becomes 'MMIII'.

Pelon 1995 (O. Pelon, *BCH* 119, 1995; read on Persée's image of the page), p. 585, writes of the sherd 89 P 33, whose two photographs and drawing are the record's pictures: 'dépourvu de toute origine stratigraphique précise, mais à placer sans aucun doute dans le courant du MM III'. This is the editor's date of a sherd without a stratum. Younger's page of 2019 has the sherd without a number, as 'MA Zb no. unknown (MA Mus. Strat. P89P33) (Perna 2003: 346, pl. LXVIIIg), globular jug', which the site keeps as `commentary/MAZbno.unknown.html`; the last state keeps that entry and adds 'MA Zb 15 (Del FReo & Zurbach 2011, 89; Pelon 1995, 575-569, fig. 5 & 6) jug base'. Neither has a date.

The item page changes in one line, Context. No earlier commit touches the record. The site does not serve the article, so nothing is cropped.

### THE Zg 5 — support 'Clay object'

`support` 'Stone object' becomes 'Clay object'.

Michailidou 2000–2001 (the article cited in full under [commit 28](#commit-28-optional-corrections-from-editions-or-youngers-last-page), with its open-access address; quoted, not cropped), p. 9: 'a text incised after firing, but not marking a vase: the sherd inv. no. 2839 was a genuine ostrakon'; plate III: 'A. Sherd Inv. no. 2839 with THE Zb 5'. Younger, in both states and in the site's `commentary/THEZg5.html`: 'THE Zb 5', 'ostracon from Akrotiri; inscription made after firing'.

Michailidou and Younger name the text THE Zb 5, with the class of the clay vessels. Del Freo and Zurbach 2011, p. 92, list it as THE Zg 5, which is the site's key, with Michailidou 1992–1993, pp. 7–24, as its edition (read on Persée's image of the page). The site's THEZb5 is Younger's THE Zb 6, the jug of [the last part](#the-zb-5--the-page-link-is-emptied). 'Clay object' follows 'not marking a vase'. That first edition, Michailidou 1993 in Younger's entry, was not seen.

The item page changes in three lines: both descriptions and Support. No earlier commit touches the record.

### KY Zg 1 and TY Zg 1 — support 'Clay object'

At both records `support` 'Stone object' becomes 'Clay object'.

**KY Zg 1.** GORILA IV p. 166 (PDF p. 209), the record's own link: 'Khora M. - Peson en argile.' Younger, in both states: 'clay weight'. The site has a support 'Loom weight' (THEZg15 alone). GORILA's 'peson' may mean one (the French word is used of loom weights and of other weights). This commit writes 'Clay object', which holds on either reading.

**TY Zg 1.** GORILA IV p. 170 (PDF p. 213), the record's own link: 'HM 6585. Statuette en argile.' Younger: 'TC figurine' in 2019, and 'TC human figurine, gender unclear' in the last state.

Each item page changes in three lines: both descriptions and Support.

![GORILA IV p. 166 (PDF p. 209), KY Zg 1](evidence/commit-30/KYZg1_GORILA_IV_166.png)

*GORILA IV p. 166 (PDF p. 209, the page that the record KYZg1 links), KY Zg 1: 'Khora M. - Peson en argile.'* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

![GORILA IV p. 170 (PDF p. 213), TY Zg 1](evidence/commit-30/TYZg1_GORILA_IV_170.png)

*GORILA IV p. 170 (PDF p. 213, the page that the record TYZg1 links), TY Zg 1: 'HM 6585. Statuette en argile.'* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### TRO Zg 1 and TRO Zg 2 — support 'Clay object'

At both records `support` 'Stone object' becomes 'Clay object'.

This rests on one sentence of a paper on another object, DRA Zg 1's edition, Fol and Schmitt 2000, p. 59 (PDF p. 4 of `papers/DRAZg1.pdf`): 'From Troy come two clay spindles (known already since Schliemann's times) with five engraved signs, which only Godart 1994 a and 1994 b, 717 (cf. p. 722 fig. 5) has identified as Linear A documents (TRO Zg 1-2).' Younger, in both states, has 'spindle whorl' at each of the two. The edition, Godart 1994, was not seen.

Each item page changes in three lines: both descriptions and Support. No earlier commit touches either record.

![Fol and Schmitt 2000, p. 59: the two clay spindles from Troy](evidence/commit-30/TROZg1_TROZg2_Fol_Schmitt_p59.png)

*Fol and Schmitt 2000, p. 59 (PDF p. 4 of the site's `papers/DRAZg1.pdf`), one sentence of a paper on another object: 'From Troy come two clay spindles (known already since Schliemann's times) with five engraved signs, which only Godart 1994 a and 1994 b, 717 (cf. p. 722 fig. 5) has identified as Linear A documents (TRO Zg 1-2).'* (A. Fol and R. Schmitt, 'A Linear A Text on a Clay Reel from Drama, South-East Bulgaria?', Praehistorische Zeitschrift 75, 2000, © Walter de Gruyter 2000; lineara.xyz `papers/DRAZg1.pdf`)

### PH Wy 42 — support 'Nodule'

`support` 'Tablet' becomes 'Nodule'.

GORILA II p. 95 (PDF p. 155) has the piece among the roundels, as PH Wc 42, under the page head 'PHAISTOS - RONDELLES', with 'HM 1531 - 1,70 x 1,70 x 0,40 cm.': a disc 1.7 cm across, and no tablet.

The class Wy is printed in a paper that the site serves, `papers/PKZb24.pdf`: in I. Schoep's note on the inscribed material, a part of the report 'Excavations at Palaikastro, 1994 and 1996' (Schoep 1998 in Del Freo and Zurbach's list). Its p. 266 n. 92 (PDF p. 48) follows 'E. Hallager's new classification of Linear A W-documents' and says: 'Some other awkward documents, previously classified as roundels, have now also been brought into separate categories (e.g. Ph Wc 47 as Zb 47, Ph Wc 42 as Wy 42)'.

The word 'nodule' is Younger's alone: 'Wy = miscellaneous nodules (KN Wy 43; PE Wy 5; PH Wy 42; KAST Wy 1)', in the list of supports on the Haghia Triada page in its last state. The entry, on the page of the other sites, reads in both states 'PH Wy 42, formerly PH Wc 42 (HM 1531; reclassified by Hallager 1996: 2, p. 7)'. 'Nodule' is the site's own value for PH Wg 45. The first edition of the Petras inscriptions glosses Wy otherwise: 'miscellaneous inscribed Linear A documents' (the edition cited under [commit 29](#commit-29-optional-pe-wy-5-after-its-first-edition), p. 38 n. 23). Hallager 1996 was not seen.

The item page changes in three lines: both descriptions and Support. No earlier commit touches the record.

![GORILA II p. 95 (PDF p. 155), PH Wc 42 among the roundels](evidence/commit-30/PHWy42_GORILA_II_95.png)

*GORILA II p. 95 (PDF p. 155): the page head 'PHAISTOS - RONDELLES' and the entry PH Wc 42 (the site's PHWy42), with 'HM 1531 - 1,70 x 1,70 x 0,40 cm.' under its drawing: a small disc among the roundels.* (GORILA II (L. Godart and J.-P. Olivier 1979), © École française d'Athènes)

![The site's papers/PKZb24.pdf, p. 266, note 92](evidence/commit-30/PHWy42_PKZb24_p266_n92.png)

*The site's `papers/PKZb24.pdf`, p. 266 (PDF p. 48), note 92, whole: 'We follow E. Hallager's new classification of Linear A W-documents', and at its end 'Some other awkward documents, previously classified as roundels, have now also been brought into separate categories (e.g. Ph Wc 47 as Zb 47, Ph Wc 42 as Wy 42).'* (I. Schoep, 'A note on the inscribed material of the 1994 excavations', in J. A. MacGillivray, L. H. Sackett, J. M. Driessen and others, 'Excavations at Palaikastro, 1994 and 1996', The Annual of the British School at Athens 93, 1998, 221–268, at p. 266; lineara.xyz `papers/PKZb24.pdf`)

### PETS Wc — site 'Petsophas'

`site` 'Petras' becomes 'Petsophas'.

This rests on Younger alone, with the record's key. Younger's page of 2019 has, under the heading PETSOPHAS, 'PETS Wc, roundel found, Fall 1993', and its last state 'PETS Wc no no., roundel found, Fall 1993 (unpublished)'. The record has no text and no picture, and no edition was found. The site's `missing-images.txt` has Younger's line of 2019 among the records of which it says 'Uncertain if these even exist'.

The Location is corrected all the same: the one source that names the record has it under PETSOPHAS, and 'Petras' goes with the first two letters of the key, PE, where the key begins PETS. The site files the libation tables of that hill under Palaikastro: nine PKZa records whose commentary files name it, seven with '(Petsophas)' and two with '(probably Petsophas)'.

The item page changes in three lines: both descriptions and Location. No earlier commit touches the record.

### THE Zb 5 — the page link is emptied

`imageRightsURL` 'papers/GORILA-Vol4.pdf#page=146' becomes the empty string.

Commit 6 of this pull request set the page to GORILA IV p. 103, which is the page of THE Zb 3, where master had p. 102, the page of THE Zb 2 ([its part under commit 28](#the-zb-5--the-gloss-of-je-is-je-not-34)). The record is the lone sign on a jug: Younger has 'THE Zb 6 (NMA 1110), jug (Raison-Pope 1994, 291: Z4)', and Michailidou 2000–2001, plate II, 'B. Jug Inv. no. 1110'. GORILA edits no text of it: GORILA IV has four texts from Thera, THE Zb 1 to 4 (pp. 101–105, PDF pp. 144–148: on a pithos rim, on two jugs and on a lid), and this sign is none of the four (GORILA IV's p. XXI lists a 'TE Z 4 (inscription douteuse)' among the numbers that it leaves out; Younger gives that number to this jug, Del Freo and Zurbach and the site's own names to the sherd of THEZb7: see [the part on commit 28](#the-zb-5--the-gloss-of-je-is-je-not-34)); Michailidou, p. 7, writes that 'four examples of Linear A on vases from Thera (THE Zb 1-4) had been published in the corpus of Godart and Olivier'.

The empty value is the site's own for its 186 records without a source page. No outside address is written: the item pages write an outside address as a link below the site's own root (`href="../https://..."`), which is broken on the 17 records that have one.

The item page changes in the two lines of the link, the picture's and the one under References; both then point to the site's root, as on the pages of the other records without a link. The row for THE Zb 5 in commit 6's list, [GORILA-links/links.md](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/evidence/GORILA-links/links.md), says that this commit empties the link.

![GORILA IV pp. 102 and 103 (PDF pp. 145 and 146): THE Zb 2 and THE Zb 3](evidence/commit-30/THEZb5_GORILA_IV_102_103.png)

*GORILA IV, the whole pages 102 (left; PDF p. 145, the page that THEZb5 linked on master: THE Zb 2) and 103 (right; PDF p. 146, the page that commit 6 set: THE Zb 3). Neither is the jug of the record THEZb5; commit 30 empties the link.* (GORILA IV (L. Godart and J.-P. Olivier 1982), © École française d'Athènes)

### Known, and not changed

Known as wrong, empty or doubtful, and not changed here because they were not on the list from which the commit was built:

- **PKZg22's support 'Stone object'.** The record is also named PKWy22. Its drawing on the site is fig. 21 (a) of the paper cited above for PH Wy 42 (`papers/PKZb24.pdf`, p. 265, 'Wy22'), where the text under 'WY 22' begins 'Part of a pierced clay disc' (p. 266, the page of note 92).
- **The empty Location of ANZb1 and INZb1.**
- **The Location 'Arkhalkhori' of the twelve records named ARKH and of ARGZg1,** which Younger's page has under the headings ARKHANES and ARGOS.

On the list, and left as it is:

- **PEWs's support 'Tablet'.** Younger's last state has 'PE Ws, nodule unspecified (HM)', but the document is in none of the lists of the Petras inscriptions that were read (the first edition of the Petras inscriptions, p. 7; Hallager 2012, p. 267; Del Freo and Zurbach 2011, pp. 90–91), and `missing-images.txt` names it under the same heading as PETS Wc. With commit 29 and this commit it is the one record of the 1,056 with a W class in the key (Wa, Wc, Wy and the like) whose support is 'Tablet'.

Not edited: the commentary files; `relations/` and `inscriptionsandwords`, where no label stops occurring with this commit; `network/commodities.js`; and the other fields of the nineteen records.

### What commit 30 changes in search and on the pages

- **Search.** With commit 29 and with commit 30, by the records that the explorer shows: 'flax' finds 2 records, then 1; 'flour' 4, then 2; 'pig' 3, then 2; 'liquid?' 24, then 23; '3/4' 2, then none; 'Clay object' none, then 7; 'Stone object' 18, then 11; 'Tablet' 434, then 433; 'Nodule' 892, then 893; 'Drama' none, then 1; 'Tel Lachish' none, then 1; 'Larani' 2, then 1; 'Petsophas' none, then 1; 'Petras' 12, then 11; 'MMIII' 16, then 18. The search box offers four new hints: 'Clay object' as a Support, and 'Drama', 'Tel Lachish' and 'Petsophas' as Locations.
- **Explorer.** The row of translations shows the label at the seven signs; the labels under the eleven records follow their new fields, and THE Zb 5's link label goes.
- **Item pages.** 35 lines change on twelve pages: four each on PE Zg 6's and DRA Zg 1's, one on MA Zb 15's, two on THE Zb 5's and three on each of the other eight. The pages of the seven records of (a) do not change.
- **Counts and tags.** No count line of `wordsInCorpus` and no tag changes.

### Leaving out commit 30, or a commit below it

Commit 30 can be left out with no other change: the nineteen records then keep the values of commit 28. `git merge-tree` picks it onto commit 28 without a conflict, so it does not need commit 29; reverting commit 29 with commit 30 kept gives the same files. Onto commits 6 to 27 four regions conflict: PE Zg 6's support line and DRA Zg 1's site and support lines stand directly above the transcription line that commit 28 rewrote, in `LinearAInscriptions.js` and in the notebook's copy. Onto commit 5 and earlier commits, master included, four more conflict, at THE Zb 5's link, which commit 6 set: its line in the two files and the two lines of its item page. So it needs commit 28 at PE Zg 6 and DRA Zg 1, and commit 6 at THE Zb 5's link.

With commit 30 kept, leaving out an earlier commit costs more for two commits. Each of commits 1 to 28 was reverted with `git merge-tree`, on commit 29 and on commit 30. Reverting commit 28 conflicts in four regions where it conflicts in none without this commit, at PE Zg 6's and DRA Zg 1's lines, as above. Reverting commit 6 conflicts in four more, at THE Zb 5's link: 24 regions for 20. Reverting commit 21 conflicts no more often, but its two regions at PE Zg 6, one in each of the two files, take in the support line. Reverting any other commit conflicts no more often. So with commit 30 kept, commit 28, which can otherwise be left out with no other change, needs those four regions resolved.

A single change of this commit can be left out by restoring its line in the two files and, for a field or the link, the lines of its item page.

### What was run for commit 30

The readings were read on renders of the printed pages: the GORILA pages named above; the editions of DRA Zg 1 and LACH Za 1 and the Palaikastro report, which the site serves; Hallager 2012 and Michailidou 2000–2001; and Pelon 1995 and Del Freo and Zurbach 2011 on Persée's images of the pages. Younger's entries were read in the four captures and in the site's commentary files. All of it was read a second time, independently, against the built commit. Not seen: Hallager 1996, Godart 1994, Michailidou 1992–1993 and Raison and Pope 1994.

The built commit was checked against commit 29 by script, in 136 checks, none failing, and in the same 136 as it stands without commit 29: only the nineteen records differ, each in the one or two fields named above and in no other; at the seven tokens of (a) the glyphs, the label and the tags are as before and every other gloss of the record stays; the four lone signs that keep the site's gloss, HT 68's token and PEWs are untouched; `annotations.js`, `supplement.json`, the image maps and the count table are the files of commit 29, byte for byte; the notebook's copy follows in the same lines; each of the twelve item pages is the page before with the lines of its changed fields rewritten; and the pages of the seven records of (a) are unchanged.

In Chrome 158, on a local copy of the site, at commit 28, with commit 29 and with commit 30: 56 records, the twenty-one that the two commits change, PEWs and two neighbours of each, in the explorer with the real pictures, their boxes and tokens hovered, with no page error at any of the three states; clicks on their tokens, 464 at commit 28 and 466 with commit 29 and with commit 30, with the pictures served, with no page error and no click error at any state; 47 search terms, 9 prefixes in the search box and 14 search links at each state; the 56 item pages; and the readers of the three fields, that is the labels under the records, a click on each label of the changed records and every address that an item page's link opens, with no error. Fields and labels differ at PEWy5 and PEZg5 alone with commit 29, and at the eleven records of (b) and THE Zb 5 alone with commit 30; PEWs reads alike at the three states.

The site's own faults that the pass logs are the same at the three states. Among them: the label `*307`, typed plain, in quotes or as a search link, throws the search's regular-expression error; eight of the 56 item pages close a line inside a word; an image that the commentary names is missing on IO Za 2's page and on KN Za 19's; on the 54 pages with a reading the page's reading editor changes the parsed reading when it reads its spec again, as in the pass for commit 28; and HT W 231c lists a drawing that the site does not hold. With pictures blocked the click pass logs 'drawImage' errors at two unchanged neighbours, PE 2 and MA Wc 7, in some runs and not in others, at commit 28 too; with the pictures served it logs none. Not opened for this commit: the charts pages, the network page and `relations/`.

## The notation on the explorer and the item pages

Screenshots from Chrome, with the site served locally and its own fonts. "At commit 15" is the state before commit 16; "after commit 23" is the record after the last of commits 16 to 23, which differs from commit 22 only on the item pages.

![explorer, commit 15](evidence/screenshots/explorer_HT45b_before.png)

*The explorer at commit 15, HT 45b: PA is hovered; the word stops at the divider.* (lineara.xyz page; the pictures are crops of GORILA plates, © École française d'Athènes)

![explorer, after](evidence/screenshots/explorer_HT45b_after.png)

*After commit 23: `PA-[?]-A` is one word. In the glyph row the mark is a patch between PA and A, both boxes light up, and the tooltip shows the tags of a word new to the corpus.* (lineara.xyz page; the pictures are crops of GORILA plates, © École française d'Athènes)

![item page, commit 15](evidence/screenshots/item_HT45b_before.png)

*The item page at commit 15: PA, the divider (`*900` in the ASCII blocks) and A.* (lineara.xyz page; the pictures are crops of GORILA plates, © École française d'Athènes)

![item page, after](evidence/screenshots/item_HT45b_after.png)

*With commit 23: `PA-[?]-A` in the ASCII blocks, and a patch in the Linear A blocks.* (lineara.xyz page; the pictures are crops of GORILA plates, © École française d'Athènes)

![explorer, PK Za 12](evidence/screenshots/explorer_PKZa12_after.png)

*PK Za 12 after commit 23: `A-[ ]-NE` and `U-NA-RU-KA-[?]-JA-SI`, the second hovered.* (lineara.xyz page; the pictures are crops of GORILA plates, © École française d'Athènes)

![item page, PK Za 12](evidence/screenshots/item_PKZa12_after.png)

*The same record's item page with commit 23: the counted sign prints; the gap does not.* (lineara.xyz page; the pictures are crops of GORILA plates, © École française d'Athènes)

![explorer, THE Zb 13](evidence/screenshots/explorer_THEZb13_after.png)

*THE Zb 13 after commit 23: `KA-A-SI-[[[?]-[?]-TE]]`, one token with the `[[ ]]` inside it.* (lineara.xyz page; the pictures are from the record's first edition, Karnava and Nikolakopoulou 2005)

![explorer, HT 95b](evidence/screenshots/explorer_HT95b_after.png)

*HT 95b after commit 23: the lone `[?]` hovered, on a line of its own in the word rows.* (lineara.xyz page; the pictures are crops of GORILA plates, © École française d'Athènes)

![explorer, KN Wa 51](evidence/screenshots/explorer_KNWa51_after.png)

*KN Wa 51 after commit 23: the lone `[?]`, with the tooltip of a bare mark and no box.* (lineara.xyz page; the pictures are from the record's first edition, Hallager 1995)

![item page, KN Wa 51](evidence/screenshots/item_KNWa51_after.png)

*KN Wa 51's item page with commit 23: the readings are empty, because its only sign is unread.* (lineara.xyz page; the pictures are from the record's first edition, Hallager 1995)

## What changes elsewhere on the site

### `wordsInCorpus`

`wordsInCorpus` leaves out words with a lost sign inside, defined on hyphen slots, so it differs from a recount there; a word with its lost signs at an edge keeps its key. The evidence for commits 1 to 15 already says, under [Smaller notes](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/EVIDENCE.md#smaller-notes), that the table is no recount.

### Charts and clicks

`wordsInCorpus` leaves these words out, but the charts and a click compare stripped glyphs. A-[?]-[?]-JU, A-[?]-I, A-DU-[?]-ZA and, with commit 20, NE-[?]-KI join A-JU, A-I, A-DU-ZA and TY 3a's NE-KI+[?]; `[[A-[?]-[?]-[?]-JA]]` and A-[ ]-NE stay with A-JA and A-NE, as at commit 15. In the charts' Words view 15 more words with a lost sign inside stand as groups of their remaining signs, such as the group of PA-A for PA-[?]-A. Only a change to `stripErased` would alter this, and it would cut IO Za 2's JA-SA-SA-RA-ME off that word.

Charts, all six views and Words and Characters again with photos on, all pictures drawn: 0 page errors at commit 15, with commit 22 and with commit 23. Only records of the 81 move, and commit 22 equals commit 23 in every group. `charts/test.html`: only commit 22's four letters differ.

### Tags

Corpus-wide tags stay as computed, as in commits 1 to 15. A word with a lost sign inside takes the tags of a word new to the corpus, and a new word with an assigned number also takes 'place name'. A token stored whole keeps its tags, also where `wordsInCorpus` no longer counts it under its old key, so MA 4b's `[[A-[?]-[?]-[?]-JA]]` keeps 'Appears at 3 find sites' and PK Za 12's `A-[ ]-NE` keeps 'Palaikastro' and 'Thera'.

### Search

`[?]-QE` finds the record but highlights only in quotes, as `VIR+[?]` does at commit 15. `[?]` alone hits every `?` in the corpus: 167 records at commit 23, against 111 at commit 15 (168 at commit 27, 170 with commit 28). `-[?]-` finds 34, `[?]-` 57 and `-[?]` 54. In 131 search terms with `[?]`, `[ ]`, `[[` and quotes, typed in Chrome, no exception arises that commit 15 does not have.

### Transactions

22 of the 81 records are in `network/transactions.js`, and 21 of them match their record at commit 15. 16 of those change their token count, which would put 187 indexed entries out of step, since the network page lights a transaction's tokens by their position among the record's entries. So, as commit 15 does for the records whose tokens an earlier commit splits, joins, adds, removes or moves, the commits that re-sequence a record re-align its entries in `network/transactions.js` and in its file in `network/transactions/final/`, one entry per token, in order:

- commit 16: KN Zb 35, where the recipient of JA-DI-WI goes to JA, and DI and WI get entries without a role;
- commit 18: HT 11a, HT 29, HT 31, HT 87, HT 94b, HT 97a, HT 106, HT 108, HT 122a, HT 126a, KH 7a, KH 11, TY 3a, ZA 4a and ZA 9;
- commit 19: HT 95b;
- commit 20: KH 7a again, for `NE-[?]-KI`.

In such a record an entry whose token the commit leaves as it is moves with its token unchanged, and an entry whose token is joined, split or written anew takes the token's word and transliteration and keeps its role; split parts and added tokens get entries without one. So 13 parties take their word's new reading, `[?]-RA₂-TI` for RA₂-TI for example, two of them KH 11's and TY 3a's recipients, which leave A-DU for `A-DU-[?]-ZA` and `A-DU-[?]-[?]`: the page has 424 nodes where commit 15 has 422. At two places a join meets two roles in one word. HT 87's `A-RA-[?]-A-TU` joins two commodities of one transaction: the word keeps one, and the edge 'A-TU undefined', which throws on hover, goes, so the page has 815 edges where commit 15 has 816. HT 94b's `RA-[?]-DE-ME-TE` joins a sender and a recipient: the word keeps the recipient, so HT 94b-7 has no sender, and the sender RA that HT 94b-8 and -9 name lights nothing.

In Chrome, at commit 15, with commit 22 and with commit 23, no edge lights another token than its entry's beyond the 13 that do so at commit 15; without the re-alignment 82 more would, in 15 records. 36 of commit 15's 816 edges light other words, or go, with commit 22 and with commit 23: 32 the same tokens, read anew, the 3 of HT 94b, and the one that goes.

Left as they are: the parties in each record's transactions list; the entries of the words that commits 17, 20, 21 and 22 change in place (HT 6b, HT 9b, HT 29, HT 31, HT 115b, PE 2 and ZA 6a), which keep the old reading; and 12 entries in 8 of the re-aligned records that were older than their tokens at commit 15 already, such as ZA 9's two `*22F` for `*21F`. These move with their tokens unchanged, so that no label or party changes but those of the words commits 16 to 23 rewrite.

### Pages left as they are

`relations/` and `inscriptionsandwords` are left as they are. On `relations/`, 53 node labels stop occurring in the corpus, beside the 74 already stale at commit 15:

`*21F-TU` `*28B-TI` `*309-RI-WA-JU` `*309B-*34-PU-PI` `*309B-KI-PU` `*309C-DA-JU` `*309C-RU-KA` `*47-TE` `A-DI-KI-TE-TE` `A-I` `A-NA` `A-RU-RA` `A-TA-NA` `A-TU` `DA-*118` `DA-DA` `DA-WA` `DE-ME-TE` `DE-SU` `DU-WA-TO` `I-NA` `I-NA-I-DA` `I-WA-JA` `I-ZA` `JA-DI-WI` `JA-SA-U-NA-KA-NA-SI` `JA-U-PA-MA-I-DA` `KA-A-SI-TE` `KI-TA` `KO-E` `MA-I` `MA-JU` `MA-RI-RE-I` `NE-TI` `O-TI` `PI-TI-NE-A` `QA-*305` `RA-KI-NI-SE` `RA₂-DU` `RA₂-TI` `RU-PI-*305-MI` `SA-RA` `SI-SI-ZA-NE-*310` `SI-VIR+[?]` `SU-KI` `TA-NA-SU-TE-KE` `TA-NE` `TI-SA` `TU-ME-SE` `TU-SE-SU-KI` `U-NA-RU-KA-JA-SI` `WA-JA-PI` `WI-PI`

On `inscriptionsandwords`, HT 122a's PA and HT 62+73's SA-RA stop matching, on 4 of its 107 edges.

These pages ran in Chrome at commit 15, with commit 22 and with commit 23, as did the network page. 43 of the network page's 816 edges throw 'p.i is not iterable' on hover at commit 15, and 42 of its 815 with commit 22 and with commit 23, all of them at commit 15 too; `relations/` throws on hover at commit 15 and after, on all 206 of its 3,080 edges tried: its nodes are words, and `showTablet` looks them up as inscriptions. `broken/` fails at load the same way at all three.

### Glosses that go

A word that gets longer or loses a sign takes its transliteration as `translatedWords`, so these hand glosses go: JU 'flour' in ARKH 4a and HT 68, A-DU '"assessment"?' in KH 11 and TY 3a, A-DI-KI-TE-TE 'from Dikte' in PK Za 11, and MI 'liquid?' in KN Wa 51; and, in the optional commit 27, 'requesting' at PK Za 27 and 'liquid?' at LACH Za 1, while 'ewe' and 'flax' are withheld from two new tokens (its section has the reasons). PK Za 8's U-NA-KA-NA-SI takes the site's 'requesting'. If you prefer to keep a hand gloss, I can put it back. Commit 28 also replaces '3/4' at THE Zb 5, for another reason: the sign is no fraction ([its part](#the-zb-5--the-gloss-of-je-is-je-not-34)). The optional commit 30 replaces seven more glosses of lone signs at a break with the signs' labels ([its part](#seven-lone-signs-at-a-break--the-gloss-becomes-the-label)).

### Item pages

With commit 23 the pages print the lost sign. If commit 23 is dropped, the pages print the word without the lost sign, with the figures given under [commit 23](#commit-23-optional-item-pages-show-the-lost-sign). KN Wa 51, KN Wb 51 and KN Wc 43's pages have empty readings, with commit 23 too: their only signs are unread.

### What was run

At commit 15, with commit 22 and with commit 23, in Chrome 156: the explorer on all 1,721 records with the real pictures, 0 page errors; 6,370 tokens hovered in all three rows and 16,224 boxes hovered with commit 22 and 23 (6,458 and 16,232 at commit 15), each tooltip right; 12,740 clicks on tokens with commit 22, each leaving the clicked record shown and the token lit; all 1,720 item pages, 0 page errors from the pages. Against commit 15, 16,224 boxes keep their letter, 0 change letter, and 8 go, commit 22's. 149 boxes sit on another word, in 22 records, all among the 81, each word holding the letter. On the 1,639 untouched pages readings, boxes, maps and specs are the same.

That pass ran on the commits as they stand here, the 'place name' tags above included. The trees with commit 20 or commit 21 left out were built and checked by script, and not opened in Chrome. No other browser, no phone width and no visitor's local Aegean font was tried, nor the real GitHub Pages. The drop figures above come from `git merge-file` on each commit above the one left out, among commits 16 to 23: they hold with the optional commits 24 to 30 left out as well; [EVIDENCE.md on `pr2-evidence`](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/EVIDENCE.md#leaving-out-commits-24-and-25-or-a-commit-below-them) says what 24 and 25 add when they are kept, and the sections on [commit 26](#leaving-out-commit-26-or-a-commit-below-it), [commit 27](#leaving-out-commit-27-or-a-commit-below-it), [commit 28](#leaving-out-commit-28-or-a-commit-below-it), [commit 29](#leaving-out-commit-29-or-a-commit-below-it) and [commit 30](#leaving-out-commit-30-or-a-commit-below-it) what those add.

## Checked, not changed

Places a reader may expect to see here and will not, with the reason. The sources are cited as above; none of these changes in commits 16 to 23 or in commits 26 and 27, and of the places named under [Younger's pages after the site's copy](#youngers-pages-after-the-sites-copy) the optional commit 28 changes PE Zb 7 .b and PE Zg 6, and the optional commit 30 four of the fields named under [Other things seen on the way](#other-things-seen-on-the-way).

### The places that keep a divider between two marks

Five places keep `𐝫𐄁𐝫` in `parsedInscription`, and those five and ZA 20 in the transcription.

- **HT 27b .6, `VIN 𐄁 GRA`.** Neither copy of GORILA I p. 51 (PDF p. 87) prints anything between them. Younger has `b.6 VINa [•] GRA • SA 4`, and V p. 277 (PDF p. 330) draws the dot between them in A 597 at HT 27b.2.6. There is no lost sign and no split word here, only a divider that Younger restores and GORILA V's index supports.
- **HT 62+73, HT 73 .2.** A real divider: GORILA I p. 117 (PDF p. 153) has a tick, and Younger `.2 ] •`.
- **HT 140 .2, `U-*34-SI 𐄁`.** The record follows GORILA I p. 237 (PDF p. 273), `U-*34-SI`, half-brackets, `*86-SI-*118-KA` 3, and Younger's first table. Younger's second layout has `[•]-SI-*118`.
- **HT W 231c, `𐝫 𐄁 𐝫`.** Younger's page HT154N has `]•[` for HT W 231C, after Raison and Pope 1994, 149: a bare bullet between breaks, written both for a divider and for an unread sign. It is not in GORILA as far as I found, and no first edition was consulted.
- **IO Za 2, `U-NA-KA-NA-SI 𐄁 I-PI-NA-MA`.** GORILA V p. 19 (PDF p. 72) has `]SI`, a divider in half-brackets, `I PI NA MA ·`. A real, damaged divider.
- **ZA 20 .2, in the transcription.** GORILA III p. 193 (PDF p. 218) has `]MI[` and `]4` in its tabular copy, no divider, and the apparatus '.2 Traces de trois signes après MI'. Younger has `.2 ]•` 4 in the logogram column. If that bullet is one of GORILA's traces, the divider is a lone lost sign; the place is not settled.

### Bullets that stay dividers

- **Younger's bullet beside a break, where GORILA, or at SKO Zc 1 the first edition, prints a divider:** HT 144 (GORILA I p. 239, PDF p. 275), HT 154b (I p. 245, PDF p. 281), KH 83 (III p. 99, PDF p. 124), ZA 18a (III p. 191, PDF p. 216), AP Za 1 (IV p. 3, PDF p. 46), ARKH 1a (III p. 3, PDF p. 28), and SKO Zc 1, whose first edition (`papers/SKOZc1.pdf`, p. 325, PDF p. 7) has 'a probable punctuation mark'. GORILA prints a divider at the six it holds, often underdotted.
- **SY Za 12, token 0.** The divider stands for Younger's first bullet, `] •`, underlined, with a space after it and no hyphen to A; the drawing in the site's picture has a slanted stroke, not a dot. If it is a sign, it is the fault that commits 22 and 21 repair at KN Wb 51 and KN Wc 43; if it is a divider, it stays. ArchEph 2008 was not consulted, so I cannot decide it, and I leave it.
- **HT 123+124a .7-9.** Younger reads the divider as erased, `[[•]]`; GORILA I p. 211 (PDF p. 247) keeps a tick. A divider either way.
- **HT Zd 157+156.** GORILA IV p. 135 (PDF p. 178) has a full-height stroke before WI in all three copies, and a dot after it in the normalised copy only; Younger has one bullet. Commit 10 holds a divider here, and nothing shows a lost sign.

### Readings where the sources differ and the record follows one of them

- **PH(?) 31b .4, `RI-RU-MA-TI`.** GORILA I p. 319 (PDF p. 355) and V p. 75 (PDF p. 128) have an illegible sign, with RI only in the apparatus; Younger reads RI, underlined. The record follows Younger, the site's text source, so this is not HT 6b's case, where both editions print the illegible sign. If taken: `[?]-RU-MA-TI`, and RI's glyph, entry and area go.
- **TY 2 .2b, .3b, `*309-DA-PU`, `*309-RI-JU`.** GORILA V p. 76 (PDF p. 129) prints `.2β [·]-DA PU-[·]` and `.3β RI-[·]-JU`; Younger has `.2 *309a+DA+PU[ ]` and `.3 *309a+RI-JU[`. These are signs only GORILA V prints, and the trailing marks at commit 15 already say the group is damaged.
- **TY 2's layout.** GORILA V p. 76 sets each group in the word column and the vase in the logogram column; Younger writes ligatures throughout, and the record does the same. Taking GORILA V's layout would need eight splits and one rearranged pair, 39 → 47 tokens, in both maps. It is an edition's choice on a larger scale, so the lost signs go in place only.
- **MI 2 .4, `KA`.** The record follows GORILA V p. 57 (PDF p. 110), `]KA[`; Younger has `] • [`, underlined.
- **PK Za 15.** GORILA IV p. 41 (PDF p. 84) has a trace and a divider before JA, with 'Trace de signe à gauche'; Younger has `]-•`. The record has neither, and I leave it.
- **HT 28b .6.** GORILA I p. 53 (PDF p. 89) has `E[ ]`; V p. 71 (PDF p. 124), row HT 28b.6, has `[·] ?` in the tabular column; Younger has a bullet in the logogram column. No word is affected, and the sign's place is not settled.
- **HT 49a .7, `TU-SU-PU₂`.** GORILA I p. 93 (PDF p. 129) has `[·]-SU PU2` in its tabular copy and draws a sign before SU in its normalised copy; V p. 72 (PDF p. 125), row HT 49a.7, puts TU in the tabular column, Younger's reading. The record's reading stands.
- **SY Za 3.** Younger's second fragment holds three bullets and a `[•]`, on a reading of which Younger writes 'SE and the following TE are rather doubtful'. GORILA V p. 67 (PDF p. 120) has the first fragment only. A separate small fault stays too: the glyph strings hold a TE that the token lists lack.

### Marks that are not lost signs

- **Restored signs.** IO Za 2's JA-SA-SA-RA-ME and U-NA-KA-NA-SI, IO Za 9's JA-SA-SA-RA-ME and U-NA-KA-NA-SI, IO Za 14's and IO Za 15's SI-RU-TE, IO Za 16's U-NA-RU-KA-NA-SI, SY Za 8's A-TA-I-\*301-WA-JA and TL Za 1's I-PI-NA-MA and SI-RU-TE: the mark is the edge of signs Younger restores from the formula, not a lost sign. GORILA prints less (V p. 19, PDF p. 72; V p. 33, PDF p. 86; IV p. 59, PDF p. 102), and a fix needs glyph, map and explorer edits. Commit 15 gave TL Za 1's `parsedInscription` the glyphs of its words, so from commit 15 on it holds the restored signs too.
- **Lost elements of one sign.** KH 13's `*304-CYP`, where the mark is the lost lower part of the ligature (GORILA III p. 43, PDF p. 68, apparatus: \*304+PA), KH 94's QA-PU (one damaged compound sign, which the optional commit 25 writes as A 510), and complex signs such as `*180+[•]`, `VIR+[•][` in Younger, which commit 15 already writes with `+[ ]`, `+[?]` or a sign number.
- **ZA 11a.** The mark is a small destroyed space between ME and TA₂, at most a word divider (GORILA III p. 173, PDF p. 198). No sign is lost.
- **ARKH 2 .3-4.** Younger's `[•]` is a conjecture in a note, not in the text or GORILA's.

### Younger's pages after the site's copy

Where it does not say otherwise, the rest of this document cites Younger from the site's `commentary/` files, with one exception. At SKO Zc 1 the site's file lacks the two lines of Younger's transcription, `fragment 1: ]vest. • NA-TU-*301-NE[` and `fragment 2: ]QA-KI-TI[`, which both captures have. The bullet cited under [Bullets that stay dividers](#bullets-that-stay-dividers) is the first line's. The second line, with each of its three signs underlined, is the reading that the record has on master and that commit 2 changes to QA-KI-ZU after the first edition: that change follows the first edition against Younger, as [its evidence](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/EVIDENCE.md#skozc1--fragment-b-reads-zu-not-ti) now says. The site's files hold every other bullet of the Wayback Machine's captures of Younger's two pages of texts of 2019-04-16, and some passages twice. Younger went on editing the pages. The last captures with their text are of 2023-12-08 (the Haghia Triada page) and 2023-11-03 (the other sites), and from 2024-02-24 on the archive holds error pages.

I compared the capture of 2019 with the last one first in their bullets, entry by entry: Younger's bullet is both the word divider and the mark of a sign left unread. Since then I have compared the two states in full, row by row. By a rough count the text of about a quarter of the entries on each page differs in some way, commentary included; SA-RO at HT 9a.1, HT 17 .2 and HT 19 .2-3, for example, is `SA-*315/RO` in the last state. At records whose text commits 1 to 26 change, the rows of Younger's later transcription differ beyond the bullets at these places: SA-RO is `SA-*315/RO` at HT 17 .2, HT 42+59 .2-3 and HT 62+73 (HT 73 .3, `SA-*315/RO-QE[`); at HT 42+59 the `]7` of .1-2 and the U of OLE+U at .7-8 are underlined, new marks of doubt, and a bar after the U is gone; HT 33 .1 has a break mark after the logogram, `*401VAS+*304 {*653}[`; HT 93 a.9 reads `]-KA`; KH 94 .1 has the number `{*510}` in its row; SAM Wa 1 is SA Wa 1, and its seal text is `A-SA`; PE Zg 6 has 'inf mut' where it had the ruling after the second word; HT 38 .3 and PS Za 2 change in the formulas of the sign numbers and in the names of the fragments, with the same signs; and, in the commentary, a new remark at HT 95b .2 names three candidates for the trace. At seven records whose text the commits do not change (HT 8b, HT 9a, HT 34, HT 94a, KH 8, KH 21, KH 82) a row differs too, and Younger's commentary differs at more records; no section quotes any of it.

None of the sections on HT 17, HT 42+59, HT 62+73, HT 33, HT 38 or PS Za 2, in this document or in [the evidence for commits 1 to 15](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/EVIDENCE.md), quotes the words that changed. Those on HT 17, HT 42+59 and HT 62+73 do not quote SA-RO at all, nor OLE+U or the 7; HT 33's quotes the row `.1 SA-RA2 • *401VAS+*304` without its sign number and its end, where the new break mark stands; HT 38's does not quote the TELA rows; PS Za 2's quotes signs that are the same in both states, and what changed there is the naming of the fragments. The sections on HT 93a .6-7 and on PE Zg 6 under commit 21 quote words that are the same in both states. The sections on KH 94 .1, SAM Wa 1 and HT 95b .2, and those on PE Zb 7 .b and PE Zg 6 under commit 28, quote what changed, and say so. At the four records of the optional commit 27, HT 154, HT 97b, LACH Za 1 and PK Za 27, the later text is what that commit follows: [Commit 27](#commit-27-optional-four-readings-that-the-edition-and-younger-share). At PE Zb 7 .b and PE Zg 6 the optional commit 28 follows it, with the first edition: [Commit 28](#commit-28-optional-corrections-from-editions-or-youngers-last-page). The optional commits 29 and 30 cite the last state beside printed sources, for the name PE Wy 5, for the class Wy and for the headings DRAMA and LACHISH: [Commit 29](#commit-29-optional-pe-wy-5-after-its-first-edition), [Commit 30](#commit-30-optional-seven-glosses-thirteen-fields-one-page-link).

Where the bullets differ at a record that this pull request changes:

- **IO Za 2 .2.** `I-•-•[` became `I-DA-•[`. The optional [commit 26](#commit-26-optional-read-the-second-sign-of-ioza2-2-as-da-i-da-) follows it.
- **HT 123+124 b.3.** The main table had `*188-DU •` 10 and now has `*188-DU` 10, with no divider; the alternative arrangement of side b keeps `*188-DU •`. Commit 10's optional change adds this divider to the transcription, and [its evidence](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/EVIDENCE.md#ht123124b--divider-after-188-du-in-the-transcription) cites Younger 'in both arrangements', which holds for the site's copy and, in the last state, for one of the two. GORILA V's corrigenda and the word arrays are as that section says.
- **PH 2 .1.** The table is the same, `A-SE-TU-QIf` 1. The note `.1: 1 or •`, which [the evidence for commit 3](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/EVIDENCE.md#ph2--drawing-box-for-the-numeral-1-misses-its-stroke) quotes, is gone, and Younger now writes: 'This mark may be a slightly curved up-stroke to the last sign on the line: RA; without this up-stroke, line 1 would be a perfect header without any numeral -- OR the numeral is 1, ...'. Commit 3 moves the box of the numeral 1 onto this mark and RA's box off it. It follows the record, GORILA and Younger's table, which keep the numeral.
- **IO Za 16.** The line `.a-.b: ] AROM • JA-SA-SA-RA-ME • U-NA-RU-KA[-NA-SI`, which [the evidence for commit 9](https://github.com/senegrom/lineara.xyz/blob/pr2-evidence/EVIDENCE.md#ioza16--ja-sa-sa-ra-me-cut-at-the-corner) quotes, is gone. The lines `.a:` and `.b:`, whose hyphens join JA-SA-SA-RA-ME across the corner, are as before.
- **PE Zg 6.** The entry is PE 6 in the last state, 'folded half, page tablet', with a divider after each of its two words: `.1: I-NA-[•]-TE •` and `.2: TA-NA-MA-JE •`. Commit 21 writes `I-NA-[?]-TE`. The first edition, E. Hallager, 'Literacy at Petras and three hitherto unpublished Linear A inscriptions', in M. Tsipopoulou (ed.), *Petras, Siteia: 25 years of excavations and studies* (Monographs of the Danish Institute at Athens 16, 2012), 265–275, pp. 267–268 with fig. 3, prints `.1 I-NA-[•]-TE ·` and `.2 TA-NA-MA-JE ·`, a ruling under each line, and 'inf. mut.'. Del Freo and Zurbach 2011, 91, list the document as `PE <6>`, with Hallager 2012, p. 267-269, fig. 3, as its first edition. So the dividers after both words are the first edition's and Younger's last page's, against the record at commit 27, which has none, and so is the loss below the second line. The optional commit 28 writes both: [PE Zg 6 under commit 28](#pe-zg-6--a-divider-after-each-word-and-the-lost-line-below).
- **HT 93.** A new paragraph of commentary restates the `O-TI-[•]` of a.6-7 as `O-TI-•`. Apart from the bullets, row a.9 reads `]-KA` where it read `]KA`.

At PE Zb 7, a record that only the optional commit 28 touches, **.b** read `JA-WA-PI` 1 and now reads `.b: JA-WA-VIR (100/102) [•]`. The remark under it, which said 'the number 1 is a tall vertical stroke, perhaps too tall to be a number', now says 'line b, last sign is a tall vertical stroke, perhaps too tall to be a number; a small arc at its base might refer to sign \*60, RA?', and still speaks of 'the PI'. Younger's entry cites Hallager 2008, 359; Del Freo and Zurbach 2011, 91, give Hallager 2012, p. 271, fig. 4, as the first edition. Hallager 2012 prints `a AB 08` / `A` and `b AB 57-54-100/102 [•]` / `JA-WA-100/102 [•]` (p. 271, with the drawing in fig. 4 on p. 270), calls the third sign of b 'enigmatic' ('The most tempting interpretation of this sign is A 100/102'), and leaves the last unread ('difficult to suggest any interpretation for this last sign'). So the first edition and Younger's last page agree against the record's `JA-WA-PI` 1 at commit 27. The optional commit 28 writes their reading: [PE Zb 7 .b under commit 28](#pe-zb-7-b--ja-wa-pi-and-1-become-ja-wa-vir-and-).

**PK Za 27** is a new entry of the last state, `a-b:] • JA-SA-SA-RA-ME • U-NA-KA-[`, with two dividers, where the site's record has JA-SA-SA-RA-ME and U-NA-KA-NA-SI on two lines and no divider. The optional commit 27 now follows the first edition and Younger's last page there: [PK Za 27 under commit 27](#pk-za-27--two-dividers-and-u-na-ka-na-si-becomes-u-na-ka).

The other differences in the bullets are entries under new names with the same bullets (KN Wc 43, whose `[•]` commit 21 writes, as KN Wy 43; KN Wa 40 as KN 49, PSI Za 2 as PSE Zb 2, THE tablet 5 as 'THE page? tablet 5', `KN Zb <27>` as `KN Zb 27`, PO Zc 1 as POR Zc 1) and new commentary (HT 96, HT Wc 3004). Ten Haghia Triada entries stand under joins in the last state (HT 23+150, HT 27+48, HT 30+77, HT 40+76, HT 45+71, HT 70+151, HT 95+113bis, HT 128+134, HT 137+138, HT 140+132+145), with no difference in their rows: what differs is the heading, a note at HT 45+71 and the remark at HT 95b .2.

### Other things seen on the way

Two numerals differ, outside the class of these commits, with no edit. KH 50 .2, the numeral after JE: GORILA III p. 75 (PDF p. 100) prints 1 in both copies and the drawing on III p. 74 (PDF p. 99) has one stroke; commit 15 and Younger have 2, and V p. 78 (PDF p. 131) has no row. HT 62 .2, the numeral after KA-KU: the tabular copy on I p. 117 (PDF p. 153) reads `7[` and its apparatus credits it to Pugliese Carratelli 1945; the normalised copy has four strokes; Younger and commit 15 have 4.

At commit 28 LACHZa1's `site` field is 'Larani' (the vessel is from Tel Lachish), PKZa27's credit reads 'Knappet', and HT154. has no credit and no GORILA link; commit 27 leaves all three. Of commit 28's records, PEZb7 and PEZg6 have no credit and no link (PEZb7's drawing and black-and-white photographs are Hallager 2012's fig. 4, PEZg6's drawing its fig. 3); PEZg6's support is 'Stone object', where the edition has a terracotta rod and Younger's last page a page tablet; and DRAZg1's support is 'Stone object' too, for a clay reel, and its `site` is empty. Commit 28 leaves them all. The optional commit 30 corrects LACHZa1's `site`, PEZg6's and DRAZg1's support and DRAZg1's `site`, and fills PEZg6's context ([Commit 30](#commit-30-optional-seven-glosses-thirteen-fields-one-page-link)); the credits and the missing links stay as they are.

### What this does not cover

The list of places comes from comparing the records with Younger, with the glyph strings and with SigLA, so an illegible sign that only GORILA prints is found only if one of those also carries it. A scan of GORILA V's index, pp. 141–322, closes this for groups, not for lone illegible signs, which the index does not list. The trace-only tokens that stand alone on their line, 509 at commit 15, 510 from commit 18 on and 511 with commit 28, whose new one, PE Zg 6's lost line, was read, were not read one by one: ZA 4a .1 is an example, normalised `][.][`, tabular `]vest.[`, Younger `] vest. [`; the bare mark stays. 257 further differences between the strings and the tokens in how they write a lacuna were not read on the page. At KH Wa 1020, KN 49, PSI Za 2 and THE tablet 5, Younger's bullet beside a break was not checked against a first text, and at KH 12, KH Wc 2066, KH Wc 2070, ZA 1a, PH 12a and HT 25b Younger's dividers were not read in either edition; nothing is proposed for them. The first editions of the records in commit 21 were not consulted, but for PE Zg 6's, Hallager 2012, which prints the word as commit 21 writes it, and the dividers and the loss below that the optional commit 28 writes; PE 2's, Tsipopoulou and Hallager 1996, was not consulted for commit 21; read since (commit 29 rests on it for PE Wy 5), it counts four signs in PE 2's gap ([PE 2 .2](#pe-2-2--a-gap-inside-ru-pi-305-mi)), which this PR does not write. Of Younger's pages after the site's copy only the last captured state was compared with the capture of 2019. This list of places does not claim to be complete.
