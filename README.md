# پروژه مسیریاب هوشمند شهری (`City Router`)، چالش شبکه دوبعدی

**آزمایشگاه هوش مصنوعی، مخزن جامع پروژه**  
**عضو این مخزن:** علی‌محمد قائدیان (مسئول داده و ارزیابی (Data & Evaluation))  
**مخزن رسمی گیت‌هاب:** [https://github.com/alimghaedyan/ai-lab-g3-ghaedian](https://github.com/alimghaedyan/ai-lab-g3-step4-ghaedian)

---

<div dir="rtl">

## ۱. معماری تک‌مخزنی و وضعیت گام‌های ۱ تا ۵

تمامی مراحل پروژه در همین مخزن پوشه‌بندی و با تگ‌های رسمی گیت ثبت شده‌اند:

|    گام    |        پوشه        | تگ گیت  | خلاصه دستاوردها                                                                                     |
| :-------: | :----------------: | :-----: | :-------------------------------------------------------------------------------------------------- |
| **گام ۱** | [`step1/`](step1/) | `step1` | تعریف مسئله، مؤلفه‌های PEAS، ویژگی‌های محیط و عامل‌های پایه                                         |
| **گام ۲** | [`step2/`](step2/) | `step2` | نقشه دولایه (`grid` + `traffic`)، مقایسه `BFS`, `DFS`, `A*` و فایل‌های JSON                         |
| **گام ۳** | [`step3/`](step3/) | `step3` | تحلیل اکتشافی داده‌ها (`EDA`) روی ۲۰۰ نقشه و بازی `Nim` با چالش `Smart B`                           |
| **گام ۴** | [`step4/`](step4/) | `step4` | مدل پایه (`BFS` و `DummyClassifier`)، ارزیابی اولیه و چالش `range(10)` در `lab4`                    |
| **گام ۵** | [`step5/`](step5/) | `step5` | ارزیابی طبقه‌بندی‌شده `A*`، مدل `Random Forest` (`AUC=0.979`)، `k-means` و چالش میانگین خوشه `lab5` |

---

## ۲. نقش‌های گروه ۳ در گام پنجم

| ردیف | عضو گروه ۳              | نقش تخصصی             | پیوند مخزن GitHub                                             | مستند اختصاصی در `step5/notes/`                                                        |
| :--: | :---------------------- | :-------------------- | :------------------------------------------------------------ | :------------------------------------------------------------------------------------- |
|  ۱   | **ایلیا آزادپور**       | نماینده و طراحی       | `https://github.com/iliya-azadpour-256/ai-lab-g3-step1-iliya` | `algorithm_design_and_pseudocode.md`                                                   |
|  ۲   | **سپهر صابری**          | کدنویسی و الگوریتم‌ها | `https://github.com/sepehrsaberi005/ai-lab-g3-step1-sepehr`   | `main_algorithm_implementation_spec.md`                                                |
|  ۳   | **علی‌محمد قائدیان**    | داده و ارزیابی        | `https://github.com/alimghaedyan/ai-lab-g3-ghaedian`          | [`evaluation_and_benchmark_report.md`](step5/notes/evaluation_and_benchmark_report.md) |
|  ۴   | **سینا محمد پورپورانی** | مستندسازی             | `https://github.com/sinamp00/ai-lab-g3-step1-sina`            | `algorithm_documentation_and_report.md`                                                |

---

## ۳. راهنمای اجرای گام پنجم

```bash
conda env create -f environment.yml && conda activate ailab
jupyter notebook step5/city_router_main_algorithm.ipynb
jupyter notebook step5/lab5_recommender_clustering.ipynb
```

</div>
