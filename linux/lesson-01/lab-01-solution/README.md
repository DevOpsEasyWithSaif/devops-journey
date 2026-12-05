# حل ⁦Lab⁩ الدرس ⁦1⁩: أساسيات ⁦Linux⁩ والـ ⁦Filesystem⁩

> الهدف: تتحرك جوه سيرفر ⁦Linux⁩ من الـ ⁦Terminal⁩، وتعمل وتنسخ وتنقل وتمسح ملفات، وتقرا الـ ⁦logs⁩.
> البيئة: ⁦Ubuntu⁩ (⁦VM⁩ أو ⁦WSL⁩ أو سيرفر ⁦Cloud⁩). الأوامر مجربة على ⁦Ubuntu Server⁩.

حاول تحل الـ ⁦Lab⁩ بنفسك الأول، وبعدين قارن بالحل.

---

## الخطوة ⁦1⁩: اعمل المسار بأمر واحد

```bash
mkdir -p ~/devops/chapter1/week1
cd ~/devops/chapter1/week1
pwd
```

المتوقع (الاسم ⁦`saif`⁩ هيختلف حسب الـ ⁦user⁩ بتاعك):

```text
/home/saif/devops/chapter1/week1
```

الـ ⁦`-p`⁩ بتعمل كل الفولدرات اللي في المسار مرة واحدة، ومبتديش خطأ لو المسار موجود.

## الخطوة ⁦2⁩: اعمل ⁦3⁩ ملفات

```bash
touch notes.txt todo.txt .hidden
ls
```

المتوقع:

```text
notes.txt  todo.txt
```

الملف ⁦`.hidden`⁩ مش ظاهر لأن اسمه بيبدأ بنقطة.

## الخطوة ⁦3⁩: اكتب سطرين في ⁦notes.txt⁩

```bash
echo "line one" > notes.txt
echo "line two" >> notes.txt
cat notes.txt
```

المتوقع:

```text
line one
line two
```

⁦`>`⁩ بتكتب من الأول وبتمسح القديم، و ⁦`>>`⁩ بتضيف في آخر الملف.

## الخطوة ⁦4⁩: اعرض الملفات المخفية

```bash
ls -la
```

المتوقع (التواريخ هتختلف):

```text
total 8
drwxr-xr-x 2 saif saif 4096 Dec  4 10:00 .
drwxr-xr-x 3 saif saif 4096 Dec  4 10:00 ..
-rw-r--r-- 1 saif saif    0 Dec  4 10:00 .hidden
-rw-r--r-- 1 saif saif   17 Dec  4 10:00 notes.txt
-rw-r--r-- 1 saif saif    0 Dec  4 10:00 todo.txt
```

## الخطوة ⁦5⁩: انسخ الفولدر وغيّر اسم ملف

```bash
cd ..
cp -r week1 week1_backup
mv week1/todo.txt week1/done.txt
ls week1 week1_backup
```

المتوقع:

```text
week1:
done.txt  notes.txt

week1_backup:
notes.txt  todo.txt
```

النسخة الاحتياطية لسه فيها ⁦`todo.txt`⁩ لأنها اتعملت قبل تغيير الاسم. لازم ⁦`-r`⁩ عشان تنسخ فولدر.

## الخطوة ⁦6⁩: اقرا ⁦os-release⁩

```bash
head -n 10 /etc/os-release
```

المتوقع على ⁦Ubuntu 22.04⁩ (مثال):

```text
PRETTY_NAME="Ubuntu 22.04.4 LTS"
NAME="Ubuntu"
VERSION_ID="22.04"
VERSION="22.04.4 LTS (Jammy Jellyfish)"
VERSION_CODENAME=jammy
ID=ubuntu
ID_LIKE=debian
```

اسم الـ ⁦distro⁩ في ⁦`NAME`⁩ والنسخة في ⁦`VERSION_ID`⁩. عندك ممكن تطلع نسخة تانية، وده طبيعي.

## الخطوة ⁦7⁩: تابع الـ ⁦log⁩ لحظيًا

الـ ⁦Terminal⁩ الأول:

```bash
tail -f /var/log/syslog
```

لو الملف مش موجود (بعض الأنظمة مفيهاش ⁦syslog⁩) استخدم:

```bash
sudo journalctl -f
```

الـ ⁦Terminal⁩ التاني:

```bash
logger "hello from lab"
```

المتوقع: سطر فيه ⁦`hello from lab`⁩ بيظهر في الأول. اضغط ⁦`Ctrl+C`⁩ تخرج.

لو ⁦`tail`⁩ قالتلك ⁦`Permission denied`⁩ استخدم ⁦`sudo tail -f /var/log/syslog`⁩.

## الخطوة ⁦8⁩: امسح النسخة الاحتياطية بأمان

```bash
pwd
ls
rm -r week1_backup
ls
```

اتأكد بـ ⁦`pwd`⁩ و ⁦`ls`⁩ إنك في ⁦`~/devops/chapter1`⁩ قبل ⁦`rm -r`⁩. بعد المسح المفروض تلاقي ⁦`week1`⁩ بس.

---

## أخطاء شائعة

| الغلطة | السبب | الحل |
|---|---|---|
| ⁦`cp: -r not specified; omitting directory`⁩ | نسخت فولدر من غير ⁦`-r`⁩ | استخدم ⁦`cp -r`⁩ |
| ⁦`No such file or directory`⁩ | المسار غلط أو كتبت ⁦`cd`⁩ من مكان غلط | اعمل ⁦`pwd`⁩ و ⁦`ls`⁩ وتأكد |
| ⁦`.hidden`⁩ مش ظاهر | ⁦`ls`⁩ العادية بتخبي الملفات اللي بتبدأ بنقطة | استخدم ⁦`ls -a`⁩ |
| ⁦`notes.txt`⁩ فيه سطر واحد بس | استخدمت ⁦`>`⁩ في السطرين | استخدم ⁦`>>`⁩ للسطر التاني |
| ⁦`tail: cannot open '/var/log/syslog'`⁩ | النظام مفيهوش ⁦syslog⁩ | استخدم ⁦`sudo journalctl -f`⁩ |
| مسحت حاجة غلط | مفيش ⁦Recycle Bin⁩ في ⁦Linux⁩ | اعمل ⁦`pwd`⁩ و ⁦`ls`⁩ قبل ⁦`rm -r`⁩، أو استخدم ⁦`rm -i`⁩ |

## المخرج المطلوب

ارفع ملف ⁦`day1-commands.md`⁩ فيه الأوامر اللي استخدمتها على ⁦GitHub⁩ في ⁦repo⁩ اسمه ⁦`devops-journey`⁩:

```bash
cd ~/devops-journey
git add day1-commands.md
git commit -m "Add day 1 lab commands"
git push
```

(الـ ⁦Git⁩ هنشرحه بالتفصيل في فصل ⁦Python⁩ + ⁦Git⁩. دلوقتي ارفع الملف من واجهة ⁦GitHub⁩ لو مش عارف الأوامر.)

## سجّل أي مشكلة قابلتك

أي خطأ ظهر لك وإزاي حليته اكتبه، لأنه محتوى جاهز للـ ⁦Shorts⁩.
