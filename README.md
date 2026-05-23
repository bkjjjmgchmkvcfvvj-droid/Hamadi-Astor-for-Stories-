import tkinter as tk
from tkinter import ttk, messagebox
import json
import os

# بيانات الكتاب (يمكنك تعديل المحتوى هنا مباشرة)
BOOK_DATA = {
    "title": "كتاب تعلم البرمجة للمبتدئين",
    "chapters": [
        {
            "title": "الفصل الأول: مقدمة في البرمجة",
            "content": "مرحباً بك في عالم البرمجة!\n\nالبرمجة هي عملية كتابة تعليمات برمجية يفهمها الحاسوب لتنفيذ مهام معينة. تعتبر لغة بايثون من أفضل اللغات للبدء بها نظراً لسهولتها وقوة استخداماتها في الذكاء الاصطناعي وتطوير الويب."
        },
        {
            "title": "الفصل الثاني: المتغيرات وأنواع البيانات",
            "content": "المتغيرات (Variables) هي بمثابة صناديق لتخزين البيانات في ذاكرة الحاسوب.\n\nأمثلة على أنواع البيانات:\n1. النصوص (Strings): مثل 'أحمد'\n2. الأعداد الصحيحة (Integers): مثل 25\n3. الأعداد العشرية (Floats): مثل 10.5"
        },
        {
            "title": "الفصل الثالث: الدوال والشروط",
            "content": "الشروط (Conditions) تسمح للبرنامج باتخاذ القرارات باستخدام (if, else).\n\nالدوال (Functions) هي كتل من البرمجيات يتم تجميعها لتأدية وظيفة معينة وإعادة استخدامها لاحقاً لتقليل تكرار الكود."
        }
    ]
}

CONFIG_FILE = "book_config.json"

class BookApp:
    def __init__(self, root):
        self.root = root
        self.root.title(BOOK_DATA["title"])
        self.root.geometry("800x600")
        self.root.configure(bg="#f5f5f5")
        
        # الإعدادات الافتراضية
        self.font_size = 14
        self.current_chapter = 0
        
        # تحميل آخر صفحة محفوظة
        self.load_progress()
        
        self.create_widgets()
        self.load_chapter(self.current_chapter)

    def create_widgets(self):
        # --- الشريط العلوي (العنوان والتحكم) ---
        top_frame = tk.Frame(self.root, bg="#2c3e50", height=50)
        top_frame.pack(fill=tk.X, side=tk.TOP)
        
        title_label = tk.Label(top_frame, text=BOOK_DATA["title"], fg="white", bg="#2c3e50", font=("Arial", 16, "bold"))
        title_label.pack(side=tk.RIGHT, padx=20, pady=10)
        
        # أزرار التحكم بحجم الخط
        btn_dec = tk.Button(top_frame, text=" A- ", command=self.decrease_font, bg="#34495e", fg="white", bd=0, px=10)
        btn_dec.pack(side=tk.LEFT, padx=5, pady=10)
        
        btn_inc = tk.Button(top_frame, text=" A+ ", command=self.increase_font, bg="#34495e", fg="white", bd=0, px=10)
        btn_inc.pack(side=tk.LEFT, padx=5, pady=10)

        # --- القائمة الجانبية (الفصول) ---
        side_frame = tk.Frame(self.root, bg="#ecf0f1", width=250)
        side_frame.pack(fill=tk.Y, side=tk.RIGHT)
        
        side_label = tk.Label(side_frame, text="فهرس المحتويات", bg="#bdc3c7", fg="#2c3e50", font=("Arial", 12, "bold"), pady=10)
        side_label.pack(fill=tk.X)
        
        self.chapter_list = tk.Listbox(side_frame, bg="#ecf0f1", fg="#2c3e50", font=("Arial", 11), justify=tk.RIGHT, bd=0, highlightthickness=0)
        self.chapter_list.pack(fill=tk.BOTH, expand=True, padx=5, pady=5)
        
        for ch in BOOK_DATA["chapters"]:
            self.chapter_list.insert(tk.END, ch["title"])
            
        self.chapter_list.bind('<<ListboxSelect>>', self.on_chapter_select)

        # --- منطقة القراءة السفلية والأزرار ---
        main_frame = tk.Frame(self.root, bg="#ffffff")
        main_frame.pack(fill=tk.BOTH, expand=True, side=tk.LEFT)
        
        # أزرار التنقل السفلي
        nav_frame = tk.Frame(main_frame, bg="#ffffff")
        nav_frame.pack(fill=tk.X, side=tk.BOTTOM, pady=10)
        
        self.btn_next = tk.Button(nav_frame, text="الفصل التالي ⬅️", command=self.next_chapter, bg="#2ecc71", fg="white", font=("Arial", 11, "bold"), padx=15, pady=5)
        self.btn_next.pack(side=tk.LEFT, padx=20)
        
        self.btn_prev = tk.Button(nav_frame, text="➡️ الفصل السابق", command=self.prev_chapter, bg="#e67e22", fg="white", font=("Arial", 11, "bold"), padx=15, pady=5)
        self.btn_prev.pack(side=tk.RIGHT, padx=20)

        # نص الكتاب
        self.text_area = tk.Text(main_frame, wrap=tk.WORD, bg="#ffffff", fg="#333333", padx=20, pady=20, bd=0, font=("Arial", self.font_size))
        self.text_area.pack(fill=tk.BOTH, expand=True)
        
        # إضافة شريط تمرير للنص
        scrollbar = tk.Scrollbar(self.text_area)
        scrollbar.pack(side=tk.LEFT, fill=tk.Y)
        self.text_area.config(yscrollcommand=scrollbar.set)
        scrollbar.config(command=self.text_area.yview)

    # --- وظائف التطبيق البرمجية ---
    def load_chapter(self, index):
        if 0 <= index < len(BOOK_DATA["chapters"]):
            self.current_chapter = index
            chapter = BOOK_DATA["chapters"][index]
            
            # تحديث النص (تفعيل مؤقت للكتابة ثم قفله للحماية)
            self.text_area.config(state=tk.NORMAL)
            self.text_area.delete("1.0", tk.END)
            
            # تنسيق العنوان داخل النص
            self.text_area.insert(tk.END, chapter["title"] + "\n", "title_tag")
            self.text_area.insert(tk.END, "━" * 40 + "\n\n", "line_tag")
            self.text_area.insert(tk.END, chapter["content"])
            
            # تطبيق التنسيقات والاتجاه من اليمين لليسار
            self.text_area.tag_configure("title_tag", font=("Arial", self.font_size + 4, "bold"), foreground="#2c3e50", justify=tk.RIGHT)
            self.text_area.tag_configure("line_tag", foreground="#bdc3c7", justify=tk.RIGHT)
            self.text_area.tag_add("all", "1.0", tk.END)
            self.text_area.tag_configure("all", justify=tk.RIGHT, font=("Arial", self.font_size))
            
            self.text_area.config(state=tk.DISABLED)
            
            # تحديث تحديد القائمة الجانبية
            self.chapter_list.selection_clear(0, tk.END)
            self.chapter_list.selection_set(index)
            self.chapter_list.see(index)
            
            # حفظ التقدم تلقائياً
            self.save_progress()

    def on_chapter_select(self, event):
        selection = self.chapter_list.curselection()
        if selection:
            self.load_chapter(selection[0])

    def next_chapter(self):
        if self.current_chapter < len(BOOK_DATA["chapters"]) - 1:
            self.load_chapter(self.current_chapter + 1)
        else:
            messagebox.showinfo("تنبيه", "لقد وصلت إلى نهاية الكتاب!")

    def prev_chapter(self):
        if self.current_chapter > 0:
            self.load_chapter(self.current_chapter - 1)

    def increase_font(self):
        self.font_size += 2
        self.load_chapter(self.current_chapter)

    def decrease_font(self):
        if self.font_size > 10:
            self.font_size -= 2
            self.load_chapter(self.current_chapter)

    def save_progress(self):
        data = {"current_chapter": self.current_chapter, "font_size": self.font_size}
        with open(CONFIG_FILE, "w", encoding="utf-8") as f:
            json.dump(data, f)

    def load_progress(self):
        if os.path.exists(CONFIG_FILE):
            try:
                with open(CONFIG_FILE, "r", encoding="utf-8") as f:
                    data = json.load(f)
                    self.current_chapter = data.get("current_chapter", 0)
                    self.font_size = data.get("font_size", 14)
            except:
                pass

if __name__ == "__main__":
    root = tk.Tk()
    app = BookApp(root)
    root.mainloop()
