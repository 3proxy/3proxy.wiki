`log C:\failsafeproxy\3proxy\error.txt`
`auth iponly`

`#		/Begin Child Filter...`
`#		Child	Filter Notes:`
`# English only, for now.  (Need to bablefish other languages.) Tested a week, but will takes months to test.`
`#This porn filter only work because it is mild, letting most through, while being effective at blocking--porn only (not language,shopping, gambling, ads--been done.).`
`#This is because all word matches are absolute blockers--on entire page.`
`#Ideally, should scan first x lines of any page, and three strikes would trigger a block. `

`#Important: For compatibility, you probably should use only child safe searchs, too.  (Else, one adult site in a "search engine result list" will fail display of all results.)`

`plugin PCREPlugin.dll pcre_plugin`

`#		Misc. RegEx Rules and Idiosyncrasies:`
`#"Shakespeare's Sonnets" is same as "Shakespeare's.Sonnets"`
`# /s doesn't work.           But, white spaces work fine and same as dot.`
`# Parentheses within Parentheses, doesn't work. ex. ((x|y)|z).*w`
`#html markups seem to be messing up filters.  Menu items, that are hyperlinks, that should trip triggers, often pass.  Perhaps, because <> are regex characters.  Ex. http://straight.theater.moviemonster.com/dispatcher/movieDetail?movieId=21767&locale=en&subAffID=se_yahoo3&pitch=on`
`#A simple, logical match like, registered(.[^/.])*trademark , doesn't work & will crash 3proxy. Trying to match "regist.*trade" in sentence, but not split by period.  Works in Editpad.`
`# Basics for regex beginners: | is or and .* is wildcard. `

`#below list blocks urls containing these words in the url.  (Uses very little cpu.) (We must use "deny" only.)`
`pcre cliheader deny "adult|age.verif|amateurs|anal|babe|barely.legal|BDSM|big.dick|big.tits|blowjob|bondage|centerfold|clit|cock|cumshot|cunnilingus|cunt|cybersex|ejaculation|erect.penis|erotic|explicit|felching|fellatio|fetish|free.preview|fuck|hardcore|horny|instant.access|lesbian.photos|lesbo|masturbat|mature|moviemonster|naked|nude|obscene|orgasm|orgy|penis|phreak|pic.preview|porn|pussy|quality.pict|quality.videos|sex|slut|softcore|stud|thumbz|upskirt|urinating|whore|xxx"`

`#below list blocks all content on page containing words. Very touchy. Not recommended.`
`#pcre srvdata deny "18/+.*join now|model.*18.*/.|porn.*adult|porn.*fuck|porn.*gallery|porn.*porn.*porn|porn.*pics|porn.*tour|porn.*video|xxx.*movie|XXX*.gallery|xxx.*free sample|xxx.*pic|xxx.*video"`
`#below list blocks further content after matching the these words.    `

`###Standard Shield. Pretty well tested below.  (Good effectiveness. Uses,  good amount of cpu.)`
`#pcre_rewrite clidata,srvdata deny "(18/+.*join now|adult dvd|adult novel|ass photo| ass pic|\<title\>.*Porn.*\<title|adult friend finder|adult movie.*xxx|warning.*adult content|Adult Movies.*vagina|adult personal|Adult pic.*vagina|adult.*gallery|adultfriendfinder|age.verif|amateur.*porn|anal movie|anal pic|ass.photo|ass.pic|babez|bareback.*sex.*pic|barely legal|BDSM|big penis|big tits|titty|big.dick|bitch.*fuck|blow.job|bondage.*fetish|boob.*gallery|butt p|carpet munchers|clit .*cock |content\=\"adult\"|cumshot|cunnilingus|cunt|ejaculating|erect.*penis.*photo|erection photo|erotic.*amateur|erotica.p|erotica.stor|felching|fellatio|fetish photo|fetish.movie|fetish.pic|fisting|free porn|porn.* Galler|fuck.*free.*tour|fuck.*fuck|fuck.*porn|gay pic|gay video|gay.photo|hairy vagina|hand.job.*cock|hard cock|hardcore.*horny|hardcore.*video.*adult|hardcore.pic|hardcore.*mov|horny .*dick|horny .*porn|horny chick|horny.*dick|horny.*porn|horny.babe|humping|instant access|jerking off|juggs|lesb.*pic*|lesbian.photo|lesbo|lick .*pussy|masturbat.*fuck|masturbat.*photo|masturbat.*pic|masturbating.*pic|models are 18|models over 18|models under 18|models are at least*18|naked.chick|NAKED.*babe|Naked Celebri|nude babe|nude girls*nude|nude photo|nude pic|nude.*hardcore|nude.*nude.*nude.*nude.*nude|nude.art|nude.model|nudes|online dating.*meet.*singles|oral sex.*sex|phreak|pic.preview|porn site|porn.*adult|porn.*amateur|porn.*bondage|porn.*erotica|porn.*fuck|porn.*gallery|porn.*gangbang|porn.*masturbat|porn.*pic post|porn.*porn.*porn|porn.*tour|pornsite|pussy.*lick|porn.*preview|pussy.*porn|pussy.*pussy.*pussy|pussy.*urinating|pussy.lick|quality.videos|sex advice|sex.*join now|sex photo|sex pic|sex position|sex tips|sex toy|sex.*orgy|sex.mov|sexual positions|shemale|shaved pic|shaved pussy|shaved vagina|slut.*tour|sluts|straight movies|thumbz|title.*porn|tiny tits|twat|upskirt|warning.*explicit content|wet pussy.*pic|wet vagina|xxx .*ass|xxx.*movie|xxx.*bitch|XXX*.gallery|xxx.*free sample|xxx.*pic|xxx.*video).*" "BlockedParentalContent" `

`###Lighter shield.  Experimental below:  (Fairly good effectiveness, slightly less cpu than above list.)`
`#pcre_rewrite clidata,srvdata deny "(18/+.*join now|adult dvd|adult novel| ass p|title.*Porn.*title|warning.*adult content|adult movie|adult p|adult.*gallery|adultfriendfinder|age.verif|amateur.*porn|anal movie| anal p|babez|barely legal|BDSM|big penis|big tits|titty|big.dick|bitch.*fuck|blow.job|boob.*gallery|butt p|carpet muncher| clit .*cock |content.*adult|cumshot|cunnilingus|cunt|ejaculating|erect.*penis|erection photo|erotic.*amateur|erotica.p|erotica.stor|felching|fellatio|fetish.p|fetish.movie|fisting|free porn|porn.* Galler|fuck.*free.*tour|fuck.*fuck|fuck.*porn|gay pic|gay video|gay.photo|hairy vagina|hand.job.*cock|hard cock|hardcore.*horny|hardcore.*video|hardcore.pic|hardcore.*mov|horny .*porn|horny chick|horny.*porn|horny.babe|humping|instant access|jerking off|juggs|lesb.*photo|lesb.*p|lesbo|lick .*pussy|masturbat.*fuck|masturbat.*p|members entrance|models are at least*18|naked.chick|NAKED.*babe|Naked Celebri|nude babe|nude girls|nude p|nude.*hardcore|nude.*nude.*nude.*nude.*nude|nude.art|nude.model|nudes|online dating.*meet.*singles|oral sex.*sex|phreak|pic.preview|porn site|pornsites|porn.*adult|porn.*amateur|porn.*bondage|porn.*erotica|porn.*fuck|porn.*gallery|porn.*gangbang|porn.*masturbat|porn.*pic post|porn.*porn.*porn|porn.*tour|pornsite|pussy.lick|porn.*preview|pussy.*porn|pussy.*pussy.*pussy|pussy.*urinating|pussy.lick|quality.videos|sex advice|sex.*join now| sex p|sex.*orgy|sex t|sex.mov|sexual positions|shemale|shaved pic|shaved pussy|shaved vagina|slut.*tour|sluts|straight movies|thumbz|title.*porn|tiny tits|twat|upskirt|warning.*explicit content|wet pussy|wet vagina|xxx .* ass|xxx.*movie|xxx.*bitch|XXX*.gallery|xxx.*free sample|xxx.*pic|xxx.*video).*" "BlockedParentalContent" `

`###mini shield.  (Light on cpu,  but lesser effectiveness--with many false triggers.)`
`#"deny" is needed for a true porn page block, where "dunno" often only masks.  Dunno is good for testing.`
`pcre_rewrite clidata,srvdata deny "(18/+.*join now|models are at least*18|adult novel|adult dvd| age verif|18.*enter here|warning.*adult content|adult movies|adult pic|adult videos|adult.*gallery| anal | ass p|amateur.p|babez|barely legal|BDSM|big tits| titty | titties |big.dick|bitch.*fuck|blow.job|carpet muncher| clit .*cock |content.*adult|cumshot| boob.*photo| erotica|ejaculating|erect.penis|erection photo|felching|fellatio|fetish p|free gallery|free tour|hand.job|hard cock|hardcore.p|hardcore.m|nudes|Naked Celebri| porn.* sex | pussy|sex.*orgy| sex p| sex t| sex .* sex .* sex .* sex  .* sex |sex.mov|shaved p| tits | titty |twat|warning.*explicit content| xxx ).*" "BlockedParentalContent" `

`#		Possible suggested blocks:`
`#pornstar|adult video|adult movie|(hardcore|softcore|porn|nude|orgy|pornstar).*adult.(movie|video|DVD)`
`#bikini pic|lingerie|how to.*suicide|bomb making|drug making|online dating.*meet.*singles|porn.adult*movie|porn.*adult.video|porn.*adult.video|gambling|shaved pic|lesbian models|mature sex|sex tape| teen sex |gangbang sex|sex cam|cam sex|`

`#     /End Child Filter`


`allow *`
`parent 1000 http 127.0.0.1 5400`




`proxy -p7003`

