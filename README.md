# مجتمع الدفعة — نسخة مسودة

الموقع مش منشور. كل حاجة هنا على برانش `draft/community-feed` ومش بتتخدم على أي دومين.

## الملفات
- `community-feed.html` — صفحة المجتمع كاملة (تترفع باسم `community.html` في root البرانش main وقت النشر).
- `dashboard-with-feed.html` — لوحة التحكم بنسخة المجتمع (فيها تاب "المنشورات" وبروفايل الطالب جوه كارت الطالب). تترفع باسم `q9k4mz.html` وقت النشر.

## الصور والردود
- البوست بيقبل صورة (JPEG/PNG/WebP لحد ٥ ميجا) والكلام فوقها. الصورة بتترفع على bucket اسمه `feed` (public read) بمسار `<uuid>.jpg` بس، وأي اسم تاني بيترفض من الـ policy.
- الكومنت بيقبل صورة كمان، والرد على كومنت مسموح بمستوى واحد بس (الرد على رد بيترفض من الفنكشن).
- الفنكشنز بتتأكد إن الصورة موجودة فعلاً في البكت وإن اسمها بالشكل الصح قبل ما تقبل البوست أو الرد (`bad_image`).

## الحسابات: الكود بيتقفل على أول استخدام + نزاع لو حد سبق
- `site_login_v2` بديل `site_login` في الصفحة الجديدة بس؛ الفنكشن القديمة زي ما هي عشان الموقع الحالي ميتأثرش.
- أول دخول بكود بيربط الجهاز بيه فورًا والحساب بيشتغل على طول، مفيش موافقة مسبقة.
- أول دخول بيطلب الاسم (لازم يطابق الكشف بعد التطبيع في `site_norm_name`) والصورة (bucket `avatars`).
- لو حد تاني حاول يدخل بنفس الكود: `used_elsewhere`، وفي نفس الشاشة زرار «الكود ده بتاعي».
- الزرار بينادي `feed_dispute`: بيقفل الحساب اللي ماسك الكود على طول (`roster.frozen_at`) وبيسجّل نزاع. الحساب المقفول ميقدرش ينشر ولا يعلّق ولا يعمل لايك لأن `site_member_ok` بيرجع false.
- النزاعات بتظهر للمالك في تاب المنشورات (`admin_disputes_list`)، وقراره: «رجّع الكود للطالب» (بيفك الجهاز ويرجّع الحساب فاضي) أو «سيبها زي ما هي» (بيفك القفل).
- مفيش شغل روتيني على المالك: 123 طالب لسه ما دخلوش، وكل واحد فيهم بيدخل ويكمّل لوحده.

## الحذف والبلاغات
- الطالب يقدر يمسح بوسته هو بس (`feed_delete`): الفنكشن بيتأكد إن الكود صاحب البوست، وأي حد تاني بياخد `not_yours` بنفس شكل الرد لو البوست مش موجود أصلاً (مفيش تسريب وجود). المسح soft delete، والمشرف يقدر يرجّعه من اللوحة.
- أي طالب يقدر يبلّغ عن أي رد أو بوست. البلاغات بتظهر للمالك في تاب المنشورات تحت فلتر «البلاغات»: بلاغات المنشورات وبلاغات الردود في مكان واحد، وكل واحد جنبه حذف/استرجاع وشيل البلاغ، والاسم الحقيقي بيظهر للمالك حتى لو الرد مجهول.

## قواعد ثابتة
- بروفايل الطالب خاص بيه لوحده. الفنكشن `feed_profile(p_code,p_device)` بيرجّع بروفايل صاحب الكود بس، ومفيش أي طريقة تطلب بروفايل حد تاني. الأسماء في الفيد نص عادي مش لينك.
- المنشورات المجهولة والردود المجهولة: مفيش اسم ولا كود ولا قسم في أي رد من السيرفر للطالب. صاحب اللوحة بس هو اللي بيشوف مين كتبها (`admin_feed_profile`).
- المنشور مش بيظهر لحد غير بعد موافقة المالك. الردود بتظهر فورًا.

## خطوات النشر
1. ارفع `community-feed.html` على `main` في الريبو الاتنين باسم `community.html`.
2. ارفع `dashboard-with-feed.html` على `main` في الريبو الاتنين باسم `q9k4mz.html`.
3. رجّع صلاحيات قاعدة البيانات (Supabase project cxrketktvcksmovnmoac):

```sql
grant execute on function public.feed_list(text,text,int,timestamptz) to anon, authenticated;
grant execute on function public.feed_post(text,text,bigint) to anon, authenticated;
grant execute on function public.feed_create(text,text,text,boolean) to anon, authenticated;
grant execute on function public.feed_comment(text,text,bigint,text,boolean) to anon, authenticated;
grant execute on function public.feed_like(text,text,bigint,boolean) to anon, authenticated;
grant execute on function public.feed_clike(text,text,bigint,boolean) to anon, authenticated;
grant execute on function public.feed_report(text,text,bigint,text) to anon, authenticated;
grant execute on function public.feed_creport(text,text,bigint,text) to anon, authenticated;
grant execute on function public.feed_profile(text,text) to anon, authenticated;
grant execute on function public.admin_feed_list(text,text,int,timestamptz,boolean) to anon, authenticated;
grant execute on function public.admin_feed_action(text,text,bigint,boolean) to anon, authenticated;
grant execute on function public.admin_feed_profile(text,text) to anon, authenticated;
```
4. ضيف لينك المجتمع في `index.html` (بإذن أحمد).

## حالة قاعدة البيانات
الجداول فاضية: `feed_posts`, `feed_comments`, `feed_post_likes`, `feed_comment_likes`, `feed_reports`.
الفنكشنز موجودة وصلاحياتها مسحوبة من anon/authenticated/public، فأي نداء بينضرب بالرفض لحد ما الصلاحيات ترجع في خطوة 3.
