# Latex-MM
```markdown
# Babel အသုံးပြုသူလမ်းညွှန်

**ဗားရှင်း 25.16 2025/11/23**

**Javier Bezos** (လက်ရှိထိန်းသိမ်းသူ)  
**Johannes L. Braams** (မူလရေးသားသူ)

**Localization and internationalization**  
Unicode · TeX · LuaTeX · pdfTeX · XeTeX

---

## ၁။ အခြေခံအသုံးပြုသူအင်တာဖေ့စ်

ဤစာရွက်စာတမ်းသည် babel package ဖြင့် **LuaTeX**, **pdfTeX** နှင့် **XeTeX** တို့တွင် အပြည်ပြည်ဆိုင်ရာသုံးနိုင်စေခြင်း (internationalization) နှင့် ဘာသာပြန်ပြင်ဆင်ခြင်း (localization) ကို အဓိကထား၍ ရှင်းပြထားပါသည်။ e-Plain နှင့် pdf-Plain TeX ဖြင့် အသုံးပြုနည်း မှတ်ချက်များလည်း ပါဝင်ပါသည်။

အခြေခံအင်္ဂါရပ်များကိုသာ လေ့လာလိုပါက ပထမအခွဲကဏ္ဍများ (၁.၁ - ၁.၆) သည် ဘာသာစကားတစ်ခုကို ဖွင့်နည်း (loading) ကို ဖော်ပြပြီး ၎င်းသည် များသောအားဖြင့် လိုအပ်ချက်အားလုံး ဖြစ်ပါသည်။

နမူနာဖိုင်များကို GitHub တွင် ကြည့်နိုင်ပါသည်။

(အသေးစိတ်ပြောင်းလဲမှုများအတွက် babel site သို့ သွားပါ။)

### ၁.၁ ဘာသာစကားတစ်ခုတည်းသုံး စာရွက်စာတမ်းများ: classical နည်းလမ်း

များသောအားဖြင့် ဘာသာစကားတစ်ခုသာ လိုအပ်ပြီး **package** ကို optional argument အဖြစ် ထိုဘာသာစကားကို ပေးကာ ခေါ်ရုံဖြင့် လုံလောက်ပါသည်။ ဖောင့်နှင့် input encoding များကိုလည်း သတ်မှတ်လိုပေမည်။

ထိုဘာသာစကားကို global option အဖြစ် သတ်မှတ်ခြင်းဖြင့် အခြား packages များမှ သိရှိအသုံးပြုနိုင်သည်။ (ဥပမာ - `\documentclass[french]{article}`)

အခြေခံ tag lookup ကို အသုံးချထားသောကြောင့် `fr-Latn-FR` ကဲ့သို့ tag ကို `french` အဖြစ် မြေပုံဆွဲပေးပါသည်။

**ဥပမာ (pdfTeX):**
```latex
\documentclass{article}
\usepackage[T1]{fontenc}
\usepackage[french]{babel}
\begin{document}
Plus ça change, plus c'est la même chose!
\end{document}
```

**ဥပမာ (LuaTeX/XeTeX) - ရုရှား:**
```latex
\documentclass[russian]{article}
\usepackage{babel}
\babelfont{rm}{DejaVuSerif}
\begin{document}
(ရုရှားစာသား...)
\end{document}
```

(မှတ်ချက်များနှင့် သတိပေးချက်များ ပါဝင်သည်။ ဥပမာ - preamble တွင် language selectors များ၊ shorthands များ အသက်မဝင်သေး။ Hyperref တွင် ဘာသာစကား ကိုယ်တိုင်သတ်မှတ်ပေးရန်။)

ပြဿနာဖြေရှင်းချက်များ: Invalid UTF-8 byte, Unknown language, No hyphenation patterns, Loading language style directly.

### ၁.၂ ဘာသာစကားတစ်ခုတည်းသုံး စာရွက်စာတမ်းများ: modern နည်းလမ်း

classical နည်းလမ်း (`.ldf` ဖိုင်) ဖြင့် မသင့်လျော်ပါက modern နည်းလမ်း (ဖွဲ့စည်းပုံသစ်) ကို အလိုအလျောက် သို့မဟုတ် `provide=*` option ဖြင့် အသုံးပြုနိုင်သည်။

**ဥပမာ (ဂျော်ဂျီယံ):**
```latex
\documentclass{book}
\usepackage[georgian, provide=*]{babel}
\babelfont{rm}[Renderer=Harfbuzz]{DejaVuSans}
\begin{document}
\tableofcontents
\chapter{...}
...
\end{document}
```

သို့မဟုတ် global option ဖြင့်:
```latex
\documentclass[georgian]{book}
\usepackage[provide=*]{babel}
...
```

တရုတ်စာသားအတွက်:
```latex
\usepackage[chinese]{babel}
\babelfont{rm}{FandolSong}
```

`intraspace` option ဖြင့် စာလုံးကြားအကွာအဝေးကိုလည်း ပြင်ဆင်နိုင်သည်။

### ၁.၃ အဓိကဘာသာစကားတစ်ခု အသုံးများသော စာရွက်စာတမ်းများ: lazy loading

အခြားဘာသာစကားအနည်းငယ် (စကားလုံး၊ အီဒီယံ၊ ဝါကျတို) ပါဝင်သော စာရွက်စာတမ်းများအတွက်၊ ထိုဘာသာစကားများကို preamble တွင် အတိအလင်းကြေညာရန် မလိုအပ်ပါ။ အဆိုပါဘာသာစကားကို ပထမဆုံးရွေးချယ်သည့်အခါ အခြေခံသတ်မှတ်ချက်များကို အလိုအလျောက် ဖွင့်ပေးသည် (lazy loading)။

ဥပမာ:
```latex
\documentclass[english]{article}
\usepackage{babel}
\babelfont[russian]{rm}{FreeSerif}
\begin{document}
English. \foreignlanguage{russian}{Русский} \foreignlanguage{spanish}{Español}.
\end{document}
```

### ၁.၄ ဘာသာစကားမျိုးစုံသုံး စာရွက်စာတမ်းများ: classical နည်းလမ်း

ဘာသာစကားစာရင်းကို package သို့မဟုတ် class option အဖြစ်ပေးပါ။ နောက်ဆုံးဘာသာစကားသည် အဓိကဘာသာစကား (ပုံမှန် activated) ဖြစ်သည်။

**ဥပမာ (pdfTeX):**
```latex
\documentclass{article}
\usepackage[T1]{fontenc}
\usepackage[english, french]{babel}
\begin{document}
Plus ça change... \selectlanguage{english}
And an English paragraph...
\end{document}
```

**LuaTeX/XeTeX နမူနာ (ဒိန်းမတ်/ဗီယက်နမ်):**
```latex
\documentclass{article}
\usepackage[vietnamese, danish]{babel}
\begin{document}
Danish: \prefacename, \alsoname, \today.
\selectlanguage{vietnamese}
Vietnamese: \prefacename, \alsoname, \today.
\end{document}
```

### ၁.၅ ဘာသာစကားမျိုးစုံသုံး စာရွက်စာတမ်းများ: modern နည်းလမ်း

lazy loading မလုံလောက်လျှင် class/package options တွင် ဘာသာစကားများ အတိအလင်း ကြေညာနိုင်သည်။ classical နှင့် modern နည်းကို ပေါင်းစပ်ရန် `provide=*`, `provide+=*`, `provide*=*` options များရှိသည်။

**ဥပမာ (ထိုင်း/ဒတ်ခ်ျ/ဂျာမန်):**
```latex
\usepackage[dutch, ngerman, thai]{babel}
\babelfont{rm}{Norasi}
```
ထိုင်းကို modern နည်းဖြင့်၊ ဒတ်ခ်ျနှင့် ဂျာမန်ကို classical နည်းဖြင့် ဖွင့်သည်။

### ၁.၆ classical mode တွင် label ဖြင့် ထောက်ပံ့ထားသော ဘာသာစကားများ

(စာရင်းကို အောက်တွင် ဘာသာပြန်ထားပါသည်၊ အချို့အမည်များကို မူရင်းအတိုင်း ထားပါသည်)

| ဘာသာစကား | မှတ်ချက် |
|------------|----------|
| afrikaans | |
| albanian | |
| amharic | ethiop ကိုခေါ်သည် |
| arabic | arabi ကိုခေါ်သည် |
| azerbaijani | |
| basque | |
| ... | (စာရင်းအပြည့်အစုံအတွက် မူရင်းကိုကြည့်ပါ) |

### ၁.၇ modern mode တွင် babel မှ ထောက်ပံ့ထားသော ဘာသာစကားများ

`ini` ဖိုင်များဖြင့် ထောက်ပံ့ထားသော ဘာသာစကားများစာရင်း (ဘာသာပြန်ထားသည်)။ အမည်များသည် Unicode CLDR ကိုအခြေခံသည်။

| ဘာသာစကား | BCP 47 tag |
|------------|------------|
| abkhazian | (ab) |
| afar | (aa) |
| ... | (စာရင်းအပြည့်အစုံအတွက် မူရင်းကိုကြည့်ပါ) |

### ၁.၈ Unicode engines များတွင် ဖောင့်များ

#### `\babelfont` command
```latex
\babelfont[language-list]{font-family}[font-options]{font-name}
```
`\babelfont` သည် **fontspec** ကို အခြေခံ၍ ဘာသာစကားအလိုက် ဖောင့်များကို အလွယ်တကူ သတ်မှတ်ပေးသည်။ `rm`, `sf`, `tt` သို့မဟုတ် အသစ်သတ်မှတ်သော family များအတွက် သုံးနိုင်သည်။ ဘာသာစကား သို့မဟုတ် script (`*devanagari`) ဖြင့် ကန့်သတ်နိုင်သည်။

ပုံမှန်အားဖြင့် **LuaTeX** တွင် အက္ခရာစဉ်များအတွက် Node renderer၊ ရှုပ်ထွေးသော script များအတွက် HarfBuzz renderer ကို အသုံးပြုသည်။

**ဥပမာ:**
```latex
\babelfont{rm}{NewComputerModern10}
\babelfont[hebrew]{rm}{FreeSerif}
\babelfont[*cyrillic, *greek]{rm}{NewComputerModern10}
```
(မှတ်ချက်များ: `Script` နှင့် `Language` ကို သီးသန့်သတ်မှတ်ရန် မလိုအပ်ပါ။)

#### ပြဿနာဖြေရှင်းချက်
`Package fontspec Info: Language <lang> not explicitly supported...` သည် အမှားမဟုတ်ပါ။ လျစ်လျူရှုနိုင်ပါသည်။

### ၁.၉ အခြေခံဘာသာစကားရွေးချယ်သူများ

#### `\selectlanguage{language}`
ဘာသာစကားတစ်ခုသို့ ပြောင်းရန် (blocks of texts အတွက်)။ environment အဖြစ်လည်း သုံးနိုင်သည်။
```latex
\selectlanguage{german}
```
သတိပေးချက်များ - group အတွင်းသုံးပါက local ပြောင်းလဲမှုများ ရှိနိုင်သည်။ `\foreignlanguage` ကို ပိုမိုအသုံးပြုသင့်သည်။

`\babeladjust{select.write = mode}` ဖြင့် aux ဖိုင်ရေးသားမှုကို ထိန်းချုပ်နိုင်သည်။

#### `\foreignlanguage[options]{language}{text}`
စာပိုဒ်အတွင်း တိုတောင်းသော အပိုင်းများအတွက်။ ခေါင်းစဉ်များ၊ ရက်စွဲများ မပြောင်းပါ (optional argument ဖြင့် ပြောင်းနိုင်သည်)။ aux ဖိုင်သို့ မရေးသားပါ။
```latex
\foreignlanguage[date]{polish}{\today}
```

### ၁.၁၀ အရန်ဘာသာစကားရွေးချယ်သူများ

#### `otherlanguage` environment
`\selectlanguage` နှင့်တူသော်လည်း `\begin`/`\end` ဝန်းကျင် space များကို လျစ်လျူရှုသည်။ bidi option နှင့်ဆိုလျှင် `foreignlanguage` က `\leavevmode` ထုတ်ပေးပြီး `otherlanguage*` က မထုတ်ပါ။

#### `otherlanguage*` environment
`foreignlanguage` ၏ environment ပုံစံ။ space များ လျစ်လျူရှုမထားပါ။

### ၁.၁၁ Plain TeX အတွက်
e-Plain နှင့် pdf-Plain တွင် `\input` ဖြင့် ဘာသာစကား style များကို ဖွင့်ပြီး `\begindocument` (babel က သတ်မှတ်ပေးသည်) ကို သုံးပါ။

---

## ၂။ ဘာသာစကားဖွင့်ခြင်းနှင့် ရွေးချယ်ခြင်းဆိုင်ရာ အသေးစိတ်

### ၂.၁ ကိရိယာအနည်းငယ်

#### `\babeltags`
ဘာသာစကားများအတွက် အတိုကောက်အမည်များ သတ်မှတ်ပေးသည်။
```latex
\babeltags{de = german}
\textde{Ger. text}
\begin{de} ... \end{de}
```
(သတိပေးချက်: `\text...` အမည်များနှင့် ရောထွေးနိုင်သည်။)

#### `\babelensure`
ပေးထားသော ဘာသာစကားအတွက် ခေါင်းစဉ်များကို အလိုအလျောက် language selector ဖြင့် wrap လုပ်ပေးသည်။
```latex
\babelensure{polish}
\babelensure[include=Today]{spanish}
```

#### `\AfterBabelLanguage`
ဘာသာစကားဖိုင် (ldf) ပြီးဆုံးချိန်တွင် code ကို run လုပ်ရန်။
```latex
\AfterBabelLanguage{french}{...}
```

### ၂.၂ ဘာသာစကားအချက်အလက်များ ရယူခြင်း

#### `\localename`, `\mainlocalename`, `\languagename`
`\localename` သည် လက်ရှိ locale အမည် (အကြံပြုချက်)။ `\mainlocalename` သည် အဓိကဘာသာစကား။ `\languagename` (အတွင်းပိုင်းသုံး၊ အသုံးပြုသူအတွက် မထောက်ခံ)။

#### `\localeinfo`
ini ဖိုင်မှ အချက်အလက်များကို ထုတ်ယူရန် (fully expandable)။
```latex
\localeinfo{name.english}
\localeinfo{tag.bcp47}
\localeinfo{script.name}
...
```
`\localeinfo*` က အမှားမပြဘဲ empty string ပြန်ပေးသည်။

#### `\getlocaleproperty*`
ini ဖိုင်မှ မည်သည့် property ကိုမဆို ရယူရန်။
```latex
\getlocaleproperty\hechap{hebrew}{captions/chapter}
```
(ကီးမရှိလျှင် `\relax` ဖြစ်ပြီး starred version က error မပြ)

#### `\localeid`
locale တစ်ခုချင်းစီအတွက် သီးသန့်နံပါတ်။

### ၂.၃ Package options
- `KeepShorthandsActive` : preamble တွင်လည်း shorthands များ အသက်ဝင်စေသည်။
- `headfoot=language` : header/footer တွင် ဘာသာစကား သတ်မှတ်ရန်။
- `noconfigs` : config files များ မဖွင့်ရန်။
- `config=file` : သတ်မှတ်ထားသော config ဖိုင်ကို ဖွင့်ရန်။
- `silent` : log တွင် warning/info မပြရန်။
- `hyphenmap=off|first|select|other|other*` : case mapping အတွက် သတ်မှတ်ချက်။
- `bidi=default|basic|basic-r|bidi-l|bidi-r` : bidi algorithm ရွေးချယ်ရန်။
- `layout=...` : bidi document တွင် layout element များ ပြုပြင်ရန်။
- `provide=*|options` : language options အတွက် `\babelprovide` နှင့် တူညီသော အစားထိုး။
- `main=language` : အဓိကဘာသာစကား အတင်းသတ်မှတ်ရန်။

### ၂.၄ `base` option
babel သည် အခြေခံ macros များ (selectors များ) ကို ဖွင့်ပြီး `\AfterBabelLanguage` ကို သတ်မှတ်၍ ထွက်သွားသည်။ lazy loading နှင့် လက်ရှိမကိုက်ညီပါ။

### ၂.၅ `\provide` နှင့် `\babelprovide` ini ဖိုင်များ

`\babelprovide[options]{language-name}` ဖြင့် locale တစ်ခုကို သတ်မှတ်နိုင်သည်။ ini ဖိုင်က import လုပ်ခြင်းဖြင့် captions, dates, hyphenation rules များ အလိုအလျောက် ရရှိသည်။

အရေးကြီး options:
- `import=locale-tag` : ini ဖိုင်မှ data အပြည့်အစုံ import လုပ်ရန် (သို့မဟုတ် တိကျသော tag သတ်မှတ်ရန်)။
- `main` : အဓိကဘာသာစကား ဖြစ်လာစေရန်။
- `script=name` : fontspec အတွက် script အမည် သတ်မှတ်ရန်။
- `language=name` : fontspec အတွက် language အမည် သတ်မှတ်ရန်။
- `alph=counter`, `Alph=counter` : `\alph`, `\Alph` ကို ပြန်သတ်မှတ်ရန်။
- `casing=rules` : case mapping စည်းမျဉ်းများ (ဥပမာ German eszett)။
- `hyphenrules=lang-list` : hyphenation rules သတ်မှတ်ရန်။ အထူးတန်ဖိုး `+` (patterns အသစ်ခွဲဝေရန်), `unhyphenated` (hyphenation လုံးဝမရှိ)။
- `justification=unhyphenated|kashida|elongated|padding` : line breaking algorithm များ။
- `intraspace=base shrink stretch` : interword space (SE Asian/CJK အတွက်)။
- `intrapenalty=penalty` : interword penalty။
- `onchar=ids fonts|...` : character တွေ့ရှိမှုအလိုက် locale၊ font switching (Unicode အတွက်)။
- `transforms=transform-list` : (LuaTeX only) transforms များ။
- `interchar=interchar-list` : (XeTeX only) interchar rules များ။
- `maparabic` : `\arabic` ကို native digits ထုတ်ရန်။
- `mapdot=text` : dots in counters များကို ပြောင်းလဲရန်။

**ဥပမာ:**
```latex
\babelprovide[import, main]{polytonicgreek}
\babelprovide[hyphenrules=spanish]{english}
\babelprovide[numbers/digits.native=abcdefghij]{english}
\babelprovide[import, date.gregorian/date.long={|d| (|MMMM|) |y|}]{english}
```
(ပိုမိုသိရှိရန် section ကိုကြည့်ပါ)

### ၂.၆ BCP 47 tags ပေါ်အခြေခံသော ရွေးချယ်ခြင်း

`\babeladjust{autoload.bcp47=on}` ဖြင့် BCP 47 tag များဖြင့် ဘာသာစကားကို အလိုအလျောက် ဖွင့်နိုင်သည်။ Tag ကို အဆင့်ဆင့် (fr-Latn-FR → fr-Latn → fr-FR → fr) ဖြင့် ရှာဖွေသည်။

```latex
\babeladjust{autoload.bcp47=on}
\selectlanguage{de-AT}
```

`\babeladjust{bcp47.toname=on}` ဖြင့် ldf loaded ဘာသာစကားများအတွက် tag ကို selector အဖြစ် သုံးနိုင်သည်။

---

## ၃။ ဘာသာစကားတစ်ခုကို ပြုပြင်ခြင်း၊ စိတ်ကြိုက်ပြင်ဆင်ခြင်း

### ၃.၁ Captions
```latex
\setlocalecaption{language}{caption-name}{string}
```
ဥပမာ:
```latex
\setlocalecaption{english}{contents}{Table of Contents}
```

(ini ဖိုင်မှ data ဖြင့် `\babelprovide` တွင် key-value များဖြင့်လည်း ပြောင်းနိုင်သည်။)

### ၃.၂ Modifiers
`\usepackage[latin.lowermonth, spanish.notilde.lcroman, danish]{babel}` ကဲ့သို့ dot prefix ဖြင့် modifiers များ သတ်မှတ်နိုင်သည်။

`modifiers` option ဖြင့်လည်း သီးခြားသတ်မှတ်နိုင်သည်။

### ၃.၃ Language attributes
`\languageattribute{language}{attribute}` ဖြင့် preamble တွင် attribute များ သတ်မှတ်နိုင်သည်။ (ဥပမာ `\languageattribute{german}{austrian}`)

### ၃.၄ Casing
```latex
\BabelUppercaseMapping{locale}{codepoint}{output}
\BabelLowercaseMapping{locale}{codepoint}{output}
\BabelTitlecaseMapping{locale}{codepoint}{output}
```
locale အမည်ဖြင့် case mapping သတ်မှတ်ရန်။

### ၃.၅ ini ဖိုင်တန်ဖိုးများ ပြုပြင်ခြင်း/ထည့်သွင်းခြင်း

`\babelprovide[key=value, ...]{language}` ဖြင့် ini data များကို အစားထိုး/ထည့်သွင်းနိုင်သည်။ key များတွင် `captions/...`, `date.gregorian/...`, `typography/prehyphenchar`, `counters/...`, `numbers/digits.native` စသည်တို့ပါဝင်သည်။

### ၃.၆ Hooks

#### `\AddBabelHook[language]{name}{event}{code}`
ဘာသာစကားတစ်ခုအတွက် code ကို event တစ်ခုတွင် ထည့်သွင်းရန်။
Events: `adddialect`, `patterns`, `hyphenation`, `defaultcommands`, `encodedcommands`, `stopcommands`, `write`, `beforeextras`, `afterextras`, `stringprocess`, `initiateactive`, `afterreset`, `begindocument`, `foreign` စသည်တို့ ရှိသည်။

**ဥပမာ (afterextras hook):**
```latex
\AddBabelHook{noshort}{afterextras}{\languageshorthands{none}}
```

Generic LaTeX hooks: `babel/language-name/event-name` ပုံစံဖြင့်လည်း AddToHook ကို သုံးနိုင်သည်။

### ၃.၇ အရန်ဖိုင်များ စီမံခန့်ခွဲခြင်း

`\BabelContentsFiles` ကို `\renewcommand` ဖြင့် toc, lof, lot ကဲ့သို့ အမျိုးအစားများ ထည့်နိုင်သည်။

### ၃.၈ Selector ပေါ်အခြေခံသော code

`\IfBabelSelectorTF{selectors}{true}{false}` ဖြင့် လက်ရှိ selector (select, other, foreign, other*) ပေါ်မူတည်၍ branch ခွဲနိုင်သည်။

### ၃.၉ Presets

`\AddToHook{babel/presets}{settings}` hook ကို locale files များ မဖွင့်မီတွင် အသုံးပြုနိုင်သည်။ `\PassOptionsToLocale{options}{locale}` ဖြင့် locale တစ်ခုသို့ options များ ပေးပို့နိုင်သည်။

---

## ၄။ ဘာသာစကားတစ်ခု ဖန်တီးခြင်း

`ini` ဖိုင်မရှိလျှင် `\babelprovide[options]{language}` ဖြင့် ဘာသာစကားအသစ် သတ်မှတ်နိုင်သည်။
```latex
\usepackage[danish]{babel}
\babelprovide{arhinish}
\setlocalecaption{arhinish}{chapter}{Chapitula}
\setlocalecaption{arhinish}{refname}{Refirenke}
\babelhyphenmins{arhinish}{2}{2}
```

`import=locale-tag` ဖြင့် ini ဖိုင်မှ data များ import လုပ်နိုင်သည်။

`hyphenrules=lang-list` တွင် `+` ဖြင့် patterns အသစ်ခွဲဝေနိုင်သည်။

---

## ၅။ Locale အင်္ဂါရပ်များ

### ၅.၁ Hyphenation နှင့် line breaking ၁: Commands

#### `\babelhyphenation[langs]{exceptions}`
preamble တွင် hyphenation exceptions များထည့်ရန် (language-specific)။
```latex
\babelhyphenation{Wal-hal-la Dar-bhan-ga}
```

#### `\babelpatterns[langs]{patterns}`
(LuaTeX only) လက်ရှိ patterns များကို အစားထိုး/ထည့်ရန်။

#### `\babelhyphenmins[langs]{left}{right}`
ဘာသာစကားအတွက် `\lefthyphenmin`, `\righthyphenmin` သတ်မှတ်ရန်။ starred version က ချက်ချင်းအသုံးချသည်။
```latex
\babelhyphenmins{3}{4}
```

#### `\babelhyphen{type}` နှင့် `\babelhyphen*{type}`
- `soft`, `hard`, `repeat`, `nobreak`, `empty`, `text`
- starred version က hyphenation points များကို ပိတ်ပင်သည်။
- `\babelhyphen*{hard}` က `-` ကဲ့သို့ပင်။

#### `\begin{hyphenrules}{lang}...\end{hyphenrules}`
hyphenation rules ကိုသာ ပြောင်းရန် (deprecated; `\foreignlanguage` သို့မဟုတ် `otherlanguage*` ကို အသုံးပြုပါ။)

### ၅.၂ Hyphenation နှင့် line breaking ၂: Provide options

- `justification=unhyphenated` : space များကိုသာ ဆွဲဆန့်ခွင့်ပြုသည် (Malayalam ကဲ့သို့)။
- `justification=padding` : Tibetan အတွက်။
- `intraspace=base shrink stretch` : အခြေခံ space (em 단위)။
- `intrapenalty=penalty` : space များအတွက် penalty။

### ၅.၃ Shorthands ၁: Commands

#### `\shorthandoff{chars}`, `\shorthandon{chars}`, `\shorthandoff*{chars}`
shorthand များကို ယာယီပိတ်/ဖွင့်ရန်။ `*` ပါက catcode ကို မူလအတိုင်းပြန်ထား။

#### `\useshorthands{char}` နှင့် `\useshorthands*{char}`
user shorthands အသက်သွင်းရန်။ `*` က အမြဲ active ဖြစ်စေသည်။

#### `\defineshorthand[langs]{shorthand}{code}`
shorthand သတ်မှတ်ရန်။ languages optional ဖြင့် language/system shorthands များ ပြင်ဆင်နိုင်သည်။ (ပုံမှန်အားဖြင့် user shorthand အသစ်)

**ဥပမာ (ပေါင်းစည်းထားသော shorthand system):**
```latex
\useshorthands*{"}
\defineshorthand{"*}{ \babelhyphen{soft} }
\defineshorthand{"-}{ \babelhyphen{hard} }
\defineshorthand*[polish, portuguese]{"-}{ \babelhyphen{repeat} }
```

#### `\languageshorthands{language}`
language level ၏ shorthands များကို ဖွင့်ရန် (ဥပမာ အင်္ဂလိပ်တွင် ဂျာမန် shorthands သုံးရန်)။

#### `\babelshorthand{shorthand}`
shorthand တစ်ခုကို မည်သည့်အခြေအနေမဆို ခေါ်သုံးရန် (safe mode)။

#### `\ifbabelshorthand{char}{true}{false}`
shorthand ဖြစ်မဖြစ် စစ်ဆေးရန်။

### ၅.၄ Shorthands ၂: Package options

- `activeacute` / `activegrave` : `'` or ``` ` ``` ကို shorthand အဖြစ်သတ်မှတ်ရန်။
- `shorthands=char list|off` : သတ်မှတ်ထားသော shorthands များကိုသာ ဖွင့်ရန် (သို့) အားလုံးပိတ်ရန်။

### ၅.၅ ဂဏန်းများနှင့် ကောင်တာများ

`ini` ဖိုင်တွင် `digits.native` ရှိပါက `\langdigits` (string) နှင့် `\langcounter` (counter) macros များ ရရှိသည်။ `maparabic` option ဖြင့် `\arabic` ကို native digits သို့ပြောင်းသည်။

**ဥပမာ:**
```latex
\babelprovide[import, maparabic]{telugu}
\babelfont{rm}{Gautami}
\selectlanguage{telugu}
\telugudigits{1234}
\telugucounter{section}
```

**Non-positional numerical systems** (`\localenumeral`, `\localecounter`):
CSS predefined styles (abjad, alphabetic, ancient greek, etc.) ကို ထောက်ပံ့သည်။
```latex
\localenumeral{abjad}{15}
\localecounter{lower}{section}
```

`mapdot=text` ဖြင့် dot အစား အခြားသင်္ကေတဖြင့် အစားထိုးနိုင်သည် (ဥပမာ Arabic တွင် dot အစား ဟိုက်ဖင်)။

### ၅.၆ ရက်စွဲများ

```latex
\localedate[calendar=..., variant=..., convert]{year}{month}{day}
```
ပြက္ခဒိန်များ: gregorian, islamic, persian, hebrew, coptic, ethiopic, buddhist, chinese, etc. `convert` option ဖြင့် ပြောင်းပေးသည်။

`\babelcalendar[date]{calendar}{year-macro}{month-macro}{day-macro}` ဖြင့် လက်ရှိရက်စွဲကို ပြောင်းယူနိုင်သည်။

**ဥပမာ:**
```latex
\babelprovide[import, calendar=islamic-civil]{arabic}
\localedate[calendar=gregorian]{2024}{10}{5}
```

### ၅.၇ Transforms (LuaTeX အတွက်သာ)

Text processing ကို node အဆင့်တွင် ဘာသာစကားအလိုက် လုပ်ဆောင်ပေးသည်။

**ကြိုတင်သတ်မှတ်ထားသော transforms များ:**
- `digits.native` : native digits သို့ပြောင်း
- `arabic.transliteration.dad` : Yannis Haralambous ၏ စနစ်
- `arabic.kashida.plain`, `kashida.simple` : kashida justification
- `chinese.input.nospaces` : input spaces များကို လျစ်လျူရှု
- `chinese.spacing.basic` : spacing စည်းမျဉ်းများ
- `croatian.digraphs.ligatures` : ligatures (Dž, Lj, Nj)
- `hyphen.repeat` (for Croatian, Czech, Polish, etc.)
- `oneletter.nobreak` (Czech, Polish, Slovak)
- `dutch.diaeresis.hyphen` ၊ `finnish.prehyphen.nobreak`
- `french.punctuation.space`
- `german.longs.unifraktur` : long s
- `greek.diaeresis.hyphen`, `greek.transliteration.omega`, `greek.sigma.final`
- `hebrew.transliteration.cj`, `hebrew.justification.interletter`

**User-defined transforms:**
```latex
\babelprehyphenation{lang}{pattern}{replacement}
\babelposthyphenation{lang}{pattern}{replacement}{replacements...}
```
replacement တွင် `string`, `no=`, `pre=`, `post=`, `remove`, `insert`, `penalty` စသည်ဖြင့် သုံးနိုင်သည်။

`label=...` နှင့် `fonts=...` options ဖြင့် ထိန်းချုပ်နိုင်သည်။ `\enablelocaletransform{label}`, `\disablelocaletransform{label}`

### ၅.၈ XeTeX interchar အတွက် ထောက်ပံ့မှု

```latex
\babelcharclass{locale}{name}{char-list}
\babelinterchar[options]{locale}{class1}{class2}{code}
```
ဥပမာ:
```latex
\babelcharclass{english}{foo}{.,;:!?}
\babelinterchar{english}{foo}{default}{...}
```
`interchar=...` key ဖြင့် provide တွင် activate လုပ်နိုင်သည်။

### ၅.၉ Scripts

Scripts များကို language များနှင့်သာ တွဲ၍ ရွေးချယ်သင့်သည်။ Babel သည် `\textlatin` (ယခု deprecated) ကို ထောက်ပံ့ခဲ့သော်လည်း encoding ပြဿနာများရှိသည်။

`\ensureascii{text}` ဖြင့် LICR-savvy encoding ကိုသေချာအောင်လုပ်နိုင်သည်။

### ၅.၁၀ Bidirectional နှင့် right-to-left text

#### Options `bidi=default|basic|basic-r|bidi-l|bidi-r`
- `default` : bidi mechanism activated, manual markup needed (pdfTeX)
- `basic` (LuaTeX) : implicit L/R detection
- `basic-r` (LuaTeX) : simple R-to-L
- `bidi-r` / `bidi-l` (XeTeX) : bidi package ကိုသုံး

**ဥပမာ (LuaTeX basic):**
```latex
\usepackage[arabic, bidi=basic]{babel}
\babelprovide[onchar=ids fonts]{arabic}
\babelfont{rm}{Crimson}
\babelfont[*arabic]{rm}{FreeSerif}
```
`onchar=ids fonts` ဖြင့် Arabic letter တွေ့လျှင် font auto-switch ဖြစ်သည်။

#### `layout=...` options
- `sectioning`, `counters`, `lists`, `contents`, `footnotes`, `captions`, `columns`, `tabular`, `graphics`, `extras`, `pars`, `nopars`
ဥပမာ LuaTeX အတွက်:
```latex
\usepackage[bidi=basic, layout=counters tabular]{babel}
```
XeTeX အတွက်:
```latex
\usepackage[bidi=bidi, layout=counters.tabular]{babel}
```

**`\babelsub{lr-text}`**: L mode သို့အတင်းထည့်သွင်းရန် (weak characters အတွက်)။

**`\BabelPatchSection{section-name}`**: section heading များကို bidi အတွက်ပြင်ရန်။

**`\BabelFootnote{cmd}{local-lang}{before}{after}`**: ဘာသာစကားအလိုက် footnote macro သတ်မှတ်ရန်။

### ၅.၁၁ LuaTeX တွင် Unicode character properties

```latex
\babelcharproperty[range]{char-code}{property}{value}
```
Properties: `direction` (bc), `mirror` (bmg), `linebreak` (lb), `locale` (onchar အတွက်)။

### ၅.၁၂ Babel features များ ညှိခြင်း

`\babeladjust{key=value,...}`:
- `autoload.bcp47`, `bidi.math`, `layout.tabular`, `bcp47.toname`, `linebreak.sea`, `layout.lists`, `bidi.mirroring`, `linebreak.cjk`, `bidi.text`, `justify.arabic`
- `select.encoding=off` (pdfTeX lazy loading တွင်)
- `prehyphenation.disable`, `interchar.disable` စသည့်...

---

## ၆။ အခြား packages များနှင့် ဆက်စပ်မှု

### ၆.၁ လိုက်ဖက်ညီမှု
- **polyglossia**: babel နှင့် လုံးဝမကိုက်ညီပါ။
- **tikz/pgf**: `\usetikzlibrary{babel}` သုံးပါ။
- **cleveref**: spanish, greek တွင် error တက်နိုင်သည်။
- **natbib**: babel မတိုင်မီ load လုပ်ပါ။
- **bidi** (XeTeX): incompatibilities များရှိနိုင်သည်။

### ၆.၂ ဆက်စပ် packages များ
- `babelbib`, `bibhitex`, `bicaption`, `csquotes`, `hyphenat`, `microtype`, `mkpattern`, `siunitx`, `substitutefont`, `tracklang`, `translator`, `ucharclasses`, `zhspacing`

### ၆.၃ Indexing
Multilingual indexing အတွက် `upmendex` သို့မဟုတ် `xindex` ကို အကြံပြုသည်။

---

## ၇။ စမ်းသပ်ဆဲနှင့် သုတေသနဆိုင်ရာ code

(Experimental features အကြောင်း)

---

## ၈။ `language.dat` ဖြင့် hyphenation rules ဖွင့်ခြင်း

`language.dat` ဖိုင်ပုံစံအကြောင်း (အကြမ်းဖျင်း)

---

## ၉။ Babel core နှင့် language definition files ကြား interface

Language definition files (`.ldf`) များသည် သတ်မှတ်ထားသော စည်းမျဉ်းများကို လိုက်နာရမည်။

### ၉.၂ အခြေခံ macros များ
- `\addlanguage`, `\adddialect`
- `\<lang>hyphenmins` : `\lefthyphenmin`, `\righthyphenmin` သတ်မှတ်ရန်။
- `\captions<lang>` : ခေါင်းစဉ်စာသားများ သတ်မှတ်ရန်။
- `\date<lang>` : `\today` သတ်မှတ်ရန်။
- `\extras<lang>` : language-specific code အတွက် (activated)။
- `\noextras<lang>` : deactivation code။
- `\bbl@declare@ttribute`
- `\main@language` : `\selectlanguage` အစား postpone လုပ်ရန်။
- `\ProvidesLanguage`, `\LdfInit`, `\ldf@quit`, `\ldf@finish`

### ၉.၃ Skeleton
```latex
\ProvidesLanguage{<language>}[...]
\LdfInit{<language>}{<captions>}
...
\providehyphenmins{<language>}{\tw@\thr@@}
\StartBabelCommands{<language>}{captions}
\SetString{chaptername}{...}
...
\StartBabelCommands{<language>}{date}
\SetString{monthname1}{...}
...
\EndBabelCommands
\addto\extras<language>{...}
\addto\noextras<language>{...}
\ldf@finish{<language>}
```

### ၉.၄ Active characters support
- `\initiate@active@char`
- `\bbl@activate`, `\bbl@deactivate`
- `\declare@shorthand`
- `\bbl@add@special`
- `\@safe@activestrue/false`

### ၉.၅ Macro သိမ်းဆည်းခြင်း
- `\babel@save{csname}`
- `\babel@savevariable{variable}`
- `\originalTeX` (restores)

### ၉.၆ Macro များတိုးချဲ့ခြင်း
`\addto{csname}{code}` (global/local ကိစ္စ သတိပြုပါ)

### ၉.၇ ဘာသာစကားအများအတွက် ဘုံ macros များ
- `\bbl@allowhyphens`, `\allowhyphens`
- `\set@low@box`
- `\save@sf@q`
- `\bbl@frenchspacing`, `\bbl@nonfrenchspacing`

### ၉.၈ Encoding-dependent strings

`\StartBabelCommands[lang-list]{category}[selector]` မှ `\EndBabelCommands` အတွင်း `\SetString{macro}{string}` သုံး၍ string များကို encoding အလိုက် သတ်မှတ်နိုင်သည်။

**ဥပမာ:**
```latex
\StartBabelCommands{spanish}{captions}[unicode, charset=utf8]
\SetString{chaptername}{Capítulo}
...
\EndBabelCommands
```

`\SetStringLoop` ဖြင့် လများ/နေ့များကို အစဉ်လိုက်သတ်မှတ်နိုင်သည်။

`\SetHyphenMap{...}` ဖြင့် hyphenation case mapping သတ်မှတ်ရန်။ `\BabelLower`, `\BabelLowerMM`, `\BabelLowerMO` တို့ကို အသုံးပြုနိုင်သည်။

---

## ၁၀။ အသိအမှတ်ပြုလွှာ

(ပါဝင်ကူညီသူများစာရင်း)

---

## ကိုးကားချက်များ

[1] Huda Smitshuijzen Abfares, *Arabic Typography*, Saqi, 2001.  
[2] Johannes Braams, et al. *TUGboat* 10 (1989) #3.  
... (စာရင်းအပြည့်အစုံအတွက် မူရင်းကိုကြည့်ပါ)

---
```
