# Lexicon: Moroccan Darija word choices

The skills read this before writing. `tools/script_tools.py lint` reads the **Avoid** tables and
flags those words in a script. It skips anything listed in the **Term** table.
Every word you swap in an edit should end up here, so the next draft needs fewer fixes.

**Table rules (for the lint):**
- Put alternatives in the first column, separated by `/`.
- Keep the first header cell exactly `Avoid` or `Term`.
- Add new rows anywhere in the right table.

## Spelling conventions
Stay consistent within and across scripts. This matters even more if an AI voice reads the script.

| Thing | Convention | Example |
|---|---|---|
| Present / habitual | كي + verb | كيدير، كنقولو، كيبان |
| Future | غادي / غا + verb | غادي نشوفو، غا يبان ليك |
| Negation | ما…ش attached | ماكاينش، ماعرفتش، مابقاش |
| This / these | هاد، هادي، هادو | هاد القصة، هادو بجوج |
| Possession | ديال, or the attached form | الدار ديالو / دارو |
| The /g/ sound | ڭ | ڭلس، ڭاع |
| Numbers | Digits for years and statistics. Round them for the ear. | 1956، قريب من 3 مليون |
| Foreign words | Only when strictly needed. Write them in Arabic letters as Moroccans say them. Add the Latin original in brackets once, only if it helps. | |

## Vocabulary priority
1. The everyday Darija word.
2. An MSA noun that Moroccans really use when they talk about the subject, for technical ideas (الاقتصاد، الحكومة، التضخم). Fusha *grammar* (function words, verb forms) is never OK.
3. French or English, only when there is no natural Darija or Arabic term, or when it is the known name of something.

## Fusha → Darija

| Avoid | Use instead | Note | Source |
|---|---|---|---|
| لماذا | علاش | fusha | seed |
| ماذا | شنو / آش | fusha | seed |
| متى | إمتى / فوقاش | fusha | seed |
| أين | فين | fusha | seed |
| الآن | دابا | fusha | seed |
| هذا / هذه | هاد / هادي | fusha | seed |
| هؤلاء | هادو | fusha | seed |
| ذلك / تلك | داك / ديك / هادشي | fusha | seed |
| الذي / التي / الذين | اللي | fusha | seed |
| ليس / ليست | ماشي | fusha | seed |
| لا يوجد | ماكاينش | fusha | seed |
| يوجد / توجد | كاين / كاينة | fusha | seed |
| سوف | غادي | fusha | seed |
| لأن | حيت | fusha | seed |
| عندما | ملي | fusha | seed |
| إذا | إلا | fusha | seed |
| لكي | باش | fusha | seed |
| فقط | غير | fusha | seed |
| أيضا | حتى / تا | fusha | seed |
| جدا | بزاف | fusha | seed |
| كثيرا | بزاف | fusha | seed |
| قليلا | شوية | fusha | seed |
| شيء | حاجة / شي حاجة | fusha | seed |
| لا شيء | والو | fusha | seed |
| كل شيء | كلشي | fusha | seed |
| يريد / تريد / أريد / نريد | بغا / باغي / بغيت / بغينا | fusha | seed |
| يستطيع / تستطيع / أستطيع / نستطيع | يقدر / تقدر / نقدر | fusha | seed |
| يجب | خاص | fusha | seed |
| ثم | من بعد / عاد | fusha | seed |
| بعد ذلك | من بعد | fusha | seed |
| نحن | حنا | fusha | seed |
| أنت / أنتم | نتا / نتي / نتوما | fusha | seed |
| لديه / لديها / لديهم | عندو / عندها / عندهم | fusha | seed |
| جيد | مزيان | fusha | seed |
| بسرعة | دغيا / بالزربة | fusha | seed |
| هكذا | هكا | fusha | seed |
| هناك | تما (place) / كاين (there is) | fusha; pick by meaning | seed |
| لقد | drop it | fusha | seed |
| حيث | فين / حيت | fusha; pick by meaning | seed |
| مثل | بحال | fusha (مثلا is fine) | seed |
| أو | ولا | fusha | seed |
| يرى | كيشوف | fusha | seed |
| يتحدث / يتكلم | كيهضر | fusha | seed |
| امرأة | مرا | fusha | seed |
| النقود | الفلوس | fusha | seed |
| أعطى | عطا | fusha | seed |
| أخذ / يأخذ | خدا / كياخد | fusha | seed |
| جاء / يأتي | جا / كيجي | fusha | seed |
| ينظر | كيشوف | fusha | seed |
| انتهى | سالا / تسالا | fusha | seed |
| يتذكر | كيتفكر | fusha | seed |
| يجلس | كيڭلس | fusha | seed |
| بالإضافة إلى ذلك | وزيد على هادشي / وماشي غير هادشي | fusha | seed |
| على سبيل المثال | مثلا | fusha | seed |
| بشكل كبير | بزاف | fusha | seed |
| من ناحية أخرى | ومن جهة خرى | fusha | seed |
| بالتالي / وبالتالي | داكشي علاش / يعني | fusha connector | seed |
| من خلال | ب / عن طريق | fusha connector | seed |
| يعتبر / تعتبر / يُعتبر | كيتحسب / كيعتابر | fusha | seed |
| حيث أن / حيث إن | حيت | fusha connector | seed |

## Clichés and AI tells

| Avoid | Use instead | Note | Source |
|---|---|---|---|
| في عالم اليوم / في عصرنا الحالي | cut it and start with the fact | cliché | seed |
| لا يخفى على أحد | cut it | cliché | seed |
| عزيزي المشاهد | cut it, or address the viewer naturally | cliché | seed |
| دعونا / لنرى | يالاه نشوفو | fusha cliché | seed |
| منذ فجر التاريخ | cut it and give the real date | cliché | seed |
| رحلة مثيرة / رحلة شيقة | cut it | cliché | seed |
| مرحبا بكم | no greeting before the hook | intro | seed |

## Other dialects → Moroccan

| Avoid | Use instead | Note | Source |
|---|---|---|---|
| ليش | علاش | Gulf / Levantine (Egyptian ليه isn't listed: in Darija ليه = "to him") | seed |
| إزاي / شلون / كيفاه | كيفاش | Egyptian / Gulf / Algerian | seed |
| دلوقتي / هلق / هلأ | دابا | Egyptian / Levantine | seed |
| عايز / عاوز / بدي / أبغى | باغي / بغيت | Egyptian / Levantine / Gulf | seed |
| كده / هيك | هكا | Egyptian / Levantine | seed |
| أوي / كتير / وايد / برشا | بزاف | Egyptian / Levantine / Gulf / Tunisian | seed |
| بتاع / نتاع | ديال | Egyptian / Algerian | seed |
| مش | ماشي | Egyptian / Levantine | seed |
| شو | شنو / آش | Levantine | seed |
| منيح | مزيان | Levantine | seed |
| بصح | ولكن | Algerian | seed |
| برك | غير | Algerian | seed |
| وقتاش | إمتى / فوقاش | Algerian | seed |

## Accepted terms
MSA or foreign words that are fine in your scripts. The lint never flags these.

| Term | Why it's OK | Source |
|---|---|---|
| الاقتصاد | Moroccans use it in speech | seed |
| الحكومة | Moroccans use it in speech | seed |
| التضخم | technical term, no Darija equivalent | seed |
| الاستعمار | Moroccans use it in speech | seed |
| البرلمان | Moroccans use it in speech | seed |

## Your expressions
Phrases, words and turns that sound like *you*. The writer uses them naturally, but never as a tic.

| Expression | Meaning / when to use | Source |
|---|---|---|
