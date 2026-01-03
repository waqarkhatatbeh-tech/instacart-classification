# instacart-classification
Machine Learning project – Classification
# Instacart Market Basket Analysis – Classification

## Project Overview
هذا المشروع يهدف إلى بناء نموذج **تصنيف (Classification)** للتنبؤ إذا كان المستخدم سيقوم بإعادة شراء منتج معين (`reordered = 1`) أو لا (`reordered = 0`)، باستخدام بيانات Instacart.



##  Dataset
- **Dataset Name:** Instacart Market Basket Analysis
- **Source:** Kaggle
- الجداول المستخدمة:
  - orders
  - order_products__prior
  - order_products__train
  - products
  - aisles
  - departments



##  Project Steps
المشروع يتكون من المراحل التالية:

###  Data Loading
قراءة جميع ملفات CSV باستخدام مكتبة pandas.

###Data Exploration (EDA)
- فحص أبعاد الجداول
- عرض أول القيم
- تحليل المتغير الهدف `reordered`
- تحليل أكثر المنتجات والأقسام شراءً

###  Data Merging
دمج الجداول باستخدام:
- `product_id`
- `order_id`
- `aisle_id`
- `department_id`

لإنشاء جدول موحد يحتوي على جميع المعلومات.

###  Feature Engineering
إنشاء ميزات جديدة مثل:
- عدد مرات شراء المنتج
- نسبة إعادة شراء المنتج
- عدد طلبات المستخدم
- نسبة إعادة شراء المستخدم

###  Classification
- تقسيم البيانات إلى Train / Test
- استخدام نموذج **Logistic Regression**
- موازنة البيانات باستخدام `class_weight='balanced'`

###  Model Evaluation
تقييم النموذج باستخدام:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- ROC Curve
- Precision-Recall Curve



## 📊 Results
النموذج حقق نتائج جيدة في التنبؤ بإعادة شراء المنتجات، مع أداء متوازن بين Precision و Recall.



## Tools & Libraries
- Python
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn



## How to Run
1. افتح الملف `instacart-classification.ipynb`
2. شغّل جميع الخلايا بالترتيب
3. تأكد من وجود ملفات البيانات في المسار الصحيح



##  Author
- Student name : waqar khatatbeh 

