# 25. 11. 2021

Dokončení aplikace pro účely předmětu VIA. Aplikace je propojená se 2 externími službami, rozpoznává text a umí vyhledávat v textu mezi účtenkami. Pokud dojde k vypršení nastavené záruky, účtenka z červená, zároveň je ve vyhledávání nejvýše, uživatel ji může odstranit, nebo archivovat.

# 21. 11. 2021

Aplikaci jsem nasadil na Heroku (místo Vercelu), protože Heroku mění údaje k přístupu k databázi a způsobovalo to problémy. Dále jsem řešil problém při buildu aplikace, který byl způsoben alpha verzí LoadingButton komponenty z Material UI knihovny verze 5.

# 20. 11. 2021

Napojení na Google Optical Character Recognition. Rozpoznávání textu z vyfocených účtenek a ukládání těchto fotek pomocí Cloudinary API. Editace a ukládání účtenek byla dokončena (kromě kontroly, zda fotka splňuje velikost a formát a mazání účtenek a fotek).

# 17. 11. 2021

Vytvoření API účtenek (zatím bez fotek) a první propojení formuláře na front-endu s API endpointem.

# 15. 11. 2021

Vytvoření OpenAPI specifikace a databázového schématu.

# 12-14. 11. 2021

Začal jsem s vývojem aplikace. Rozhodl jsem se vyzkoušet framework postavený nad Reactem, Next.js, jelikož jsem ho chtěl vyzkoušet již delší dobu, především kvůli tomu, že přináší jednoduše použitelný Server Side Rendering do Reactu a tím pádem ruší hlavní nevýhody vývoje aplikací jako Single Page Application.

Protože je Next.js vyvíjen společností Vercel, která nabízí i nasazení pro tyto aplikace (přímo optimalizované), navíc zdarma SSL, tak jsem se rozhodl využít přímo to. Bohužel nenabízí zase databázi, tak tu jsem si vytvořil na Heroku (Heroku PostgreSQL).