# مشروع علم البيانات: التنبؤ بدرجة امتحان الطلاب

## 1) فكرة المشروع (بسيطة)
نريد أن نتوقع **درجة الطالب في الامتحان** (`Exam_Score`) بناءً على معلومات مثل:
ساعات الدراسة، الحضور، النوم، دعم الأهل، الموارد، وغيرها.

- **نوع المهمة:** Regression (نتوقع رقم/درجة)
- **الهدف (Target):** `Exam_Score`
- **النموذجين:** Linear Regression (Baseline) و Random Forest Regressor

## 2) الداتا (Dataset)
- **الاسم:** Student Performance Factors
- **المصدر:** Kaggle
- **الرابط:** https://www.kaggle.com/datasets/lainguyn123/student-performance-factors
- **الملف:** `StudentPerformanceFactors.csv`
- **الحجم:** 6607 صف × 20 عمود (أرقام + فئات)

> الداتا عامة ولا تحتوي معلومات شخصية (PII).

### طريقة تحميل الداتا
1. افتح رابط Kaggle.
2. حمّل ملف `StudentPerformanceFactors.csv`.
3. حطه داخل نفس مجلد المشروع بجانب النوتبوك.

## 3) ملفات المشروع
- `student_performance_project.ipynb` — نس
- `README.md` — شرح المشروع
- `requirements.txt` — المكتبات المطلوبة

## 4) مراحل المشروع 
النوتبوك يمشي على دورة حياة علم البيانات كاملة:
1. تعريف المشكلة
2. جمع البيانات + قاموس الأعمدة
3. فهم البيانات
4. تنظيف البيانات (على نسخة اسمها `cpydf`) + Cleaning Log
5. تحليل EDA
6. رسوم Visualization (مع Pattern و Insight)
7. تحليل إحصائي (95% CI + Welch t-test)
8. Feature Engineering بدون تسريب بيانات (Split First ثم Fit على التدريب فقط)
9. نمذجة وتقييم (Modelين + مقاييس + فحص Overfitting)
10. استنتاجات + قيود + أخلاقيات

## 5) أهم النتائج (بشكل بسيط)
- أكثر عوامل مرتبطة بالدرجة: **الحضور**، **ساعات الدراسة**، و**الدرجات السابقة**.
- اهتمام الأهل وتوفر الموارد يظهر معهم متوسط درجات أعلى.
- نموذج Random Forest كان أفضل من Linear Regression وحقق تعميم جيد (فرق بسيط بين التدريب والاختبار).

## 6) طريقة التشغيل
1. ثبّت المكتبات:
   ```bash
   pip install -r requirements.txt
   ```
2. حمّل ملف الداتا وضعه في نفس المجلد.
3. افتح النوتبوك:
   ```bash
   jupyter notebook student_performance_project.ipynb
   ```
4. شغّل كل الخلايا: **Kernel → Restart & Run All**

