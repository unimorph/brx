# Bodo (brx)

UniMorph data for **Bodo** (Boro, ISO 639-3 `brx`), a Tibeto-Burman language spoken mainly in Assam, India. Bodo is written in Devanagari, and all forms here are in standard Devanagari spelling.

## About Bodo

- **Constitutional status:** Bodo is one of the 22 scheduled languages of India. It was added to the Eighth Schedule of the Constitution by the Constitution (92nd Amendment) Act, 2003.
- **Official status in Assam:** since 1985, Bodo has been used as an associate official language for specified purposes in areas of Assam with a substantial Bodo population (Assam Official Language (Amendment) Act). In 2020, the Assam Official Languages (Amendment) Act made it an associate official language of the state, after the Bodo peace agreement of January 2020.
- **Where it is spoken:** mainly in the Bodoland Territorial Region of Assam.
- **Script and schooling:** Bodo is written in Devanagari, and it is used as a medium of instruction in schools up to the secondary level.

## About this data

This dataset was built from a hand-curated lexicon of about 34,000 headwords, using affix join rules determined by me. The tags follow the UniMorph schema (4.0 features).

## Files

- `brx`: the data, one form per line: `lemma<TAB>form<TAB>features`. Accepted alternative spellings of some cells are included as extra rows, marked with an LGSPEC tag (see Language specifics).

Example: `मानसि	मानसिफोरखौ	N;ACC;PL` ("people", accusative plural).

Multiword lemmas (compounds and light-verb constructions such as आबाद खालाम) are included; the inflection goes on the last word.

## Coverage

- 13,661 nouns, 6,029 verbs, and the personal pronouns
- 445,334 rows: 419,609 main forms plus 25,725 alternative spellings

## Nouns

Number (singular unmarked, plural -फोर) × case:

| case | suffix | meaning |
|---|---|---|
| (bare) | — | |
| NOM | -आ | subject |
| ACC | -खौ | object |
| GEN | -नि | of |
| DAT | -नो | to (a person) |
| ESS | -आव | in, at (the Bodo locative) |
| ABL | -निफ्राय | from |
| ALL | -हा | to (a place) |
| APPRX | -थिं | towards |
| INS | -जों | with, by |
| COMPV | -निख्रुइ | than (singular only) |

## Pronouns

आं / जों (1st), नों / नोंसोर (2nd), बि / बिसोर (3rd), and the honorific forms नोंथां / नोंथांमोन and बिथां / बिथांमोन (tagged `ELEV`).
- **NOM:** plain pronouns use the bare form for the subject. The emphatic forms with -यो (आङो, बियो) are included as alternative forms (LGSPEC7). Honorific pronouns take -आ (बिथाङा).
- **Other cases:** on pronouns, ESS is -नाव and APPRX is -निथिं.

## Verbs

| features | example | meaning |
|---|---|---|
| V;IMP | जा | eat! |
| V;PRS | जायो | eats |
| V;PST | जाबाय | ate, has eaten |
| V;FUT | जागोन | will eat |
| V;PROG | जादों | is eating |
| V;PROG;PST | जादोंमोन | was eating |
| V;PROSP | जासै | is about to eat |
| V;NEG | जाया | doesn't eat, won't eat |
| V;PST;NEG | जायाखै | didn't eat |
| V;PST;RMT;NEG | जायाखैमोन | hadn't eaten |
| V;PROG;NEG | जायासै | isn't eating |
| V;COND | जागौ | would eat |
| V;OBLIG | जानां | having to eat |
| V;DEB | जानांगौ | should eat, must eat |
| V;IMP;POL | जादʼ | please eat |
| V;IMP;LGSPEC5 | जालाय | go on, eat |
| V;IMP;NEG | दाजा | don't eat |
| V.PTCP | जानाय | eaten, eating |
| V.PTCP;PST | जानायमोन | that was eaten |
| V.PTCP;NEG | जायै | not eaten |
| V.CVB | जानानै | by eating (also जाना, LGSPEC8) |
| V.CVB;COND | जाबा | if one eats (also जाब्ला, LGSPEC9) |

## Language specifics

- **LGSPEC5:** the urging imperative with -लाय ("go on, do it").
- **LGSPEC6:** contracted plural nominative -फ्रा, an alternative to -फोरा (मानसिफ्रा next to मानसिफोरा).
- **LGSPEC7:** emphatic subject form of the plain pronouns with -यो (आङो, बियो), next to the bare form.
- **LGSPEC8:** short converb -ना, an alternative to -नानै (जाना next to जानानै).
- **LGSPEC9:** conditional converb -ब्ला, an alternative to -बा (जाब्ला next to जाबा).
- Rows with LGSPEC6–9 are alternative forms of the cell without the tag; the untagged row is the main form.
- **No tense on V;NEG:** the plain negative -आ covers both present and future, so it has no tense feature.
- **ESS for the locative:** UniMorph has no LOC, so the locative -आव is tagged ESS.
- **APPRX for -थिं:** -थिं gives a direction, while -हा (ALL) goes to a specific place.

## Not included

- **Clitics and particles:** focus particles such as -बो, -सो, -थʼ; question markers such as -खो, -खोमा, -दिया; and similar.
- **Derivation:**
  - causative, passive, reciprocal, iterative and inchoative affixes
  - habitual stems with -लु
  - verbal modifiers such as -हां "almost" and -मार "surely"
  - derived nouns

  Derived words that have their own entry in the lexicon appear as lemmas of their own.
- Adjectives, demonstratives and numerals: not yet.

## Checks

- **Lexicon forms:** the generated verb forms match the inflected forms already in my lexicon for 94% of past (-बाय), 98% of progressive (-दों) and 96% of past progressive (-दोंमोन) forms. The rest are mostly errors in the lexicon itself.
- **Corpus:** I also checked the forms against a Bodo text corpus of about 6.7 million words. For nouns that are common in the corpus, genitive, nominative and accusative forms are found for two thirds or more of them; for common verbs, participle, converb, present and negative forms for more than 60%. The rarer cells are mostly unattested in a corpus of this size, which is expected.

## Archived version

Version 1.0 of this data is archived on Zenodo, with the alternative spellings in a separate file: https://doi.org/10.5281/zenodo.24866109

## Contributors

Dhruba J. Gayary

## License

Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0): https://creativecommons.org/licenses/by-sa/3.0/
