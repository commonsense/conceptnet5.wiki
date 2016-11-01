ConceptNet is built from multilingual data, and covers hundreds of languages.

## Identifying languages

Languages in ConceptNet are identified by their [BCP 47](https://tools.ietf.org/html/bcp47) language code, a two- or three-letter code that's been standardized by IANA (and formerly by ISO). 

When languages overlap and sources disagree on how to distinguish them, we usually represent them only as the broadest language code. This allows us to recognize as many terms as possible, though as a result the terms they are linked to may not all be understood by all speakers of those languages.

* Traditional and Simplified Chinese, with vocabulary from Mandarin, Cantonese, and other Chinese languages, all appear under the language code `zh`.
* Dialects of Arabic all appear under the language code `ar`.
* Serbian, Croatian, and Bosnian appear under the language code `sh`.
* Bahasa Indonesia and Bahasa Malaysia both appear under the language code `ms`.
* Norwegian Bokmål and Nynorsk both appear under the language code `no`.

## Core languages

There are 10 **core languages**, where we believe ConceptNet supports the language well, with a very large vocabulary, lots of assertions expressed within that language, and varied sources of knowledge. In these 10 languages, we provide all API features, including word vectors.

Code | Language | Autonym | Vocabulary size
---- | -------- | ------- | ---------------
[en](http://conceptnet.io/c/en) | English | English | 1803873
[fr](http://conceptnet.io/c/fr) | French | français | 3023144
[it](http://conceptnet.io/c/it) | Italian | italiano | 1078629
[de](http://conceptnet.io/c/de) | German | Deutsch | 825741
[es](http://conceptnet.io/c/es) | Spanish | español | 782760
[ru](http://conceptnet.io/c/ru) | Russian | русский | 680205
[pt](http://conceptnet.io/c/pt) | Portuguese | português | 473709
[ja](http://conceptnet.io/c/ja) | Japanese | 日本語 | 363663
[nl](http://conceptnet.io/c/nl) | Dutch | Nederlands | 267641
[zh](http://conceptnet.io/c/zh) | Chinese | 中文 | 242746

## Common languages

There are 68 more **common languages**, with vocabularies of at least 10,000 terms. We generate word vectors for these languages, but don't provide them through the API (that would be too many vectors to keep around in memory). Some terms in these languages may only be connected to the rest of the graph via languages in the core set.

To improve the coverage of data in ConceptNet, we aggressively combine varieties of languages.

About 90% of the population natively speaks one of these languages or the core languages. This list also includes some languages that are historical (such as Latin) or constructed (such as Esperanto).

Code | Language | Autonym | Vocabulary size
---- | -------- | ------- | ---------------
[af](http://conceptnet.io/c/af) | Afrikaans | Afrikaans | 19804
[ang](http://conceptnet.io/c/ang) | Old English | Ænglisc | 14898
[ar](http://conceptnet.io/c/ar) | Arabic | العربية | 134311
[ast](http://conceptnet.io/c/ast) | Asturian | asturianu | 52118
[az](http://conceptnet.io/c/az) | Azerbaijani | azərbaycan dili | 15465
[be](http://conceptnet.io/c/be) | Belarusian | беларуская | 20199
[bg](http://conceptnet.io/c/bg) | Bulgarian | български | 337071
[ca](http://conceptnet.io/c/ca) | Catalan | català | 123780
[cs](http://conceptnet.io/c/cs) | Czech | čeština | 129183
[cy](http://conceptnet.io/c/cy) | Welsh | Cymraeg | 18184
[da](http://conceptnet.io/c/da) | Danish | dansk | 67915
[el](http://conceptnet.io/c/el) | Greek | Ελληνικά | 71970
[eo](http://conceptnet.io/c/eo) | Esperanto | esperanto | 171527
[et](http://conceptnet.io/c/et) | Estonian | eesti | 29968
[eu](http://conceptnet.io/c/eu) | Basque | euskara | 52340
[fa](http://conceptnet.io/c/fa) | Persian | فارسی | 61883
[fi](http://conceptnet.io/c/fi) | Finnish | suomi | 381278
[fil](http://conceptnet.io/c/fil) | Filipino | Filipino | 17620
[fo](http://conceptnet.io/c/fo) | Faroese | føroyskt | 18081
[fro](http://conceptnet.io/c/fro) | Old French |   | 33797
[ga](http://conceptnet.io/c/ga) | Irish | Gaeilge | 42963
[gd](http://conceptnet.io/c/gd) | Scottish Gaelic | Gàidhlig | 27313
[gl](http://conceptnet.io/c/gl) | Galician | galego | 76598
[grc](http://conceptnet.io/c/grc) | Ancient Greek |   | 37717
[gv](http://conceptnet.io/c/gv) | Manx | Gaelg | 14404
[he](http://conceptnet.io/c/he) | Hebrew | עברית | 40906
[hi](http://conceptnet.io/c/hi) | Hindi | हिन्दी | 21163
[hsb](http://conceptnet.io/c/hsb) | Upper Sorbian | hornjoserbšćina | 52975
[hu](http://conceptnet.io/c/hu) | Hungarian | magyar | 81638
[hy](http://conceptnet.io/c/hy) | Armenian | հայերեն | 34969
[io](http://conceptnet.io/c/io) | Ido | Ido | 39078
[is](http://conceptnet.io/c/is) | Icelandic | íslenska | 55767
[ka](http://conceptnet.io/c/ka) | Georgian | ქართული | 41801
[kk](http://conceptnet.io/c/kk) | Kazakh | қазақ тілі | 20779
[ko](http://conceptnet.io/c/ko) | Korean | 한국어 | 47268
[ku](http://conceptnet.io/c/ku) | Kurdish | Kürtçe | 15680
[la](http://conceptnet.io/c/la) | Latin | Lingua latina | 1334135
[lt](http://conceptnet.io/c/lt) | Lithuanian | lietuvių | 30523
[lv](http://conceptnet.io/c/lv) | Latvian | latviešu | 48870
[mg](http://conceptnet.io/c/mg) | Malagasy | Malagasy | 53264
[mk](http://conceptnet.io/c/mk) | Macedonian | македонски | 33270
[ms](http://conceptnet.io/c/ms) | Malay | Bahasa Melayu | 124646
[mul](http://conceptnet.io/c/mul) | Multilingual |   | 20214
[no](http://conceptnet.io/c/no) | Norwegian | norsk bokmål | 125633
[non](http://conceptnet.io/c/non) | Old Norse |   | 7868
[nrf](http://conceptnet.io/c/nrf) | Norman French | Jèrriais / Guernésiais | 19687
[nv](http://conceptnet.io/c/nv) | Navajo | Diné bizaad | 12432
[oc](http://conceptnet.io/c/oc) | Occitan | occitan | 42122
[pl](http://conceptnet.io/c/pl) | Polish | polski | 191190
[ro](http://conceptnet.io/c/ro) | Romanian | română | 66260
[rup](http://conceptnet.io/c/rup) | Aromanian | armãneashti | 7212
[sa](http://conceptnet.io/c/sa) | Sanskrit | संस्कृत | 9584
[se](http://conceptnet.io/c/se) | Northern Sami | davvisámegiella | 134734
[sh](http://conceptnet.io/c/sh) | Croatian / Bosnian / Serbian | srpskohrvatski | 148819
[sk](http://conceptnet.io/c/sk) | Slovak | slovenčina | 29768
[sl](http://conceptnet.io/c/sl) | Slovenian | slovenščina | 160496
[sq](http://conceptnet.io/c/sq) | Albanian | shqip | 24692
[sv](http://conceptnet.io/c/sv) | Swedish | svenska | 268402
[sw](http://conceptnet.io/c/sw) | Swahili | Kiswahili | 12648
[ta](http://conceptnet.io/c/ta) | Tamil | தமிழ் | 11785
[te](http://conceptnet.io/c/te) | Telugu | తెలుగు | 26434
[th](http://conceptnet.io/c/th) | Thai | ไทย | 103096
[tr](http://conceptnet.io/c/tr) | Turkish | Türkçe | 65892
[uk](http://conceptnet.io/c/uk) | Ukrainian | українська | 46284
[ur](http://conceptnet.io/c/ur) | Urdu | اردو | 11832
[vi](http://conceptnet.io/c/vi) | Vietnamese | Tiếng Việt | 54774
[vo](http://conceptnet.io/c/vo) | Volapük | Volapük | 14678
[xcl](http://conceptnet.io/c/xcl) | Classical Armenian |    | 26356

## All languages

The vocabulary of ConceptNet supports a total of 303 languages. To be represented in ConceptNet, a language must have a written orthography, and we must be able to extract a vocabulary of at least 300 words from ConceptNet's data sources.

We exclude languages below this cutoff because their data is too likely to be unrepresentative, unhelpful, or erroneous. (One language, Yi, meets this cutoff at one stage of building, even though its vocabulary in the final ConceptNet graph is too small.)

This table shows all the supported languages, alphabetically by their language code:

Code | Language | Vocabulary size
---- | -------- | ---------------
[aa](http://conceptnet.io/c/aa) | Afar | 1451
[ab](http://conceptnet.io/c/ab) | Abkhazian | 744
[abe](http://conceptnet.io/c/abe) | Western Abenaki | 394
[adx](http://conceptnet.io/c/adx) | Amdo Tibetan | 1107
[ady](http://conceptnet.io/c/ady) | Adyghe | 7202
[ae](http://conceptnet.io/c/ae) | Avestan | 371
[af](http://conceptnet.io/c/af) | Afrikaans | 19804
[aii](http://conceptnet.io/c/aii) | Assyrian Neo-Aramaic | 720
[ain](http://conceptnet.io/c/ain) | Ainu | 744
[akk](http://conceptnet.io/c/akk) | Akkadian | 734
[akz](http://conceptnet.io/c/akz) | Alabama | 371
[alt](http://conceptnet.io/c/alt) | Southern Altai | 843
[am](http://conceptnet.io/c/am) | Amharic | 2396
[an](http://conceptnet.io/c/an) | Aragonese | 5173
[ang](http://conceptnet.io/c/ang) | Old English | 14898
[ar](http://conceptnet.io/c/ar) | Arabic | 134311
[arc](http://conceptnet.io/c/arc) | Aramaic | 3871
[arn](http://conceptnet.io/c/arn) | Mapuche | 2431
[ast](http://conceptnet.io/c/ast) | Asturian | 52118
[av](http://conceptnet.io/c/av) | Avar | 479
[axm](http://conceptnet.io/c/axm) | Middle Armenian | 596
[az](http://conceptnet.io/c/az) | Azerbaijani | 15465
[ba](http://conceptnet.io/c/ba) | Bashkir | 5793
[bal](http://conceptnet.io/c/bal) | Baluchi | 765
[be](http://conceptnet.io/c/be) | Belarusian | 20199
[bg](http://conceptnet.io/c/bg) | Bulgarian | 337071
[bi](http://conceptnet.io/c/bi) | Bislama | 257
[bm](http://conceptnet.io/c/bm) | Bambara | 5211
[bn](http://conceptnet.io/c/bn) | Bengali | 9907
[bo](http://conceptnet.io/c/bo) | Tibetan | 1620
[br](http://conceptnet.io/c/br) | Breton | 18069
[ca](http://conceptnet.io/c/ca) | Catalan | 123780
[ccc](http://conceptnet.io/c/ccc) | Chamicuro | 883
[ce](http://conceptnet.io/c/ce) | Chechen | 3372
[ceb](http://conceptnet.io/c/ceb) | Cebuano | 11346
[ch](http://conceptnet.io/c/ch) | Chamorro | 419
[chk](http://conceptnet.io/c/chk) | Chuukese | 1356
[chl](http://conceptnet.io/c/chl) | Cahuilla | 1021
[cho](http://conceptnet.io/c/cho) | Choctaw | 364
[chr](http://conceptnet.io/c/chr) | Cherokee | 2105
[cic](http://conceptnet.io/c/cic) | Chickasaw | 1451
[cim](http://conceptnet.io/c/cim) | Cimbrian | 738
[cjs](http://conceptnet.io/c/cjs) | Shor | 751
[co](http://conceptnet.io/c/co) | Corsican | 4936
[cop](http://conceptnet.io/c/cop) | Coptic | 383
[crh](http://conceptnet.io/c/crh) | Crimean Turkish | 5550
[cs](http://conceptnet.io/c/cs) | Czech | 129183
[csb](http://conceptnet.io/c/csb) | Kashubian | 1336
[cu](http://conceptnet.io/c/cu) | Church Slavic | 15262
[cv](http://conceptnet.io/c/cv) | Chuvash | 3818
[cy](http://conceptnet.io/c/cy) | Welsh | 18184
[da](http://conceptnet.io/c/da) | Danish | 67915
[dak](http://conceptnet.io/c/dak) | Dakota | 1067
[de](http://conceptnet.io/c/de) | German | 825741
[dje](http://conceptnet.io/c/dje) | Zarma | 727
[dlm](http://conceptnet.io/c/dlm) | Dalmatian | 1796
[dsb](http://conceptnet.io/c/dsb) | Lower Sorbian | 8526
[dua](http://conceptnet.io/c/dua) | Duala | 679
[dum](http://conceptnet.io/c/dum) | Middle Dutch | 2351
[dv](http://conceptnet.io/c/dv) | Divehi | 519
[ee](http://conceptnet.io/c/ee) | Ewe | 1207
[egl](http://conceptnet.io/c/egl) | Emilian | 849
[egx](http://conceptnet.io/c/egx) | Egyptian languages | 1047
[egy](http://conceptnet.io/c/egy) | Ancient Egyptian | 402
[el](http://conceptnet.io/c/el) | Greek | 71970
[en](http://conceptnet.io/c/en) | English | 1803873
[enm](http://conceptnet.io/c/enm) | Middle English | 13013
[eo](http://conceptnet.io/c/eo) | Esperanto | 171527
[es](http://conceptnet.io/c/es) | Spanish | 782760
[esu](http://conceptnet.io/c/esu) | Central Yupik | 553
[et](http://conceptnet.io/c/et) | Estonian | 29968
[eu](http://conceptnet.io/c/eu) | Basque | 52340
[fa](http://conceptnet.io/c/fa) | Persian | 61883
[ff](http://conceptnet.io/c/ff) | Fula | 315
[fi](http://conceptnet.io/c/fi) | Finnish | 381278
[fil](http://conceptnet.io/c/fil) | Filipino | 17620
[fj](http://conceptnet.io/c/fj) | Fijian | 463
[fo](http://conceptnet.io/c/fo) | Faroese | 18081
[fon](http://conceptnet.io/c/fon) | Fon | 1642
[fr](http://conceptnet.io/c/fr) | French | 3023144
[frk](http://conceptnet.io/c/frk) | Frankish | 620
[frm](http://conceptnet.io/c/frm) | Middle French | 10931
[fro](http://conceptnet.io/c/fro) | Old French | 33797
[frp](http://conceptnet.io/c/frp) | Franco-Provençal | 5568
[frr](http://conceptnet.io/c/frr) | Northern Frisian | 1085
[fur](http://conceptnet.io/c/fur) | Friulian | 5101
[fy](http://conceptnet.io/c/fy) | Western Frisian | 12009
[ga](http://conceptnet.io/c/ga) | Irish | 42963
[gag](http://conceptnet.io/c/gag) | Gagauz | 1118
[gd](http://conceptnet.io/c/gd) | Scottish Gaelic | 27313
[gl](http://conceptnet.io/c/gl) | Galician | 76598
[gmh](http://conceptnet.io/c/gmh) | Middle High German | 2368
[gml](http://conceptnet.io/c/gml) | Middle Low German | 2155
[gn](http://conceptnet.io/c/gn) | Guarani | 624
[goh](http://conceptnet.io/c/goh) | Old High German | 6385
[got](http://conceptnet.io/c/got) | Gothic | 3726
[grc](http://conceptnet.io/c/grc) | Ancient Greek | 37717
[gsw](http://conceptnet.io/c/gsw) | Swiss German | 1752
[gu](http://conceptnet.io/c/gu) | Gujarati | 3361
[gv](http://conceptnet.io/c/gv) | Manx | 14404
[ha](http://conceptnet.io/c/ha) | Hausa | 1164
[hak](http://conceptnet.io/c/hak) | Hakka | 788
[haw](http://conceptnet.io/c/haw) | Hawaiian | 3104
[hbo](http://conceptnet.io/c/hbo) | Ancient Hebrew | 5864
[he](http://conceptnet.io/c/he) | Hebrew | 40906
[hi](http://conceptnet.io/c/hi) | Hindi | 21163
[hil](http://conceptnet.io/c/hil) | Hiligaynon | 2914
[hit](http://conceptnet.io/c/hit) | Hittite | 379
[hke](http://conceptnet.io/c/hke) | Hunde | 492
[hsb](http://conceptnet.io/c/hsb) | Upper Sorbian | 52975
[ht](http://conceptnet.io/c/ht) | Haitian Creole | 3799
[hu](http://conceptnet.io/c/hu) | Hungarian | 81638
[hy](http://conceptnet.io/c/hy) | Armenian | 34969
[ia](http://conceptnet.io/c/ia) | Interlingua | 8632
[ie](http://conceptnet.io/c/ie) | Interlingue | 698
[ii](http://conceptnet.io/c/ii) | Yi | 105
[ilo](http://conceptnet.io/c/ilo) | Ilocano | 470
[io](http://conceptnet.io/c/io) | Ido | 39078
[is](http://conceptnet.io/c/is) | Icelandic | 55767
[ist](http://conceptnet.io/c/ist) | Istriot | 848
[it](http://conceptnet.io/c/it) | Italian | 1078629
[iu](http://conceptnet.io/c/iu) | Inuktitut | 3739
[ja](http://conceptnet.io/c/ja) | Japanese | 363663
[jbo](http://conceptnet.io/c/jbo) | Lojban | 2043
[jv](http://conceptnet.io/c/jv) | Javanese | 5287
[ka](http://conceptnet.io/c/ka) | Georgian | 41801
[kbd](http://conceptnet.io/c/kbd) | Kabardian | 1422
[khb](http://conceptnet.io/c/khb) | Tai Lü | 335
[ki](http://conceptnet.io/c/ki) | Kikuyu | 473
[kim](http://conceptnet.io/c/kim) | Tofa | 799
[kjh](http://conceptnet.io/c/kjh) | Khakas | 1009
[kk](http://conceptnet.io/c/kk) | Kazakh | 20779
[kl](http://conceptnet.io/c/kl) | Kalaallisut | 2127
[km](http://conceptnet.io/c/km) | Khmer | 5971
[kn](http://conceptnet.io/c/kn) | Kannada | 4278
[ko](http://conceptnet.io/c/ko) | Korean | 47268
[koy](http://conceptnet.io/c/koy) | Koyukon | 422
[krc](http://conceptnet.io/c/krc) | Karachay-Balkar | 1108
[krl](http://conceptnet.io/c/krl) | Karelian | 943
[ku](http://conceptnet.io/c/ku) | Kurdish | 15680
[kum](http://conceptnet.io/c/kum) | Kumyk | 1213
[kw](http://conceptnet.io/c/kw) | Cornish | 3707
[ky](http://conceptnet.io/c/ky) | Kyrgyz | 6349
[la](http://conceptnet.io/c/la) | Latin | 1334135
[lad](http://conceptnet.io/c/lad) | Ladino | 3108
[lb](http://conceptnet.io/c/lb) | Luxembourgish | 16743
[li](http://conceptnet.io/c/li) | Limburgish | 1627
[lij](http://conceptnet.io/c/lij) | Ligurian | 769
[liv](http://conceptnet.io/c/liv) | Livonian | 883
[lkt](http://conceptnet.io/c/lkt) | Lakota | 1443
[lld](http://conceptnet.io/c/lld) | Ladin | 9924
[lmo](http://conceptnet.io/c/lmo) | Lombard | 2332
[ln](http://conceptnet.io/c/ln) | Lingala | 8624
[lo](http://conceptnet.io/c/lo) | Lao | 3892
[lt](http://conceptnet.io/c/lt) | Lithuanian | 30523
[ltg](http://conceptnet.io/c/ltg) | Latgalian | 1428
[lv](http://conceptnet.io/c/lv) | Latvian | 48870
[lzz](http://conceptnet.io/c/lzz) | Laz | 376
[mch](http://conceptnet.io/c/mch) | Maquiritari | 791
[mdf](http://conceptnet.io/c/mdf) | Moksha | 3828
[mg](http://conceptnet.io/c/mg) | Malagasy | 53264
[mga](http://conceptnet.io/c/mga) | Middle Irish | 425
[mh](http://conceptnet.io/c/mh) | Marshallese | 377
[mi](http://conceptnet.io/c/mi) | Maori | 8786
[mk](http://conceptnet.io/c/mk) | Macedonian | 33270
[ml](http://conceptnet.io/c/ml) | Malayalam | 7748
[mn](http://conceptnet.io/c/mn) | Mongolian | 9821
[mr](http://conceptnet.io/c/mr) | Marathi | 6879
[ms](http://conceptnet.io/c/ms) | Malay | 124646
[mt](http://conceptnet.io/c/mt) | Maltese | 5921
[mul](http://conceptnet.io/c/mul) | Multilingual | 20214
[mwl](http://conceptnet.io/c/mwl) | Mirandese | 2593
[my](http://conceptnet.io/c/my) | Burmese | 5238
[myv](http://conceptnet.io/c/myv) | Erzya | 1443
[na](http://conceptnet.io/c/na) | Nauru | 538
[nah](http://conceptnet.io/c/nah) | Nahuatl languages | 2587
[nan](http://conceptnet.io/c/nan) | Min Nan Chinese | 3963
[nap](http://conceptnet.io/c/nap) | Neapolitan | 2406
[nci](http://conceptnet.io/c/nci) | Classical Nahuatl | 5619
[nds](http://conceptnet.io/c/nds) | Low German | 8668
[ne](http://conceptnet.io/c/ne) | Nepali | 6041
[nhn](http://conceptnet.io/c/nhn) | Central Nahuatl | 437
[nl](http://conceptnet.io/c/nl) | Dutch | 267641
[nmn](http://conceptnet.io/c/nmn) | !Xóõ | 594
[no](http://conceptnet.io/c/no) | Norwegian | 125633
[nog](http://conceptnet.io/c/nog) | Nogai | 1064
[non](http://conceptnet.io/c/non) | Old Norse | 7868
[nov](http://conceptnet.io/c/nov) | Novial | 1585
[nrf](http://conceptnet.io/c/nrf) | Jèrriais | 19687
[nv](http://conceptnet.io/c/nv) | Navajo | 12432
[oc](http://conceptnet.io/c/oc) | Occitan | 42122
[odt](http://conceptnet.io/c/odt) | Old Dutch | 838
[ofs](http://conceptnet.io/c/ofs) | Old Frisian | 1848
[oge](http://conceptnet.io/c/oge) | Old Georgian | 778
[oj](http://conceptnet.io/c/oj) | Ojibwa | 1388
[oma](http://conceptnet.io/c/oma) | Omaha-Ponca | 1502
[or](http://conceptnet.io/c/or) | Oriya | 538
[orv](http://conceptnet.io/c/orv) | Old Russian | 597
[os](http://conceptnet.io/c/os) | Ossetic | 9608
[osp](http://conceptnet.io/c/osp) | Old Spanish | 1186
[osx](http://conceptnet.io/c/osx) | Old Saxon | 4375
[ota](http://conceptnet.io/c/ota) | Ottoman Turkish | 1993
[pa](http://conceptnet.io/c/pa) | Punjabi | 4648
[pal](http://conceptnet.io/c/pal) | Pahlavi | 1235
[pap](http://conceptnet.io/c/pap) | Papiamento | 7222
[pcd](http://conceptnet.io/c/pcd) | Picard | 3146
[peo](http://conceptnet.io/c/peo) | Old Persian | 324
[pi](http://conceptnet.io/c/pi) | Pali | 2027
[pjt](http://conceptnet.io/c/pjt) | Pitjantjatjara | 479
[pl](http://conceptnet.io/c/pl) | Polish | 191190
[pms](http://conceptnet.io/c/pms) | Piedmontese | 3157
[ppl](http://conceptnet.io/c/ppl) | Pipil | 491
[prg](http://conceptnet.io/c/prg) | Prussian | 1298
[pro](http://conceptnet.io/c/pro) | Old Provençal | 11884
[ps](http://conceptnet.io/c/ps) | Pashto | 2314
[pt](http://conceptnet.io/c/pt) | Portuguese | 473709
[qu](http://conceptnet.io/c/qu) | Quechua | 7029
[qya](http://conceptnet.io/c/qya) | Quenya | 370
[raj](http://conceptnet.io/c/raj) | Rajasthani | 393
[rap](http://conceptnet.io/c/rap) | Rapa Nui | 661
[rm](http://conceptnet.io/c/rm) | Romansh | 9773
[ro](http://conceptnet.io/c/ro) | Romanian | 66260
[roa-opt](http://conceptnet.io/c/roa-opt) | Old Portuguese | 2959
[rom](http://conceptnet.io/c/rom) | Romany | 1370
[ru](http://conceptnet.io/c/ru) | Russian | 680205
[rue](http://conceptnet.io/c/rue) | Rusyn | 319
[rup](http://conceptnet.io/c/rup) | Aromanian | 7212
[rw](http://conceptnet.io/c/rw) | Kinyarwanda | 1016
[sa](http://conceptnet.io/c/sa) | Sanskrit | 9584
[sah](http://conceptnet.io/c/sah) | Sakha | 3551
[sc](http://conceptnet.io/c/sc) | Sardinian | 3617
[scn](http://conceptnet.io/c/scn) | Sicilian | 7215
[sco](http://conceptnet.io/c/sco) | Scots | 11789
[sd](http://conceptnet.io/c/sd) | Sindhi | 439
[se](http://conceptnet.io/c/se) | Northern Sami | 134734
[ses](http://conceptnet.io/c/ses) | Koyraboro Senni | 6451
[sga](http://conceptnet.io/c/sga) | Old Irish | 5976
[sh](http://conceptnet.io/c/sh) | Serbo-Croatian | 148819
[shh](http://conceptnet.io/c/shh) | Shoshoni | 366
[si](http://conceptnet.io/c/si) | Sinhala | 2877
[sk](http://conceptnet.io/c/sk) | Slovak | 29768
[sl](http://conceptnet.io/c/sl) | Slovenian | 160496
[sm](http://conceptnet.io/c/sm) | Samoan | 1378
[smn](http://conceptnet.io/c/smn) | Inari Sami | 632
[sms](http://conceptnet.io/c/sms) | Skolt Sami | 599
[so](http://conceptnet.io/c/so) | Somali | 1514
[sq](http://conceptnet.io/c/sq) | Albanian | 24692
[srn](http://conceptnet.io/c/srn) | Sranan Tongo | 2344
[st](http://conceptnet.io/c/st) | Sotho | 458
[stq](http://conceptnet.io/c/stq) | Saterland Frisian | 2402
[su](http://conceptnet.io/c/su) | Sundanese | 3044
[sux](http://conceptnet.io/c/sux) | Sumerian | 1012
[sv](http://conceptnet.io/c/sv) | Swedish | 268402
[sw](http://conceptnet.io/c/sw) | Swahili | 12648
[swb](http://conceptnet.io/c/swb) | Comorian | 1958
[syc](http://conceptnet.io/c/syc) | Classical Syriac | 5540
[szl](http://conceptnet.io/c/szl) | Silesian | 340
[ta](http://conceptnet.io/c/ta) | Tamil | 11785
[te](http://conceptnet.io/c/te) | Telugu | 26434
[tet](http://conceptnet.io/c/tet) | Tetum | 798
[tg](http://conceptnet.io/c/tg) | Tajik | 5683
[th](http://conceptnet.io/c/th) | Thai | 103096
[ti](http://conceptnet.io/c/ti) | Tigrinya | 653
[tk](http://conceptnet.io/c/tk) | Turkmen | 3061
[tpi](http://conceptnet.io/c/tpi) | Tok Pisin | 1761
[tpw](http://conceptnet.io/c/tpw) | Tupi | 573
[tr](http://conceptnet.io/c/tr) | Turkish | 65892
[tt](http://conceptnet.io/c/tt) | Tatar | 6440
[twf](http://conceptnet.io/c/twf) | Northern Tiwa | 941
[txb](http://conceptnet.io/c/txb) | Tokharian B | 391
[ty](http://conceptnet.io/c/ty) | Tahitian | 684
[tyv](http://conceptnet.io/c/tyv) | Tuvinian | 872
[udm](http://conceptnet.io/c/udm) | Udmurt | 489
[ug](http://conceptnet.io/c/ug) | Uyghur | 2089
[uga](http://conceptnet.io/c/uga) | Ugaritic | 712
[uk](http://conceptnet.io/c/uk) | Ukrainian | 46284
[ur](http://conceptnet.io/c/ur) | Urdu | 11832
[uz](http://conceptnet.io/c/uz) | Uzbek | 7519
[vec](http://conceptnet.io/c/vec) | Venetian | 10830
[vep](http://conceptnet.io/c/vep) | Veps | 3691
[vi](http://conceptnet.io/c/vi) | Vietnamese | 54774
[vo](http://conceptnet.io/c/vo) | Volapük | 14678
[vot](http://conceptnet.io/c/vot) | Votic | 970
[wa](http://conceptnet.io/c/wa) | Walloon | 4797
[wae](http://conceptnet.io/c/wae) | Walser | 879
[war](http://conceptnet.io/c/war) | Waray | 12607
[wau](http://conceptnet.io/c/wau) | Waurá | 380
[wo](http://conceptnet.io/c/wo) | Wolof | 2549
[wym](http://conceptnet.io/c/wym) | Wymysorys | 2621
[xcl](http://conceptnet.io/c/xcl) | Classical Armenian | 26356
[xh](http://conceptnet.io/c/xh) | Xhosa | 407
[xmf](http://conceptnet.io/c/xmf) | Mingrelian | 484
[xno](http://conceptnet.io/c/xno) | Anglo-Norman | 559
[xpr](http://conceptnet.io/c/xpr) | Parthian | 384
[xto](http://conceptnet.io/c/xto) | Tokharian A | 280
[xwo](http://conceptnet.io/c/xwo) | Oirat | 1408
[yi](http://conceptnet.io/c/yi) | Yiddish | 13591
[yo](http://conceptnet.io/c/yo) | Yoruba | 2672
[yua](http://conceptnet.io/c/yua) | Yucateco | 1546
[za](http://conceptnet.io/c/za) | Zhuang | 315
[zdj](http://conceptnet.io/c/zdj) | Ngazidja Comorian | 1908
[zh](http://conceptnet.io/c/zh) | Chinese | 242746
[zu](http://conceptnet.io/c/zu) | Zulu | 2217
[zza](http://conceptnet.io/c/zza) | Zaza | 1006
