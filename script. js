const welcomeBtn = document.getElementById("welcomeBtn");
const themeBtn = document.getElementById("themeBtn");
const welcomeMessage = document.getElementById("welcomeMessage");

const greetings = [
    "أهلاً بكِ في صفحة البحث: الذكاء الاصطناعي التوليدي كعامل مساعد للمطورين!",
    "مرحباً بكِ! نتمنى لكِ قراءة ممتعة ومفيدة حول دور الذكاء الاصطناعي في تطوير الويب.",
    "أهلاً وسهلاً! يسعدنا استعراضكِ لهذا البحث عن مساعدة الذكاء الاصطناعي للمبتدئين في البرمجة."
];

let greetingIndex = 0;

welcomeBtn.addEventListener("click", () => {
    welcomeMessage.hidden = false;
    welcomeMessage.textContent = greetings[greetingIndex];
    greetingIndex = (greetingIndex + 1) % greetings.length;
});

themeBtn.addEventListener("click", () => {
    document.body.classList.toggle("alt-theme");
    const isAlt = document.body.classList.contains("alt-theme");
    themeBtn.textContent = isAlt ? "العودة للون الافتراضي" : "تغيير لون الخلفية";
});
