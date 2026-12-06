# الدرس 3: الباكجز و find و grep و الـ pipes

## اللي اتعلمناه

- يعني إيه باكج و repository، وإزاي `apt` بيركّب البرامج
- `apt update` و `apt install` و `apt search` و `apt show` و `apt list --installed`
- الفرق بين `remove` و `purge` و `autoremove`، وليه `upgrade` على production محتاج حذر
- `dpkg -l` و `dpkg -L` و `which`
- `find`: الاسم والنوع والحجم والتاريخ، و `2>/dev/null`، و `-exec`
- `grep`: `-i` و `-n` و `-c` و `-v` و `-w` و `-l` و `-r` و `-A/-B/-C` و `-E`
- الـ pipes: `wc` و `sort` و `uniq -c` و `head` و `tail` و `cut`
- `tee` و `xargs`، وبناء الأمر مرحلة مرحلة

## الـ Lab

الـ Lab بيشتغل على سيرفر `Ubuntu` على Killercoda، والسيناريو في ريبو `killercoda-labs` جوه فولدر `linux-lesson-03`:

https://github.com/DevOpsEasyWithSaif/killercoda-labs/tree/main/linux-lesson-03

الـ ⁦Lab⁩ على ⁦Killercoda⁩: https://killercoda.com/warshet-barmaga/scenario/linux-lesson-03

البيئة بتجهّز لوحدها فولدر `~/lab3` فيه لوجز وملفات قديمة وملفات tmp. الـ Lab ثمان خطوات، وكل خطوة ليها زرار Check:

1. حدّث الباكجز وركّب `tree` وامسحه بـ `purge` و `autoremove`.
2. دوّر بـ `find` على ملفات `*.log`، والملفات الأكبر من 1 ميجا، والملفات الأقدم من 7 أيام.
3. عدّ سطور `ERROR` في `app.log` وعدد أخطاء 500 في `access.log`.
4. هات سطور `login failed` بأرقام السطور.
5. اعرف أكتر 3 IP حاولوا يدخلوا، بـ pipe.
6. امسح ملفات `.tmp` الفاضية بـ `find -exec` بعد ما تشوفها الأول.
7. احفظ تقرير الـ `ERROR` لكل component بـ `tee`.
8. اجمع الأوامر في ملف `commands.md`، وارفعه على الـ repo بتاعك.

> الـ Lab بيشتغل بـ `root` وده طبيعي في التدريب. على سيرفر حقيقي استخدم `sudo`.

حل الـ Lab بينزل هنا بعد الفيديو بيوم كامل، عشان تجرب بنفسك الأول.
