# بازرسی پیش‌نویس نیازمندی‌های تیم ۲۱

**۱. جاافتاده | بند ۲، [US-02 و US-03](https://github.com/promise2-4/Software-Project-Team-21/blob/d54cb4517c459849d3ba379007a2e9f59aea1117/phase2/srs-draft.md#L24-L39)**

تعمیرکار در [خط ۰۴۶ مصاحبه](https://github.com/promise2-4/Software-Project-Team-21/blob/d54cb4517c459849d3ba379007a2e9f59aea1117/phase2/transcripts/repairman.md#L51) می‌گوید اول به خرابی فوری رسیدگی می‌کند. طبق کارت، او فقط پیامک می‌گیرد. سامانه درخواست فوری را در صف بالاتر می‌برد، ولی در پیامک فقط ساختمان، اتاق و شرح خرابی آمده است. اگر چند پیامک داشته باشد، از کجا بفهمد کدام کار فوری است؟ پیشنهاد می‌کنیم فوریت را در پیامک بنویسید.

**۲. مبهم | بند ۲، [US-03 و US-04](https://github.com/promise2-4/Software-Project-Team-21/blob/d54cb4517c459849d3ba379007a2e9f59aea1117/phase2/srs-draft.md#L38-L48)**

درگاه ممکن است پیامک را بپذیرد و بعد خبر بدهد که به گوشی نرسیده است. معلوم نیست در این حالت هم سامانه باید درخواست را «نیازمند پیگیری» علامت بزند یا این علامت فقط برای خطای اولیه‌ی ارسال است.

**۳. مبهم | بند ۲، [US-05](https://github.com/promise2-4/Software-Project-Team-21/blob/d54cb4517c459849d3ba379007a2e9f59aea1117/phase2/srs-draft.md#L50-L57) و [US-07](https://github.com/promise2-4/Software-Project-Team-21/blob/d54cb4517c459849d3ba379007a2e9f59aea1117/phase2/srs-draft.md#L69-L76)، [بند ۵](https://github.com/promise2-4/Software-Project-Team-21/blob/d54cb4517c459849d3ba379007a2e9f59aea1117/phase2/srs-draft.md#L146-L150)**

اگر قطعه روز بعد برسد و تعمیرکار دوباره به اتاق برگردد، آیا هماهنگی دیروز کافی است؟ نمودار فقط برای شروع تعمیر به کنترل ورود اشاره می‌کند. شرط ورود دوباره را هم در نمودار مشخص کنید.

**۴. جاافتاده | بند ۲، [US-06](https://github.com/promise2-4/Software-Project-Team-21/blob/d54cb4517c459849d3ba379007a2e9f59aea1117/phase2/srs-draft.md#L59-L67)**

ساکن در [خط ۰۴۴ مصاحبه](https://github.com/promise2-4/Software-Project-Team-21/blob/d54cb4517c459849d3ba379007a2e9f59aea1117/phase2/transcripts/resident.md#L49) می‌پرسد خرابی چه زمانی برطرف می‌شود. سامانه زمان مراجعه را نشان می‌دهد، اما ممکن است تعمیرکار امروز بیاید و تعمیر هفته‌ی بعد تمام شود. مشخص کنید آیا ساکن زمان تقریبی رفع خرابی را هم در این نسخه می‌بیند.

**۵. آزمون‌ناپذیر | بند ۲، [US-08](https://github.com/promise2-4/Software-Project-Team-21/blob/d54cb4517c459849d3ba379007a2e9f59aea1117/phase2/srs-draft.md#L78-L85) و [بند ۶، مورد ۲](https://github.com/promise2-4/Software-Project-Team-21/blob/d54cb4517c459849d3ba379007a2e9f59aea1117/phase2/srs-draft.md#L156)**

فرض کنیم خرابی ساعت ۹ ثبت شود، تعمیر ساعت ۱۰ تمام شود و مسئول ساعت ۱۲ نتیجه را ثبت کند. طبق بند ۶ هنوز مبنای زمان رفع مشخص نیست. در آزمون نمی‌توان گفت سامانه باید یک ساعت نشان دهد یا سه ساعت.

**۶. متناقض | [بند ۱](https://github.com/promise2-4/Software-Project-Team-21/blob/d54cb4517c459849d3ba379007a2e9f59aea1117/phase2/srs-draft.md#L7) و [بند ۶، موارد ۱ تا ۳](https://github.com/promise2-4/Software-Project-Team-21/blob/d54cb4517c459849d3ba379007a2e9f59aea1117/phase2/srs-draft.md#L153-L157)**

بند ۱ می‌گوید در بند ۶ مشخص شده چه کسی در هر مرحله «مسئول مجاز» است. در بند ۶ هنوز معلوم نیست چه کسی فوریت را تعیین می‌کند، رفع خرابی را ثبت می‌کند یا پیگیر پیامک ناموفق می‌شود.

**تطابق با کارت**

مغایرت مستقیمی با کارت تیم ۲۱ پیدا نکردیم.
