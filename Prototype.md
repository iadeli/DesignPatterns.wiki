<div dir="rtl">

<h1>الگوی Prototype</h1>
<p>
Prototype یک الگوی طراحی Creational است که به شما امکان می دهد اشیاء موجود را بدون اینکه کد خود را به کلاس های آنها وابسته کنید، کپی کنید.
</p>
<img src="https://refactoring.guru/images/patterns/content/prototype/prototype.png?id=e912b1ada20bbf7b2ffc09e93b9fab20" />

<h2>مسئله</h2>
<p>
فرض کنید یک شی دارید و می خواهید یک کپی دقیق از آن ایجاد کنید. چگونه آن را انجام می دهید؟
ابتدا باید یک شی جدید از همان کلاس ایجاد کنید.
سپس باید تمام فیلدهای شی اصلی را مرور کنید و مقادیر آنها را در شی جدید کپی کنید.
خوب! اما یک گرفتاری وجود دارد.
همه اشیاء را نمی توان به این روش کپی کرد زیرا برخی از فیلدهای شی ممکن است خصوصی باشند و از خارج از خود شی قابل مشاهده نباشند.
</p>
<figure>
<img src="https://refactoring.guru/images/patterns/content/prototype/prototype-comic-1-en.png?id=4cc45ae42e26cc9533a6ac540713d1fa" />
<figcaption>
<p>
<small>کپی کردن یک شی "از بیرون" همیشه امکان پذیر نیست.</small>
</p>
</figcaption>
</figure>
<p>
یک مشکل دیگر در رویکرد مستقیم وجود دارد.
از آنجایی که برای ایجاد یک کپی باید کلاس شی را بشناسید، کد شما به آن کلاس وابسته می شود.
اگر وابستگی اضافی شما را نمی ترساند، یک مشکل دیگر وجود دارد.
گاهی اوقات شما فقط رابطی را می‌شناسید که شی از آن پیروی می‌کند، اما کلاس مشخص آن را نمی‌دانید.
</p>

<h2>راه حل</h2>
<p>الگوی پروتوتایپ فرآیند شبیه سازی را به اشیاء واقعی که در حال شبیه سازی هستند واگذار می کند. این الگو یک رابط مشترک را برای همه اشیایی که از شبیه سازی پشتیبانی می کنند، اعلام می کند. این رابط به شما امکان می دهد یک شی را بدون جفت کردن کد خود با کلاس آن شی کلون کنید. معمولاً چنین رابطی فقط شامل یک متد کلون می شود.</p>
<p>پیاده سازی متد کلون در همه کلاس ها بسیار شبیه است. متد یک شی از کلاس فعلی ایجاد می کند و تمام مقادیر فیلد شی قدیمی را به شی جدید منتقل می کند. حتی می‌توانید فیلدهای خصوصی را کپی کنید زیرا اکثر زبان‌های برنامه‌نویسی به اشیا اجازه می‌دهند به فیلدهای خصوصی دیگر اشیاء متعلق به همان کلاس دسترسی پیدا کنند.</p>
<p>شیئی که از شبیه سازی پشتیبانی می کند، پروتوتایپ نامیده می شود. هنگامی که اشیاء شما دارای ده ها فیلد و صدها پیکربندی ممکن است، شبیه سازی آنها ممکن است به عنوان جایگزینی برای کلاس بندی فرعی باشد.</p>
<figure>
<img src="https://refactoring.guru/images/patterns/content/prototype/prototype-comic-2-en.png" />
<figcaption>
<p>
<small>پروتوتایپ های از پیش ساخته شده می توانند جایگزینی برای کلاس های زیرمجموعه فرعی باشند.</small>
</p>
</figcaption>
</figure>
<p>در اینجا نحوه کار این است: شما مجموعه ای از اشیاء را ایجاد می کنید که به روش های مختلف پیکربندی شده اند. هنگامی که به یک شی مانند آنچه پیکربندی کرده اید نیاز دارید، به جای ساختن یک شی جدید از ابتدا، فقط یک نمونه اولیه را شبیه سازی می کنید.</p>

<h2>قیاس دنیای واقعی</h2>
<p>در زندگی واقعی، نمونه های اولیه برای انجام تست های مختلف قبل از شروع تولید انبوه یک محصول استفاده می شود. با این حال، در این مورد، نمونه های اولیه در هیچ تولید واقعی شرکت نمی کنند، در عوض نقش منفعل را ایفا می کنند.</p>
<figure>
<img src="https://refactoring.guru/images/patterns/content/prototype/prototype-comic-3-en.png" />
<figcaption>
<p>
<small>تقسیم یک سلول.</small>
</p>
</figcaption>
</figure>
<p>از آنجایی که نمونه‌های اولیه صنعتی واقعاً خود را کپی نمی‌کنند، یک تشبیه بسیار نزدیک به الگو، فرآیند تقسیم سلولی میتوزی است (زیست‌شناسی، یادتان هست؟). پس از تقسیم میتوزی، یک جفت سلول یکسان تشکیل می شود. سلول اصلی به عنوان یک Prototype عمل می کند و نقش فعالی در ایجاد کپی دارد.</p>

<h2>ساختار</h2>
<h3>پیاده سازی اساسی</h3>
<figure>
<img src="https://refactoring.guru/images/patterns/diagrams/prototype/structure-indexed.png" />
<figcaption>
</figcaption>
</figure>
<ol>
<li>رابط Prototype متدهای شبیه سازی را اعلام می کند. در بیشتر موارد، این متد تنها تک کلون است.</li>
<li>کلاس Concrete Prototype متد شبیه سازی را پیاده سازی می کند. علاوه بر کپی کردن داده‌های شی اصلی در کلون، این متد ممکن است برخی از موارد لبه‌ای فرآیند شبیه‌سازی مربوط به شبیه‌سازی اشیاء مرتبط، باز کردن وابستگی‌های بازگشتی و غیره را نیز انجام دهد.</li>
<li>کلاینت می تواند یک کپی از هر شی که از رابط نمونه اولیه پیروی می کند تولید کند.</li>
</ol>
<h3>پیاده سازی نمونه اولیه رجیستری</h3>
<figure>
<img src="https://refactoring.guru/images/patterns/diagrams/prototype/structure-prototype-cache-indexed.png" />
<figcaption>
</figcaption>
</figure>
<ol>
<li>Prototype Registry راه آسانی برای دسترسی به نمونه های اولیه پرکاربرد فراهم می کند. مجموعه ای از اشیاء از پیش ساخته شده را که آماده کپی هستند ذخیره می کند. ساده ترین رجیستری نمونه اولیه یک نام → نمونه اولیه نقشه هش(prototype hash map) است. با این حال، اگر به معیارهای جستجوی بهتری نسبت به یک نام ساده نیاز دارید، می توانید نسخه بسیار قوی تری از رجیستری بسازید.</li>
</ol>

<h2>نمونه پیاده سازی</h2>
<p>در این مثال، الگوی Prototype به شما امکان می‌دهد کپی‌های دقیقی از اجسام هندسی تولید کنید، بدون اینکه کد را با کلاس‌های آنها جفت کنید.</p>
<figure>
<img src="https://refactoring.guru/images/patterns/diagrams/prototype/example.png" />
<figcaption>
<p>
<small>شبیه سازی مجموعه ای از اشیاء که به یک سلسله مراتب کلاس تعلق دارند.</small>
</p>
</figcaption>
</figure>
<p>همه کلاس های shape از یک رابط یکسان پیروی می کنند که یک متد شبیه سازی را ارائه می دهد. یک زیر کلاس ممکن است قبل از کپی کردن مقادیر فیلد خود در شیء به دست آمده، متد شبیه‌سازی والد را فراخوانی کند.</p>
<div dir="ltr">
<pre>
<code>	
// Base prototype
public abstract class Shape
{
    protected int X { get; set; }
    protected int Y { get; set; }
    protected string Color { get; set; }

    // A regular constructor.
    public Shape()
    {
        // ... (Perform any initialization here)
    }

    // The prototype constructor. A fresh object is initialized
    // with values from the existing object.
    protected Shape(Shape source)
    {
        this.X = source.X;
        this.Y = source.Y;
        this.Color = source.Color;
    }

    // The clone operation returns a clone of the current object.
    public abstract Shape Clone();
}

// Concrete prototype - Rectangle
public class Rectangle : Shape
{
    private int Width { get; set; }
    private int Height { get; set; }

    public Rectangle(Rectangle source) : base(source)
    {
        this.Width = source.Width;
        this.Height = source.Height;
    }

    public override Shape Clone()
    {
        return new Rectangle(this);
    }
}

// Concrete prototype - Circle
public class Circle : Shape
{
    private int Radius { get; set; }

    public Circle(Circle source) : base(source)
    {
        this.Radius = source.Radius;
    }

    public override Shape Clone()
    {
        return new Circle(this);
    }
}

// Client code
public class Application
{
    private List<Shape> Shapes { get; set; }

    public Application()
    {
        Shapes = new List<Shape>();

        Circle circle = new Circle();
        circle.X = 10;
        circle.Y = 10;
        circle.Color = "Red";
        Shapes.Add(circle);

        Circle anotherCircle = circle.Clone() as Circle; // Cast to access specific properties
        Shapes.Add(anotherCircle);

        Rectangle rectangle = new Rectangle();
        rectangle.Width = 10;
        rectangle.Height = 20;
        Shapes.Add(rectangle);
    }

    public void BusinessLogic()
    {
        List<Shape> shapesCopy = new List<Shape>();

        // Leverage polymorphism for dynamic cloning
        foreach (Shape s in Shapes)
        {
            shapesCopy.Add(s.Clone());
        }

        // shapesCopy now contains exact copies of all shapes in Shapes list.
    }
}

</code>
</pre>
</div>

<h3>قابلیت کاربرد</h3>
<ul>
<li>
از الگوی Prototype زمانی استفاده کنید که کد شما نباید به اشیایی از کلاس های concrete که باید کپی کنید بستگی داشته باشد.
<ol>
<li>
این اتفاق زیاد می افتد، زمانی که کد شما با اشیایی که از کدهای شخص ثالث از طریق برخی از رابط ها به شما ارسال می شود. کلاس های concrete  این اشیاء ناشناخته هستند و حتی اگر بخواهید نمی توانید به آنها وابسته باشید.

الگوی Prototype کد کلاینت را با یک رابط عمومی برای کار با تمام اشیایی که از شبیه سازی پشتیبانی می کنند، فراهم می کند. این رابط کد کلاینت را از کلاس های concrete اشیایی که شبیه سازی می کند مستقل می کند.
</li>
</ol>
</li>
<li>زمانی که می‌خواهید تعداد زیرکلاس‌هایی را که فقط در نحوه مقداردهی اولیه اشیاء مربوطه خود متفاوت هستند، کاهش دهید، از الگو استفاده کنید.
<ol>
<li>
فرض کنید یک کلاس پیچیده دارید که قبل از استفاده از آن نیاز به یک پیکربندی پر زحمت دارد. چندین راه متداول برای پیکربندی این کلاس وجود دارد و این کد در برنامه شما پراکنده است. برای کاهش تکرار، چندین زیر کلاس ایجاد می کنید و هر کد پیکربندی رایج را در سازنده آنها قرار می دهید. شما مشکل تکراری را حل کردید، اما اکنون زیر کلاس های ساختگی زیادی دارید.

الگوی Prototype به شما امکان می دهد از مجموعه ای از اشیاء از پیش ساخته شده استفاده کنید که به روش های مختلف به عنوان نمونه اولیه پیکربندی شده اند. به جای نمونه سازی یک زیر کلاس که با برخی از تنظیمات مطابقت دارد، مشتری می تواند به سادگی به دنبال نمونه اولیه مناسب باشد و آن را شبیه سازی کند.
</li>
</ol>
</li>
</ul>

<h2>نحوه پیاده سازی</h2>

<h2>مزایا و معایب</h2>

<h2>روابط با الگوهای دیگر</h2>

</div>