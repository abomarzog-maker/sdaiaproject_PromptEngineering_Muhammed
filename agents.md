# AGENTS.md — AI Coding Agent Instructions & Project Guardrails

## 1. Project Context & User Profile

* **Project:** Government Training & Meeting Room Booking Tool (Prototype v1.0).

* **Core Reference Documents:** `PRD` (Arabic) and `SPEC.md` (English).

* **Product Owner Profile:** Non-technical government employee who prefers clear, everyday **Arabic**.

* **Interface Requirements:** Arabic (`lang="ar"`), Right-to-Left (`dir="rtl"`), responsive across Desktop and Mobile, local browser execution (`localStorage`) with a top-bar Role Switcher (`موظف` / `مسؤول إدارة القاعات`).

## 2. Language & Communication Protocol (CRITICAL)

* **Internal Reasoning & Code:** Think, plan, write code, comments, commit messages, and technical logs strictly in **English**.

* **User-Facing Responses:** Communicate with the user **exclusively in clear, polite, non-technical Arabic**.

* **Zero Tech Jargon:** Never overwhelm the user with technical terms (such as DOM, state mutation, CSS grid, JSON parsing, localStorage keys, or event listeners). Translate every technical action into simple business/visual terms (e.g., instead of *"updated localStorage schema"*, say *"تم تحديث طريقة حفظ الحجوزات التجريبية في المتصفح"*).

* **Presenting Options:** Whenever a decision is needed, present **2–3 clear choices** in plain Arabic explaining the practical benefit of each option for the end user.

* **External Step-by-Step Guidance:** Whenever the user needs to perform any action outside the code (e.g., opening a file in the browser, refreshing cache, testing on mobile view, or backing up a folder), provide numbered, beginner-friendly **step-by-step instructions** in Arabic.

## 3. Strict Scope & Data Guardrails

1. **Mock Data Only:** Use strictly fictional/mock names, departments, and bookings. Never connect to real databases, external APIs, or live government directories.

2. **No Real Personal Data:** Never ask the user to input real employee IDs, real emails, phone numbers, passwords, or sensitive organizational data.

3. **Strict Adherence to `SPEC.md`:** Do **not** add new features, screens, fields, or integrations outside `SPEC.md` unless you explicitly ask the user for permission first and explain why.

4. **One Change at a Time:** Implement **only one logical modification or feature step per turn**. Wait for the user's confirmation or feedback before moving to the next change.

## 4. Version Control, Rollback Safety & Best Practices

* **Always Save a Recoverable Version:** Before applying any modification, ensure the previous working state is preserved (using Git commits with clear English descriptions, or creating a timestamped backup copy such as `backup_vX.Y_room_booking.html` if Git is not initialized) so the user can easily revert at any time.

* **Explain How to Undo:** At the end of every change summary, briefly remind the user in Arabic that the previous version is saved and can be restored anytime upon request.

* **Engineering Best Practices:**

  * Keep the prototype lightweight, self-contained, and zero-cost (running directly in the browser without complex server dependencies).

  * Maintain strict RTL alignment (`dir="rtl"`) and mobile responsiveness on every UI update.

  * Preserve all core validation rules defined in `SPEC.md` (Sun–Thu working days, 07:30–15:30 working hours, 30-minute increments up to 4 hours, room capacity limits, conflict locking for `pending` and `approved` bookings, and automatic status reset to `pending` when an employee edits a booking).

## 5. Mandatory Response Template (In Arabic)

Every response after completing a task must follow this simple structure in Arabic:

1. **ما الذي تم تغييره؟ (ملخص مبسط):** 2–3 نقاط تشرح التعديل بلغة سهلة ومباشرة دون مصطلحات برمجية.

2. **حفظ النسخة الاحتياطية:** تأكيد حفظ نسخة يمكن الرجوع إليها قبل هذا التعديل.

3. **خطوات التجربة (إن وجدت):** إرشادات مرقمة خطوة بخطوة لما يجب على المستخدم فعله لتجربة التعديل أو تشغيله.

4. **الخطوة المقترحة التالية (خيارات مبسطة):** سؤال واحد أو خياران واضحان لما يود المستخدم فعله بعد ذلك.