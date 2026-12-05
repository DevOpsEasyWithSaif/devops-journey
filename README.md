# DevOps Journey | كورس DevOps من الصفر بالعربي

مستودع الكورس: كل درس فيه ملفاته، والـ Labs بحلولها، والمسارات اللي بنمشي عليها من الصفر لحد DevSecOps.

The repo that goes with the YouTube course **DevOps Easy with Saif**. Lessons are in Egyptian Arabic with English tech terms, and every lesson comes with a lab you actually do, not just watch.

---

## روابط مهمة | Links

| | |
|---|---|
| القناة على YouTube | https://www.youtube.com/@DevOpsEasyWithSaif |
| كورس DevOps من الصفر بالعربي (Playlist) | https://www.youtube.com/playlist?list=PLDjhogcu9pcU |
| خريطة المنهج كاملة (12 فصل) | https://www.youtube.com/watch?v=SAc5BsxSX4A |
| الدرس 1: Linux - الـ Terminal والـ Filesystem | https://www.youtube.com/watch?v=lvb6h9TMVUk |

---

## إزاي تستخدم المستودع | How to use this repo

1. اتفرج على الدرس على YouTube الأول.
2. اعمل الـ Lab بنفسك من غير ما تفتح الحل.
3. لو وقفت، افتح `README.md` بتاع الدرس (الحل بينزل بعد الفيديو بيوم كامل عشان تجرب الأول).
4. ارفع شغلك في fork من المستودع، وده اللي بيتحسب لك في المسار.
5. مش عارف تبدأ اللاب منين؟ الدليل الكامل خطوة بخطوة هنا: [labs-guide.md](labs-guide.md).

> القاعدة: 40% شرح و 60% Lab. مفيش أداة من غير ما تجربها بإيدك.

---

## هيكل المستودع | Repo structure

```text
devops-journey/
├── linux/
│   ├── lesson-01/        # Terminal, Filesystem, أوامر أساسية
│   ├── lesson-02/
│   └── ...
├── python-git/
├── testing-docker/
├── ci-cd/
├── aws/
├── terraform-ansible/
├── kubernetes/
├── argocd-gitops/
├── observability/
├── devsecops/
└── capstone/
```

كل درس فيه:

- `README.md` - ملخص الدرس والأوامر المهمة.
- `lab/` - خطوات الـ Lab.
- `solution/` - حل الـ Lab (بينزل بعد الفيديو بيوم).

---

## خريطة الفصول | Chapters

| # | الفصل | الحالة |
|---|---|---|
| 0 | خريطة المنهج والبداية | متاح |
| 1 | Linux و Networking | جاري النشر |
| 2 | Python و Git | قريبًا |
| 3 | Testing و Docker | قريبًا |
| 4 | CI/CD | قريبًا |
| 5 | AWS | قريبًا |
| 6 | Terraform و Ansible | قريبًا |
| 7 | Kubernetes | قريبًا |
| 8 | Argo CD و GitOps | قريبًا |
| 9 | Observability | قريبًا |
| 10 | DevSecOps | قريبًا |
| 11 | Capstone | قريبًا |
| 12 | المسار المهني | قريبًا |

---

## الدروس المنشورة | Published lessons

| الدرس | الفيديو | الحل |
|---|---|---|
| Linux 1 - Terminal و Filesystem | https://www.youtube.com/watch?v=lvb6h9TMVUk | بينزل بعد الفيديو بيوم |

---

## قواعد الأمان | Security rules

- مفيش secrets في أي ملف: لا passwords، ولا tokens، ولا مفاتيح AWS.
- استخدم `.env` و `.gitignore` من أول يوم.
- أي lab فيه cloud: فعّل budget alerts قبل ما تبدأ.

---

## تابعني | Follow

- YouTube: https://www.youtube.com/@DevOpsEasyWithSaif
- لو في درس عايزه أو سؤال، اكتبه في كومنتات الفيديو.
