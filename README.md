<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>الجدول الموحد لامتحانات الصفوف التاسع والعاشر والحادي عشر</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Cairo', system-ui, sans-serif;
            background: linear-gradient(180deg, #eff6ff 0%, #f8fafc 45%, #eef2ff 100%);
            color: #0f172a;
        }
        .today-highlight {
            background: linear-gradient(90deg, rgba(16, 185, 129, 0.20) 0%, rgba(14, 165, 233, 0.16) 50%, rgba(16, 185, 129, 0.12) 100%);
            box-shadow: inset 7px 0 0 #059669, inset 0 2px 0 rgba(5, 150, 105, 0.35), inset 0 -2px 0 rgba(5, 150, 105, 0.35);
            position: relative;
            z-index: 2;
        }
        .other-day-row {
            opacity: 0.62;
            filter: saturate(0.65);
            transition: opacity 0.2s ease, filter 0.2s ease, background-color 0.2s ease;
        }
        .other-day-row:hover {
            opacity: 0.96;
            filter: saturate(1);
        }
        .selected-highlight {
            outline: 2px dashed #4f46e5;
            outline-offset: -2px;
            opacity: 0.95;
            filter: saturate(1);
        }
        @page {
            size: landscape;
            margin: 8mm;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- الترويسة الرسمية مع الشعار في الوسط -->
    <header class="bg-white border-b border-slate-200 shadow-sm">
        <div class="w-full px-4 sm:px-6 lg:px-8 py-5 flex flex-col items-center text-center gap-3">
            <!-- شعار مدرسة الشيخ جاعد بن خميس الخروصي (9-12) مطابق للصورة المرفقة -->
            <div class="inline-flex flex-col items-center justify-center">
                <svg viewBox="0 0 360 225" class="w-60 sm:w-80 h-auto" role="img" aria-label="شعار مدرسة الشيخ جاعد بن خميس الخروصي (9-12)">
                    <!-- الأشرعة الثلاثة باللون البترولي الرسمي الموحد -->
                    <path d="M8 148 C34 86, 86 42, 152 8 L152 46 C96 74, 48 108, 8 148 Z" fill="#006d91" />
                    <path d="M10 170 C54 102, 134 52, 240 24 L240 62 C148 80, 68 118, 10 170 Z" fill="#006d91" />
                    <path d="M18 192 C76 118, 178 76, 350 62 L286 196 L281 196 L320 96 C192 108, 96 138, 22 192 Z" fill="#006d91" />

                    <!-- اسم المدرسة بالعربية والإنجليزية أسفل الشعار مباشرة -->
                    <text x="160" y="205" text-anchor="middle" fill="#006d91" font-family="Cairo, sans-serif" font-size="18.5" font-weight="800">
                        مدرسة الشيخ جاعد بن خميس الخروصي ( 9-12 )
                    </text>
                    <text x="160" y="220" text-anchor="middle" fill="#006d91" font-family="Arial, sans-serif" font-size="10.8" font-weight="700">
                        Sheikh Jaad bin Khamis Al-Kharousi School ( 9–12)
                    </text>
                </svg>
            </div>

            <div class="w-full max-w-3xl flex items-center gap-3">
                <div class="h-px flex-1 bg-slate-300"></div>
                <div class="w-2.5 h-2.5 rotate-45 border border-sky-600 bg-sky-50"></div>
                <div class="h-px flex-1 bg-slate-300"></div>
            </div>

            <h1 class="text-2xl sm:text-4xl font-black text-[#0f2f54] leading-tight">
                الجدول الموحد لامتحانات الصفوف التاسع والعاشر والحادي عشر
            </h1>
            <p class="text-sm sm:text-lg font-bold text-slate-600">
                الفصل الدراسي الأول - الدور الأول | العام الدراسي 2026 / 2027 م
            </p>
        </div>
    </header>

    <!-- المحتوى الرئيسي: الجدول الموحد فقط -->
    <main class="w-full px-2 sm:px-4 lg:px-6 py-4 flex-1">
        <section class="bg-white rounded-2xl sm:rounded-3xl shadow-md border border-slate-200 overflow-hidden w-full">
            <!-- شريط عنوان اليوم الحالي / المعروض -->
            <div class="px-5 py-4 bg-gradient-to-l from-[#0f2f54] via-[#164273] to-sky-800 text-white flex flex-wrap items-center justify-between gap-2">
                <div class="flex flex-wrap items-center gap-3">
                    <h2 id="active-day-title" class="text-xl sm:text-2xl font-black">—</h2>
                    <span id="active-day-badge" class="hidden px-3.5 py-1 rounded-full bg-emerald-400 text-slate-950 text-xs sm:text-sm font-black">اليوم</span>
                    <span id="selected-day-badge" class="hidden px-3.5 py-1 rounded-full bg-indigo-400 text-slate-950 text-xs sm:text-sm font-black">معروض</span>
                </div>
                <div id="live-status-info" class="text-sm sm:text-base font-bold text-sky-100">
                    الخروج المسموح: بعد مرور ثلاثة أرباع الوقت (75% من المدة)
                </div>
            </div>

            <!-- الجدول -->
            <div class="overflow-x-auto">
                <table class="w-full text-right border-collapse min-w-[960px]">
                    <thead>
                        <tr class="text-white text-base sm:text-lg">
                            <th class="py-4 px-4 font-black bg-[#0f2f54] border-l border-white/15 w-[16%]">اليوم والتاريخ</th>
                            <th class="py-4 px-4 font-black bg-sky-700 border-l border-white/15 w-[28%]">الصف التاسع</th>
                            <th class="py-4 px-4 font-black bg-emerald-700 border-l border-white/15 w-[28%]">الصف العاشر</th>
                            <th class="py-4 px-4 font-black bg-indigo-700 w-[28%]">الصف الحادي عشر</th>
                        </tr>
                    </thead>
                    <tbody id="exam-tbody" class="divide-y divide-slate-200 text-sm sm:text-base"></tbody>
                </table>
            </div>

            <!-- مفتاح الألوان -->
            <div class="px-5 py-3.5 bg-slate-50 border-t border-slate-200 flex flex-wrap items-center gap-x-6 gap-y-2 text-sm font-extrabold text-slate-700">
                <span class="text-[#0f2f54] font-black">مفتاح الألوان:</span>
                <span class="inline-flex items-center gap-2"><i class="w-3.5 h-3.5 rounded-sm bg-[#0f3d6e] inline-block"></i> الرياضيات</span>
                <span class="inline-flex items-center gap-2"><i class="w-3.5 h-3.5 rounded-sm bg-[#0284c7] inline-block"></i> اللغات والآداب</span>
                <span class="inline-flex items-center gap-2"><i class="w-3.5 h-3.5 rounded-sm bg-[#059669] inline-block"></i> العلوم والفيزياء</span>
                <span class="inline-flex items-center gap-2"><i class="w-3.5 h-3.5 rounded-sm bg-[#ca8a04] inline-block"></i> التربية الإسلامية</span>
                <span class="inline-flex items-center gap-2"><i class="w-3.5 h-3.5 rounded-sm bg-[#dc2626] inline-block"></i> الدراسات والمواد الأدبية</span>
                <span class="inline-flex items-center gap-2"><i class="w-3.5 h-3.5 rounded-sm bg-[#4f46e5] inline-block"></i> مواد التخصص والمهارات</span>
            </div>
        </section>
    </main>

    <script>
        (function () {
            'use strict';

            // بيانات الجدول الموحد المعتمدة
            const SCHEDULE = [
                {
                    key: '2026-12-20',
                    day: 'الأحد',
                    date: '2026/12/20 م',
                    type: 'exam',
                    grade9:  [{ name: 'الرياضيات', start: '08:00 ص', end: '09:30 ص', dur: 'ساعة ونصف', cat: 'math' }],
                    grade10: [{ name: 'الرياضيات', start: '08:00 ص', end: '10:30 ص', dur: 'ساعتان ونصف', cat: 'math' }],
                    grade11: [{ name: 'الرياضيات الأساسية / المتقدمة', start: '08:00 ص', end: '10:30 ص', dur: 'ساعتان ونصف', cat: 'math' }]
                },
                {
                    key: '2026-12-21',
                    day: 'الاثنين',
                    date: '2026/12/21 م',
                    type: 'exam',
                    grade9:  [{ name: 'الدراسات الاجتماعية', start: '08:00 ص', end: '09:30 ص', dur: 'ساعة ونصف', cat: 'social' }],
                    grade10: [{ name: 'الدراسات الاجتماعية', start: '08:00 ص', end: '10:00 ص', dur: 'ساعتان', cat: 'social' }],
                    grade11: [
                        { name: 'اللغة الإنجليزية', start: '08:00 ص', end: '10:30 ص', dur: 'ساعتان ونصف', cat: 'lang' },
                        { name: 'التخصصات / الرياضة / الفنون', start: '11:00 ص', end: '01:00 م', dur: 'ساعتان', cat: 'skills' }
                    ]
                },
                {
                    key: '2026-12-22',
                    day: 'الثلاثاء',
                    date: '2026/12/22 م',
                    type: 'exam',
                    grade9:  [{ name: 'اللغة الإنجليزية', start: '08:00 ص', end: '10:00 ص', dur: 'ساعتان', cat: 'lang' }],
                    grade10: [{ name: 'اللغة الإنجليزية', start: '08:00 ص', end: '10:30 ص', dur: 'ساعتان ونصف', cat: 'lang' }],
                    grade11: [
                        { name: 'الكيمياء', start: '08:00 ص', end: '10:30 ص', dur: 'ساعتان ونصف', cat: 'science' },
                        { name: 'الجغرافيا الاقتصادية', start: '11:00 ص', end: '01:00 م', dur: 'ساعتان', cat: 'social' }
                    ]
                },
                {
                    key: '2026-12-23',
                    day: 'الأربعاء',
                    date: '2026/12/23 م',
                    type: 'exam',
                    grade9:  [{ name: 'الكيمياء', start: '08:00 ص', end: '09:30 ص', dur: 'ساعة ونصف', cat: 'science' }],
                    grade10: [{ name: 'الكيمياء', start: '08:00 ص', end: '10:00 ص', dur: 'ساعتان', cat: 'science' }],
                    grade11: [
                        { name: 'التربية الإسلامية', start: '08:00 ص', end: '10:00 ص', dur: 'ساعتان', cat: 'islamic' },
                        { name: 'اللغات', start: '10:30 ص', end: '12:00 م', dur: 'ساعة ونصف', cat: 'lang' }
                    ]
                },
                {
                    key: '2026-12-24',
                    day: 'الخميس',
                    date: '2026/12/24 م',
                    type: 'exam',
                    grade9:  [{ name: 'اللغة العربية', start: '08:00 ص', end: '10:00 ص', dur: 'ساعتان', cat: 'lang' }],
                    grade10: [{ name: 'اللغة العربية', start: '08:00 ص', end: '11:00 ص', dur: 'ثلاث ساعات', cat: 'lang' }],
                    grade11: [{ name: 'اللغة العربية', start: '08:00 ص', end: '11:00 ص', dur: 'ثلاث ساعات', cat: 'lang' }]
                },
                {
                    key: '2026-12-25',
                    day: 'الجمعة والسبت',
                    date: '25 – 26 / 12 / 2026 م',
                    type: 'weekend',
                    label: 'الجمعة والسبت 25 – 26 / 12 / 2026 م — إجازة نهاية الأسبوع'
                },
                {
                    key: '2026-12-27',
                    day: 'الأحد',
                    date: '2026/12/27 م',
                    type: 'exam',
                    grade9:  [{ name: 'الفيزياء', start: '08:00 ص', end: '09:30 ص', dur: 'ساعة ونصف', cat: 'science' }],
                    grade10: [{ name: 'الفيزياء', start: '08:00 ص', end: '10:00 ص', dur: 'ساعتان', cat: 'science' }],
                    grade11: [
                        { name: 'الفيزياء', start: '08:00 ص', end: '10:30 ص', dur: 'ساعتان ونصف', cat: 'science' },
                        { name: 'التاريخ', start: '11:00 ص', end: '01:00 م', dur: 'ساعتان', cat: 'social' }
                    ]
                },
                {
                    key: '2026-12-28',
                    day: 'الاثنين',
                    date: '2026/12/28 م',
                    type: 'exam',
                    grade9:  [{ name: 'التربية الإسلامية', start: '08:00 ص', end: '10:00 ص', dur: 'ساعتان', cat: 'islamic' }],
                    grade10: [{ name: 'التربية الإسلامية', start: '08:00 ص', end: '10:00 ص', dur: 'ساعتان', cat: 'islamic' }],
                    grade11: [
                        { name: 'الدراسات الاجتماعية - هذا وطني', start: '08:00 ص', end: '10:00 ص', dur: 'ساعتان', cat: 'social' },
                        { name: 'تقنية المعلومات', start: '10:30 ص', end: '12:30 م', dur: 'ساعتان', cat: 'skills' }
                    ]
                },
                {
                    key: '2026-12-29',
                    day: 'الثلاثاء',
                    date: '2026/12/29 م',
                    type: 'exam',
                    grade9:  [{ name: 'الأحياء', start: '08:00 ص', end: '09:30 ص', dur: 'ساعة ونصف', cat: 'science' }],
                    grade10: [{ name: 'الأحياء', start: '08:00 ص', end: '10:00 ص', dur: 'ساعتان', cat: 'science' }],
                    grade11: [{ name: 'العلوم البيئية', start: '08:00 ص', end: '10:30 ص', dur: 'ساعتان ونصف', cat: 'science' }]
                },
                {
                    key: '2026-12-30',
                    day: 'الأربعاء',
                    date: '2026/12/30 م',
                    type: 'exam',
                    grade9:  [],
                    grade10: [],
                    grade11: [
                        { name: 'الأحياء', start: '08:00 ص', end: '10:30 ص', dur: 'ساعتان ونصف', cat: 'science' },
                        { name: 'مهارات اللغة الإنجليزية', start: '11:00 ص', end: '01:30 م', dur: 'ساعتان ونصف', cat: 'lang' }
                    ]
                }
            ];

            const CAT_COLORS = {
                math: 'bg-[#0f3d6e]',
                lang: 'bg-[#0284c7]',
                science: 'bg-[#059669]',
                islamic: 'bg-[#ca8a04]',
                social: 'bg-[#dc2626]',
                skills: 'bg-[#4f46e5]'
            };

            // أدوات الوقت
            function getTodayKey() {
                const now = new Date();
                const y = now.getFullYear();
                const m = String(now.getMonth() + 1).padStart(2, '0');
                const d = String(now.getDate()).padStart(2, '0');
                const key = `${y}-${m}-${d}`;
                return key === '2026-12-26' ? '2026-12-25' : key;
            }

            function resolveKey(key) {
                if (SCHEDULE.some(r => r.key === key)) return key;
                return '2026-12-23';
            }

            function toMinutes(timeStr) {
                const match = String(timeStr || '').trim().match(/^(\d{1,2}):(\d{2})\s*(ص|م)$/);
                if (!match) return null;
                let h = parseInt(match[1], 10);
                const m = parseInt(match[2], 10);
                const p = match[3];
                if (p === 'ص' && h === 12) h = 0;
                if (p === 'م' && h !== 12) h += 12;
                return h * 60 + m;
            }

            function formatMinutes(totalMin) {
                const wrapped = ((Math.round(totalMin) % 1440) + 1440) % 1440;
                let h = Math.floor(wrapped / 60);
                const m = wrapped % 60;
                const p = h >= 12 ? 'م' : 'ص';
                h = h % 12 || 12;
                return `${String(h).padStart(2, '0')}:${String(m).padStart(2, '0')} ${p}`;
            }

            // حساب وقت الخروج بعد مرور ثلاثة أرباع الوقت (75% من مدة الامتحان)
            function getExitTimeLabel(startStr, endStr) {
                const s = toMinutes(startStr);
                let e = toMinutes(endStr);
                if (s === null || e === null) return '';
                if (e < s) e += 1440;
                const exitAt = s + (e - s) * 0.75;
                return formatMinutes(exitAt);
            }

            // حساب الحالة الزمنية المباشرة لكل مادة
            function getExamStatus(rowKey, startStr, endStr) {
                const todayKey = resolveKey(getTodayKey());
                if (rowKey !== todayKey) {
                    return { label: 'مجدول', cls: 'bg-slate-100 text-slate-600 border-slate-200', pct: null, canExit: false };
                }

                const now = new Date();
                const nowMin = now.getHours() * 60 + now.getMinutes();
                const s = toMinutes(startStr);
                let e = toMinutes(endStr);
                if (s === null || e === null) {
                    return { label: 'مجدول', cls: 'bg-slate-100 text-slate-600 border-slate-200', pct: null, canExit: false };
                }
                if (e < s) e += 1440;

                const exitAt = s + (e - s) * 0.75;

                if (nowMin < s) {
                    return { label: 'لم يبدأ', cls: 'bg-sky-50 text-sky-800 border-sky-200', pct: null, canExit: false };
                }
                if (nowMin >= s && nowMin < exitAt) {
                    const pct = Math.min(100, Math.max(0, Math.round(((nowMin - s) / (e - s)) * 100)));
                    return { label: 'جارٍ الآن', cls: 'bg-emerald-100 text-emerald-900 border-emerald-300', pct, canExit: false };
                }
                if (nowMin >= exitAt && nowMin <= e) {
                    const pct = Math.min(100, Math.max(75, Math.round(((nowMin - s) / (e - s)) * 100)));
                    return { label: 'خروج مسموح', cls: 'bg-amber-100 text-amber-900 border-amber-300', pct, canExit: true };
                }
                return { label: 'انتهى', cls: 'bg-slate-100 text-slate-500 border-slate-200', pct: null, canExit: false };
            }

            let selectedKey = resolveKey(getTodayKey());

            function renderCell(rowKey, list, isToday) {
                if (!list || !list.length) {
                    return '<span class="text-slate-400 font-bold">—</span>';
                }
                const titleCls = isToday
                    ? 'font-black text-lg sm:text-2xl text-[#0f2f54]'
                    : 'font-bold text-xs sm:text-sm text-slate-700';
                const timeCls = isToday
                    ? 'text-sm sm:text-base text-slate-800 font-extrabold tabular-nums'
                    : 'text-[11px] sm:text-xs text-slate-500 font-semibold tabular-nums';
                const exitCls = isToday
                    ? 'text-sm sm:text-[15px] text-amber-800 font-black mt-1'
                    : 'text-[11px] text-amber-700/80 font-bold mt-0.5';
                const badgeCls = isToday
                    ? 'px-3 py-1 rounded-full border text-xs sm:text-sm font-black shrink-0'
                    : 'px-2 py-0.5 rounded-full border text-[10px] sm:text-[11px] font-bold shrink-0';
                const dotCls = isToday ? 'w-3.5 h-3.5 mt-2' : 'w-2 h-2 mt-1.5';

                return list.map(sub => {
                    const st = getExamStatus(rowKey, sub.start, sub.end);
                    const exitLabel = getExitTimeLabel(sub.start, sub.end);
                    const endClass = st.canExit ? 'line-through decoration-amber-600 decoration-2 text-amber-800' : '';
                    const progress = st.pct !== null
                        ? `<div class="w-full h-2 rounded-full bg-slate-200 overflow-hidden mt-2"><div class="h-full ${st.canExit ? 'bg-amber-500' : 'bg-emerald-600'} rounded-full" style="width:${st.pct}%"></div></div>`
                        : '';
                    return `
                        <div class="flex items-start justify-between gap-2 leading-snug">
                            <div class="flex items-start gap-2 min-w-0">
                                <span class="${dotCls} rounded-full ${CAT_COLORS[sub.cat] || 'bg-slate-400'} shrink-0"></span>
                                <div class="min-w-0">
                                    <div class="${titleCls}">${sub.name}</div>
                                    <div class="${timeCls}">
                                        ${sub.start} - <span class="${endClass}">${sub.end}</span> (${sub.dur})
                                    </div>
                                    ${exitLabel ? `<div class="${exitCls}">خروج مسموح بعد 75% من الوقت: ${exitLabel}</div>` : ''}
                                    ${progress}
                                </div>
                            </div>
                            <span class="${badgeCls} ${st.cls}">${st.label}</span>
                        </div>
                    `;
                }).join(`<hr class="${isToday ? 'my-3 border-emerald-200/80' : 'my-1.5 border-slate-100'}">`);
            }

            function renderTable() {
                const tbody = document.getElementById('exam-tbody');
                const titleEl = document.getElementById('active-day-title');
                const todayBadge = document.getElementById('active-day-badge');
                const selectedBadge = document.getElementById('selected-day-badge');
                if (!tbody) return;

                const todayKey = resolveKey(getTodayKey());
                const activeRow = SCHEDULE.find(r => r.key === selectedKey) || SCHEDULE[0];

                if (titleEl) titleEl.textContent = `${activeRow.day} — ${activeRow.date}`;
                if (todayBadge) todayBadge.classList.toggle('hidden', activeRow.key !== todayKey);
                if (selectedBadge) selectedBadge.classList.toggle('hidden', activeRow.key === todayKey);

                tbody.innerHTML = SCHEDULE.map(row => {
                    const isToday = row.key === todayKey;
                    const isSelected = row.key === selectedKey && !isToday;

                    if (row.type === 'weekend') {
                        return `
                            <tr data-key="${row.key}" class="bg-amber-50/90 hover:bg-amber-100/80 cursor-pointer transition ${isToday ? 'today-highlight' : 'other-day-row'} ${isSelected ? 'selected-highlight' : ''}">
                                <td colspan="4" class="${isToday ? 'py-5 px-4 text-lg sm:text-xl' : 'py-2.5 px-3 text-xs sm:text-sm'} text-center font-black text-amber-900">
                                    ${row.label}
                                    ${isToday ? '<span class="mr-2 px-3 py-0.5 rounded-full bg-emerald-600 text-white text-xs sm:text-sm">اليوم</span>' : ''}
                                </td>
                            </tr>
                        `;
                    }

                    const padCls = isToday ? 'py-6 px-4' : 'py-2 px-3';
                    const dayTextCls = isToday ? 'text-xl sm:text-2xl font-black text-[#0f2f54]' : 'text-xs sm:text-sm font-bold text-slate-700';
                    const dateTextCls = isToday ? 'text-sm sm:text-base text-slate-700 font-extrabold' : 'text-[11px] sm:text-xs text-slate-500 font-semibold';

                    return `
                        <tr data-key="${row.key}" class="hover:bg-sky-50/60 cursor-pointer transition ${isToday ? 'today-highlight' : 'other-day-row'} ${isSelected ? 'selected-highlight' : ''}">
                            <td class="${padCls} border-l border-slate-200 align-top font-extrabold text-slate-900 whitespace-nowrap">
                                <div class="${dayTextCls}">${row.day}</div>
                                <div class="${dateTextCls} tabular-nums">${row.date}</div>
                                ${isToday ? '<span class="inline-block mt-2 px-3 py-1 rounded-full bg-emerald-600 text-white text-xs sm:text-sm font-black shadow-sm">اليوم</span>' : ''}
                            </td>
                            <td class="${padCls} border-l border-slate-200 align-top">${renderCell(row.key, row.grade9, isToday)}</td>
                            <td class="${padCls} border-l border-slate-200 align-top">${renderCell(row.key, row.grade10, isToday)}</td>
                            <td class="${padCls} align-top">${renderCell(row.key, row.grade11, isToday)}</td>
                        </tr>
                    `;
                }).join('');
            }

            // تشغيل البرنامج
            const tbody = document.getElementById('exam-tbody');
            if (tbody) {
                tbody.addEventListener('click', (e) => {
                    const tr = e.target.closest('tr[data-key]');
                    if (!tr) return;
                    selectedKey = resolveKey(tr.dataset.key);
                    renderTable();
                });
            }

            renderTable();
            setInterval(renderTable, 60000);
        })();
    </script>
</body>
</html>
