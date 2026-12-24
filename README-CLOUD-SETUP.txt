إعداد المكتبة الرقمية السحابية – منصة هيثم مسعد عبداللطيف
====================================================

الإعدادات المنفذة في الواجهة:
- مشاهدة المواد العامة للزوار.
- المواد الخاصة محصورة بحساب الإدارة المسجل حاليًا.
- رفع الفيديوهات والصور وملفات PDF والمستندات والتسجيلات من الهاتف أو الكمبيوتر.
- تخزين سحابي عبر Supabase Storage مع بيانات وصفية في PostgreSQL.
- حد رفع مبدئي في الواجهة: 200 ميجابايت لكل ملف.

مهم: الواجهة جاهزة، لكن الرفع السحابي لن يعمل حتى تنشئ مشروع Supabase وتضبط المفاتيح والسياسات.

الخطوات:
1) أنشئ مشروعًا في https://supabase.com/.
2) من Project Settings > API انسخ Project URL و Publishable key (أو anon public key).
3) انسخ supabase-config.example.js وسم النسخة supabase-config.js، ثم ضع القيم مكان YOUR-PROJECT و YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY.
   لا تضع service_role key في الموقع أبدًا.
4) من SQL Editor شغّل SQL التالي كاملًا.
5) من Authentication > Users أنشئ مستخدم الإدارة ببريدك وكلمة مرور قوية.
6) انسخ User UID لذلك المستخدم، ثم نفّذ أمر INSERT الأخير مع استبدال UUID.
7) ارفع مجلد الموقع كاملًا إلى الاستضافة مع ملف supabase-config.js.

SQL:

create table if not exists public.platform_admins (
  user_id uuid primary key references auth.users(id) on delete cascade,
  created_at timestamptz not null default now()
);

create table if not exists public.library_items (
  id uuid primary key default gen_random_uuid(),
  title text not null,
  description text,
  category text not null check (category in ('video','image','pdf','audio','other')),
  visibility text not null check (visibility in ('public','private')),
  bucket_name text not null check (bucket_name in ('library-public','library-private')),
  storage_path text not null,
  file_name text,
  mime_type text,
  size_bytes bigint,
  uploaded_by uuid not null references auth.users(id),
  created_at timestamptz not null default now(),
  constraint library_visibility_bucket check (
    (visibility='public' and bucket_name='library-public') or
    (visibility='private' and bucket_name='library-private')
  )
);

alter table public.platform_admins enable row level security;
alter table public.library_items enable row level security;

create or replace function public.is_platform_admin()
returns boolean language sql stable security definer set search_path=public
as $$ select exists(select 1 from public.platform_admins where user_id=auth.uid()); $$;

create policy "public can read public library metadata" on public.library_items
for select to anon, authenticated using (visibility='public');
create policy "admin can read all library metadata" on public.library_items
for select to authenticated using (public.is_platform_admin());
create policy "admin can add library metadata" on public.library_items
for insert to authenticated with check (public.is_platform_admin() and uploaded_by=auth.uid());
create policy "admin can delete library metadata" on public.library_items
for delete to authenticated using (public.is_platform_admin());

insert into storage.buckets (id,name,public,file_size_limit,allowed_mime_types)
values
('library-public','library-public',true,209715200,array['video/*','image/*','audio/*','application/pdf','application/msword','application/vnd.openxmlformats-officedocument.wordprocessingml.document','application/vnd.ms-powerpoint','application/vnd.openxmlformats-officedocument.presentationml.presentation']),
('library-private','library-private',false,209715200,array['video/*','image/*','audio/*','application/pdf','application/msword','application/vnd.openxmlformats-officedocument.wordprocessingml.document','application/vnd.ms-powerpoint','application/vnd.openxmlformats-officedocument.presentationml.presentation'])
on conflict (id) do nothing;

create policy "public files are viewable" on storage.objects
for select to anon, authenticated using (bucket_id='library-public');
create policy "admins can upload library files" on storage.objects
for insert to authenticated with check (bucket_id in ('library-public','library-private') and public.is_platform_admin());
create policy "admins can read private library files" on storage.objects
for select to authenticated using (bucket_id='library-private' and public.is_platform_admin());
create policy "admins can delete library files" on storage.objects
for delete to authenticated using (bucket_id in ('library-public','library-private') and public.is_platform_admin());

-- بعد إنشاء مستخدم الإدارة في Authentication > Users، استبدل UUID أدناه بمعرّف المستخدم:
-- insert into public.platform_admins(user_id) values ('00000000-0000-0000-0000-000000000000');

ملاحظات أمنية:
- لا تضع ملفات حساسة أو سجلات علاجية لمراهقين في مكتبة عامة.
- المواد الخاصة في هذا الإصدار لا يراها إلا حساب الإدارة. إذا أردت أعضاء يدخلون بكود أو حسابات، نضيف نظام عضويات وصلاحيات منفصل.
- راجع أنواع الملفات وحدود الأحجام في إعدادات Storage بما يناسب خطة مشروعك.


إضافة حجز الجلسات (تم تجهيزها وربط جداولها):
- العميل يرسل طلب الحجز دون تسجيل دخول.
- السعر والعملة وتفعيل استقبال الطلبات من لوحة الإدارة داخل قسم حجز جلسة.
- بيانات الحالات وطلبات الحجز لا تظهر إلا لحساب الإدارة.
- يجب تحديد السعر وتفعيل الحجز من حساب الإدارة قبل استقبال الطلبات.
- إرسال الطلب ليس تأكيدًا للموعد ولا عملية دفع إلكتروني.
