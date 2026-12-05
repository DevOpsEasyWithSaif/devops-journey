# الدرس 2: الـ Users والـ Groups والـ Permissions

الفيديو: https://www.youtube.com/watch?v=304Iud9wYiI

## اللي اتعلمناه

- ليه الصلاحيات مهمة، ومشكلة 403 Forbidden
- الـ Users والـ Groups: UID و GID
- تشوف نفسك: whoami و id و /etc/passwd
- تعمل users و groups: adduser و usermod
- sudo و root
- الـ Permissions: r و w و x
- chmod بالأرقام وبالحروف
- chown و chgrp ومشكلة 403
- umask والـ special bits
- حل Permission denied خطوة بخطوة

## الـ Lab

الـ Lab بيشتغل على سيرفر Ubuntu. السيناريو اللي في الفيديو موجود في ريبو `killercoda-labs`، فولدر `linux-lesson-02`:
https://github.com/DevOpsEasyWithSaif/killercoda-labs/tree/main/linux-lesson-02

الـ Lab 4 خطوات:

1. اعمل group اسمه `team`، وuserين `dev1` و`dev2`، وحط الاتنين في الـ `team`.
2. اعمل فولدر مشترك `/srv/project` ملكه `root:team` بصلاحيات `2770`، وبص على `ls -ld` وشوف إيه معنى الـ `s` اللي في `drwxrws---`.
3. خلّي `dev1` يعمل ملف جوه الفولدر وهو شغال بـ `umask 022`، وبعدين جرّب `dev2` يكتب في نفس الملف.
4. هتلاقي `dev2` مش قادر يكتب، مع إنه في الـ `team` والفولدر `2770`. اعرف السبب وصلّحه.

> الأوامر في بيئة التدريب دي بتشتغل بـ root، وده طبيعي. على سيرفر حقيقي استخدم `sudo`.

حل الـ Lab بينزل هنا بعد الفيديو بيوم كامل، عشان تجرب بنفسك الأول.
