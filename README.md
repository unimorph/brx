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

- `brx`: the data, one form per line: `lemma<TAB>form<TAB>features`. Accepted alternative forms of some cells are included as extra rows, marked with an LGSPEC tag (see Language specifics).
- `brx.derivations`: derived words, one per line: `base<TAB>derived word<TAB>parts of speech<TAB>affix` (see Derivations).

Example: `मानसि	मानसिफोरखौ	N;ACC;PL` ("people", accusative plural).

Multiword lemmas (compounds and light-verb constructions such as आबाद खालाम) are included; the inflection goes on the last word.

## Coverage

- 13,859 nouns, 6,044 verbs, 3,268 adjectives, and the personal pronouns
- 568,632 rows: 519,913 main forms plus 48,719 alternative forms
- 8,760 derivations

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
| COMPV | -निख्रुइ | than |

## Pronouns

आं / जों (1st), नों / नोंसोर (2nd), बि / बिसोर (3rd), and the honorific forms नोंथां / नोंथांमोन and बिथां / बिथांमोन (tagged `ELEV`).
- **NOM:** plain pronouns use the bare form for the subject. The emphatic forms with -यो (आङो, बियो) are included as alternative forms (LGSPEC7). Honorific pronouns take -आ (बिथाङा).
- **Other cases:** on pronouns, ESS is -नाव and APPRX is -निथिं.

## Adjectives

| features | example | meaning |
|---|---|---|
| ADJ | गेदेर | big |
| ADJ;CMPR | गेदेरसिन | bigger (also देरसिन, LGSPEC14) |
| ADJ;SPRL | गेदेरसिनथार | biggest (also देरसिनथार, LGSPEC14) |
| ADJ;ACC;SG | गेदेरखौ | the big one (object) |
| ADJ;ACC;PL | गेदेरफोरखौ | the big ones (object) |

- **Case and number:** a plain adjective can stand for a person or thing (गेदेरखौ "the big one"), and it then takes the same endings as a noun. Comparatives and superlatives can take these endings too, but those forms are not listed.
- **Comparison:** given for single-word adjectives that describe something. Some adjectives have only the case forms: those in -नाय, -आरि and -ग्रा; ordinals, number and quantity words; words that already mean "very" (-थार, -द्राय) or "already" (-खा); words for a place, origin, time or kind (हादोरनां "national"); and either-or states (गोथै "dead").
- **Comparatives from a root:** साबसिन "better" and साबसिनथार "best" come from the root साब, which is not used as an adjective by itself, so साब has only these two forms. The same goes for दुखु, जर, उन, रुइ and बुं.
- Adjectives of two or more words, and adjectives that are already inflected forms (such as genitives in -नि or negatives in -यै), have no table.

## Verbs

| features | example | meaning |
|---|---|---|
| V;IMP | जा | eat! |
| V;PRS | जायो | eats |
| V;PST | जाबाय | ate, has eaten |
| V;FUT | जागोन | will eat |
| V;PROG | जादों | is eating |
| V;PROG;PST | जादोंमोन | was eating |
| V;PROSP | जासै, जागौ | is about to eat |
| V;NEG | जाया | doesn't eat, won't eat |
| V;PST;NEG | जायाखै | didn't eat |
| V;PST;RMT;NEG | जायाखैमोन | hadn't eaten |
| V;PROG;NEG | जायासै | isn't eating |
| V;COND | जागौ | would eat |
| V;OBLIG | जानां | having to eat |
| V;DEB | जानांगौ | should eat, must eat |
| V;IMP;POL | जादʼ | please eat |
| V;IMP;LGSPEC5 | जालाय | go on, eat (also जासाय, LGSPEC10) |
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
- **LGSPEC10:** the urging imperative with -साय, an alternative to -लाय (जासाय next to जालाय). These rows carry both LGSPEC5 and LGSPEC10.
- **LGSPEC11:** spelling without य after ि, इ, ी or ई. The main form has य and the row without it is tagged: the subject and locative of nouns and adjectives (मन्थ्रिआ next to मन्थ्रिया, हिन्दीआव next to हिन्दीयाव) and the negative of verbs (जिआ next to जिया).
- **LGSPEC12:** spelling with व, an alternative to the form with आ. It is given for the negative of verbs ending in ु, ू, उ, ो, ौ or ʼ (नुवा next to नुआ, नुवाखै next to नुआखै, होवा next to होआ), and for the subject and locative of nouns and adjectives ending in ु, ू, उ, ौ or औ (आखुवा next to आखुआ, आखुवाव next to आखुआव).
- **LGSPEC13:** spelling with a separate आ for nouns and adjectives that end in an unwritten o, an alternative to the joined form (इन्द्रआ next to इन्द्रा, इन्द्रआव next to इन्द्राव).
- **LGSPEC14:** comparative and superlative made from the bare root, without the prefix of the adjective (देरसिन next to गेदेरसिन, जौसिन next to गोजौसिन). It is given for 15 adjectives.
- Rows with LGSPEC6–14 are alternative forms of the cell without the tag; the untagged row is the main form.
- **Two readings of -गौ:** a -गौ form can mean "would" or "is about to, is going to" (अंखारगौ "is coming out"), so it is listed twice, as V;COND and as V;PROSP. So V;PROSP has two main forms, -सै and -गौ.
- **Prohibitive दा-:** the prefix goes on the verb itself. When the last word is only a suffix (हो, जा, लां and so on), दा- goes on the word before it and the two are written together: रान हो, दारानहो. After a describing word or a noun, हो takes दा- itself: बाद हो, बाद दाहो. A few spellings stand for two verbs and have both forms: मान दाहो (from "pay respect") and दामानहो (from "cause to itch").
- **Echo verbs** such as बखा बखि are negated on a helper verb (बखा बखि दाखालाम), so their negative cells are left out.
- **दं "to be present"** has no regular negative, prohibitive or -बाय past forms, so these cells are left out.
- **No tense on V;NEG:** the plain negative -आ covers both present and future, so it has no tense feature.
- **ESS for the locative:** UniMorph has no LOC, so the locative -आव is tagged ESS.
- **APPRX for -थिं:** -थिं gives a direction, while -हा (ALL) goes to a specific place.

## Derivations

`brx.derivations` lists words of my lexicon that are formed from another word with a suffix or prefix, for example:

| base | derived word | parts of speech | affix |
|---|---|---|---|
| फालि | फालिग्रा | V:N | -ग्रा |
| बान | बिबान | V:N | बि- |

- Affixes are written in their dictionary form, with a full vowel letter (-ऐ, not the vowel sign), so the spelling inside the word can differ slightly.
- -ऐ and -यै are two different suffixes: -ऐ forms adverbs of manner, and -यै is negative (माव, मावै). In the word, both are written with ै after a consonant (गोलाव, गोलावै; माव, मावै) and with यै after a vowel (हेला, हेलायै), so the affix column shows which suffix it is.
- When a word has several affixes and the step in between is not a word of its own in my lexicon, the affixes are written together: फोजोब, फोजोबहोग्रा, -होग्रा.
- Forms that belong to the inflection tables (cases, tenses, converbs) are not repeated here. The exception is a word that has its own entry with its own part of speech, for example a noun or adjective in -नाय, or an adjective in -यै or -गौ: it is listed as a derivation too.
- A derived word can be spelled like an inflected form and still be a different word: बुलाय with the reciprocal suffix -ज्लाय looks the same as the urging imperative of बु.
- Compounds are not included.

## Not in the inflection tables

- **Clitics and particles:** focus particles such as -बो, -सो, -थʼ; question markers such as -खो, -खोमा, -दिया; and similar.
- **Derivation** (see Derivations):
  - causative, passive, reciprocal, iterative and inchoative affixes
  - habitual stems with -लु
  - verbal modifiers such as -हां "almost" and -मार "surely"
  - derived nouns

  Derived words that have their own entry in the lexicon appear as lemmas of their own.
- Demonstratives and numerals: not yet.

For words with endings that are not in these tables (मानसिखौबो, जाहांदों), my analyser [MorphBRX](https://github.com/dhrubajgayary-blip/MorphBRX) splits them into base and endings.

## Checks

- **Lexicon forms:** the generated verb forms match the inflected forms already in my lexicon for 95% of past (-बाय), 98% of progressive (-दों) and 98% of past progressive (-दोंमोन) forms. The rest are mostly errors in the lexicon itself.
- **Corpus:** I also checked the forms against a Bodo text corpus of about 6.7 million words. For nouns that are common in the corpus, genitive, nominative and accusative forms are found for more than 60% of them; for common verbs, participle, converb, present and negative forms for more than 60%. The rarer cells are mostly unattested in a corpus of this size, which is expected.

## Changes

**Version 1.2** (December 2026)
- Added inflection tables for adjectives: case and number, comparatives in -सिन and superlatives in -सिनथार.
- Nouns, verbs, pronouns and derivations are the same as in version 1.1.

**Version 1.1** (December 2026)
- Added `brx.derivations`.
- Added plural forms with -निख्रुइ (मानसिफोरनिख्रुइ, N;COMPV;PL). Version 1.0 had only the singular.
- Added a second row, V;PROSP, for every -गौ form.
- Updated the lemmas from my lexicon: about 580 nouns and verbs are new. About 670 noun and verb lemmas of version 1.0 have a corrected spelling, 151 were removed from the lexicon or merged with another entry, and 185 are no longer in the tables, mostly because their part of speech changed or they are already inflected forms.
- Nouns ending in ी or ई now take -या and -याव (हिन्दीया, हिन्दीयाव). The spellings of version 1.0 are kept as LGSPEC11 rows.
- Corrected the present of verbs ending in ु or उ (नुयो, not नुओ), and added the negative with व as an alternative for verbs ending in ु, ू, उ, ो, ौ or ʼ (नुवा next to नुआ, LGSPEC12). Nouns ending in ु, ू, उ, ौ or औ have the same alternative (आखुवा, आखुवाव).
- Added the spelling without य as an alternative after ि and इ (मन्थ्रिआ next to मन्थ्रिया, जिआ next to जिया, LGSPEC11), and the spelling with a separate आ after an unwritten o (इन्द्रआ next to इन्द्रा, LGSPEC13).
- Added the urging imperative with -साय (LGSPEC10).
- Corrected six verbs that end in an unwritten o, such as स and थाद (सयो, सआ, सयै).
- Corrected the prohibitive of verbs that end in a separate suffix (दारानहो, not रान दाहो), and removed दङा, दादं, दंबाय and the past and progressive negatives of दं.

**Version 1.0** (December 2026): first release, inflection only.

## Archived version

This data is archived on Zenodo: https://doi.org/10.5281/zenodo.24866108. This DOI always leads to the newest version; each version also has its own DOI on that page.

## Contributors

Dhruba J. Gayary

## License

Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0): https://creativecommons.org/licenses/by-sa/3.0/
