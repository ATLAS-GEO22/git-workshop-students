# ورشة Git وGitHub — تكليف اليوم الثاني (Fork & Pull Request)

الهدف من هذا التكليف هو تطبيق دورة العمل الجماعي الكاملة على GitHub عبر **Fork** و**Branch** و**Pull Request**.

## المطلوب

إضافة اسمك إلى ملف `students.txt` عبر فرع جديد (Branch) ثم إرسال **Pull Request** ليتم مراجعته ودمجه في المستودع الرئيسي.

## خطوات التنفيذ

### 1. عمل Fork للمستودع
اضغط على زر **Fork** أعلى يمين صفحة المستودع لإنشاء نسخة خاصة بك على حسابك في GitHub:  
`https://github.com/watheek-div/git-workshop-students`

### 2. نسخ المستودع إلى جهازك (Clone)
افتح الطرفية (Terminal أو Git Bash) واستبدل `<your-username>` باسم حسابك على GitHub:

```bash
git clone https://github.com/<your-username>/git-workshop-students.git
cd git-workshop-students
```

### 3. إنشاء فرع جديد باسمك (Branch)
```bash
git switch -c add/your-name
```

### 4. تعديل ملف `students.txt`
افتح ملف `students.txt` وأضف اسمك في سطر جديد في نهاية الملف، ثم احفظه:

```text
- اسمك الكامل
```

### 5. حفظ التعديل ورفعه إلى حسابك (Commit & Push)
```bash
git add students.txt
git commit -m "docs: add Your Name to students list"
git push -u origin add/your-name
```

### 6. فتح Pull Request
1. افتح صفحة نسختك على GitHub.
2. اضغط الزر الأخضر **Compare & pull request** (أو من تبويب **Pull requests** ثم **New pull request**).
3. تأكد أن الفرع الأساسي (`base`) هو المستودع الأصلي `watheek-div/git-workshop-students`.
4. اكتب عنواناً واضحاً مثل `Add [Your Name] to students list` واضغط **Create pull request**.

## معايير القبول (Checklist)

- [ ] تم العمل عبر **Fork** وفرع جديد (وليس على `main` مباشرة).
- [ ] رسالة الـ Commit واضحة وتلتزم بنمط Conventional Commits.
- [ ] تم تعديل ملف `students.txt` فقط بإضافة سطر جديد دون حذف أسماء الآخرين.
- [ ] تم فتح **Pull Request** نحو المستودع الأصلي بنجاح.
