# مجتمع الدفعة — نسخة مسودة

الموقع شايله من النشر مؤقتًا لحد ما أحمد يقول ننزّله. الملفات هنا على برانش مسودة، ومش بيتخدموا.

## الملفات
- `community-feed.html` — صفحة المجتمع كاملة (المطلوب رفعها باسم `community.html` في root البرانش main وقت النشر).
- السكربت اللي بيبنيها وصفحة لوحة التحكم موجودين في شغل الوكيل، ومحتوى اللوحة نفسه (تاب المنشورات) لسه موجود في `q9k4mz.html` على main، بس الزرار مش ظاهر.

## خطوات الرجوع للنشر
1. ارفع `community-feed.html` على `main` في الريبو الاتنين باسم `community.html`.
2. رجّع زرار التاب في لوحة التحكم: في `src/shell.html` ضيف السطر ده جوه `.tabs` بعد تاب الموقع:
   `<button class="tab" data-tab="feed">المنشورات</button>`
   وبعدين `python3 build.py` وارفع `adm-5k2q.html` باسم `q9k4mz.html` في الريبو الاتنين.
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
grant execute on function public.feed_profile(text,text,bigint,bigint) to anon, authenticated;
grant execute on function public.admin_feed_list(text,text,int,timestamptz,boolean) to anon, authenticated;
grant execute on function public.admin_feed_action(text,text,bigint,boolean) to anon, authenticated;
```
4. ضيف لينك المجتمع في `index.html` (ده اللي بيتعمل بإذن أحمد).
5. اتأكد إن الصيانة بتخفي الصفحة (شغال بالفعل: `site_device_ok` بيرفض وقت الصيانة، والصفحة بتعرض شاشة الصيانة).

## حالة قاعدة البيانات
الجداول موجودة وفاضية: `feed_posts`, `feed_comments`, `feed_post_likes`, `feed_comment_likes`, `feed_reports`.
الفنكشنز موجودة: feed_list, feed_post, feed_create, feed_comment, feed_like, feed_clike, feed_report, feed_creport, feed_profile, feed_who, admin_feed_list, admin_feed_action.
كل الصلاحيات مسحوبة من anon/authenticated/public، فأي نداء بينضرب بالرفض.
