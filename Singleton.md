<div dir="rtl">
<h1>الگوی سینگلتون (Singleton Pattern)</h1>
<p>الگوی سینگلتون (Singleton Pattern) یک الگوی طراحی در برنامه‌نویسی شی‌گرا است که تضمین می‌کند فقط یک نمونه از یک کلاس خاص در کل برنامه وجود داشته باشد. این الگو همچنین یک نقطه دسترسی سراسری به آن نمونه را فراهم می‌کند.</p>
<h2>مزایای استفاده از الگوی سینگلتون:</h2>
<ul>
<li>می توانید مطمئن باشید که یک کلاس فقط یک نمونه دارد.</li>
<li>شما یک نقطه دسترسی جهانی به آن نمونه به دست می آورید.</li>
<li>شی سینگلتن فقط زمانی مقداردهی اولیه می شود که برای اولین بار درخواست شود.</li>
</ul>
<h2>معایب استفاده از الگوی سینگلتون:</h2>
<ul>
<li>اصل مسئولیت واحد را نقض می کند.</li>
<li>الگوی Singleton می تواند طراحی بد را پنهان کند، برای مثال، زمانی که اجزای برنامه اطلاعات زیادی درباره یکدیگر دارند.</li>
<li>این الگو نیاز به روش خاصی در یک محیط چند رشته ای دارد به طوری که نخ های متعدد چندین بار یک شی سینگلتون را ایجاد نکنند.</li>
<li>ممکن است آزمایش واحد کد کلاینت Singleton دشوار باشد زیرا بسیاری از چارچوب‌های آزمایشی هنگام تولید اشیاء ساختگی به وراثت متکی هستند. از آنجایی که سازنده کلاس singleton خصوصی است و غلبه بر روش‌های استاتیک در بیشتر زبان‌ها غیرممکن است، باید به فکر یک راه خلاقانه برای مسخره کردن singleton باشید. یا فقط تست ها را ننویسید. یا از الگوی Singleton استفاده نکنید.</li>
</ul>
<pre>
<code dir="ltr">
internal sealed class Singleton
{
    private static Singleton instance;
    private static readonly object _lock = new object();
    
    private Singleton() { }
    
    public static Singleton GetInstance(string value)
    {
        if (instance == null)
        {
            lock (_lock)
            {
                if(instance == null)
                {
                    instance = new Singleton();
                    instance.Value = value;
                }
            }
        }
        return instance;
    }

    public string Value { get; set; }
}
</code>
</pre>
</div>

