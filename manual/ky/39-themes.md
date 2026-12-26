# Темалар

Тема бүт тутумдун түстөрүн жана фонун бир заматта коёт. Omarchy жыйырма үч кооз тема менен келет. Аларды Omarchy менюсундагы (`Super + Space`) _Көрүнүш > Тема > Тандоо_ бөлүмүнөн тандасаңыз болот, же `Super + Ctrl + T` менен түз эле тема тандагычка өтсөңүз болот.

Ар бир тема иш столун, терминалды, Neovim'ди, Иш-аракеттер мониторун (btop), браузериңизди (Chrome, Chromium, Edge же Brave) жана бүт Omarchy кабыгын жасалгалайт: жогорку панелди, менюну, билдирмелерди, үн катуулугу менен жарыктыктын калкып чыкма терезелерин жана кулпу экранын. Obsidian үчүн Omarchy темасын тиркеменин ичиндеги _Appearance > Themes_ бөлүмүнөн өзүңүз тандашыңыз керек.

Ар бир теманын өз фон сүрөттөрү бар, алардын арасынан `Super + Ctrl + W` менен тандай аласыз. Өзүңүздүкүн кошуу үчүн [фондор](40-backgrounds.md) бөлүмүн караңыз.

Дагы көп теманы [кошумча темалар барагынан](https://omarchy.org/themes/) таба аласыз, атүгүл [өз темаңызды жасай аласыз](43-making-your-own-theme.md).

### Чычкандын курсорлору

Топтомдорду учурдагы түстөрүңүздө алдын ала көрүү үчүн _Көрүнүш > Курсорлор > Тандоо_ ачыңыз. Демейки **Kite** топтомунда бүктөлгөн көрсөткүч жана айланган шакек бар. **Arcade** тепкичтүү чектерди жана пикселдүү кум саатты Arcade белгилери менен айкалыштырат. Экөө тең тема алмаштырганда түстөрүңүзгө ылайыкташат. Стандарттык курсорго кайтуу үчүн **Adwaita** тандаңыз.

Өзүңүз пакеттен же `~/.local/share/icons` ичине орноткон курсор темалары ошол эле тандагычта өз алдын ала көрүнүшү менен чыгат. Алар өз түстөрүн сактайт.

Ошондой эле `omarchy cursors list`, `omarchy cursors current` жана `omarchy cursors set Kite` иштетсеңиз болот. Git репозиторийинен топтомду _Көрүнүш > Курсорлор > Орнотуу_ аркылуу же `omarchy cursors install <git-url>` менен орнотуңуз. Бирөөнү алып салуу үчүн _Көрүнүш > Курсорлор > Алып салуу_ же `omarchy cursors remove <name>` колдонуңуз. Активдүү топтомду алып салсаңыз, Kite кайтып келет.

Иш тактадагы көрсөткүч дароо өзгөрөт. Эгер кайсы бир терезе мурунку көрсөткүчтү көрсөтө берсе, тиркемени жаап, иштеткичтен кайра ачыңыз. Qt, Electron, XWayland жана Flatpak тиркемелери ишке киргенде жүктөгөн курсорун сактап калышы мүмкүн. Мурунтан ачык турган терминал мурунку тандоону өзүнөн иштетилген программаларга өткөрүп бериши мүмкүн.

### Тиркемелердин белгилери

Тиркеме иштеткичтеги жана доктогу белгилер темаңыздын түстөрү менен тартылат, ошондуктан тема алмашканда алар да кошо өзгөрөт. Алар белгилер топтомунан алынат, аны темадан өзүнчө _Көрүнүш > Белгилер > Тандоо_ бөлүмүнөн, ар бир топтомдун алдын ала көрүнүшүн карап, теманы тандагандай эле тандайсыз:

- _Papercraft_ демейки топтом: орнотулуп келген нерселердин баары бир стилде тартылган. Chrome, HEY же YouTube сыяктуу логотиби менен таанылган тиркемелер ошол формасын сактап, теманын түстөрүн алат.
- _Arcade_ ошол эле тиркемелерди эски оюн консолундагыдай 8-биттик пиксель арт кылып тартат.
- _Original_ ар бир тиркемени жасоочусу берген белгиси менен көрсөтөт.

#### Белгилер топтомун орнотуу жана жасоо

Башка бирөө жасаган белгилер топтомун _Көрүнүш > Белгилер > Орнотуу_ аркылуу (же `omarchy icons install <git url>` менен) орнотуп, кайра _Көрүнүш > Белгилер > Алып салуу_ бөлүмүнөн алып салсаңыз болот. _Көрүнүш > Белгилер > Жаңыртуу_ орнотулган топтомдордун эң акыркы версиясын жүктөп алат.

Өзүңүздүн топтомуңузду жасоо үчүн белгилериңизди `~/.config/omarchy/icons/<name>/` папкасына салыңыз: ар бир тиркемеге бир файл, аты тиркеменин `.desktop` файлындагы (анын ишке киргизгич жазуусундагы) `Icon=` сабына ылайык болсун:

- `.svg` менен аяктаган файл ошол бойдон көрсөтүлөт.
- `.svg.tpl` менен аяктаган файл теманын түстөрү менен тартылат: түс турушу керек болгон жерге `{{ icon_main }}`, `{{ icon_mark }}`, `{{ icon_paper }}`, `{{ icon_body }}`, `{{ icon_edge }}`, `{{ icon_ink }}`, `{{ icon_shadow }}`, `{{ icon_red }}` же `{{ icon_orange }}` деп жазыңыз.
- Топтомуңуз тандагычта көрүнүшү үчүн `preview.png` кошуңуз. Ал жок болсо, Omarchy алдын ала көрүнүштү белгилериңизден өзү тартып чыгат.

`/usr/share/omarchy/icons/papercraft/` ичиндеги демейки топтом баштоо үчүн жакшы үлгү. Демейки топтомдун бир эле белгисин алмаштыруу үчүн өз вариантыңызды `~/.config/omarchy/icons/papercraft/` ичине салыңыз.

### Жүктөлүү жана кирүү

Компьютер күйгөндө дисктин сырсөзүн сураган экран жана кирүү экраны да темага ылайыкташат. Теманы алмаштырган сайын алар анын фон, текст, акцент жана кызыл түстөрүн алышат, ошондуктан өзүнчө кулпуну ачуу дизайнын тандоонун кереги жок. Apple Silicon Mac'терде дисктин сырсөзүн сураган экран тема кандай болбосун Omarchy'нин демейки көрүнүшүн сактайт.

![Ар бири Omarchy логотиби жана сырсөз талаасы менен ошол теманын түстөрүндөгү үч темадагы дисктин сырсөзү экраны](images/themes-login.webp)

### Темалар

 ![tokyo-night](../themes/tokyo-night/preview.png)
_Tokyo Night_

 ![catppuccin](../themes/catppuccin/preview.png)
_Catppuccin_

 ![lumon](../themes/lumon/preview.png)
_Lumon_

 ![ethereal](../themes/ethereal/preview.png)
_Ethereal_

 ![everforest](../themes/everforest/preview.png)
_Everforest_

 ![gruvbox](../themes/gruvbox/preview.png)
_Gruvbox_

 ![miasma](../themes/miasma/preview.png)
_Miasma_

 ![hackerman](../themes/hackerman/preview.png)
_Hackerman_

 ![jade-horse](../themes/jade-horse/preview.png)
_Jade Horse_

 ![kanagawa](../themes/kanagawa/preview.png)
_Kanagawa_

 ![nord](../themes/nord/preview.png)
_Nord_

 ![matte-black](../themes/matte-black/preview.png)
_Matte Black_

 ![vantablack](../themes/vantablack/preview.png)
_Vantablack_

 ![ristretto](../themes/ristretto/preview.png)
_Ristretto_

 ![afterglow](../themes/afterglow/preview.png)
_Afterglow_

 ![flexoki-light](../themes/flexoki-light/preview.png)
_Flexoki Light_

 ![rose-pine](../themes/rose-pine/preview.png)
_Rose Pine_

 ![catppuccin-latte](../themes/catppuccin-latte/preview.png)
_Catppuccin Latte_

 ![white](../themes/white/preview.png)
_White_

 ![last-horizon](../themes/last-horizon/preview.png)
_Last Horizon_

 ![lupine](../themes/lupine/preview.png)
_Lupine_

 ![solitude](../themes/solitude/preview.png)
_Solitude_

 ![starship](../themes/starship/preview.png)
_Starship_
