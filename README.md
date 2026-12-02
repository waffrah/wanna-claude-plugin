# WANNA — Claude plugin · إضافة WANNA لـ Claude

[العربية](#العربية) · [English](#english)

---

<div dir="rtl">

## العربية

اربط Claude بحسابك في منصة **WANNA** لخدمات السيارات ([wannasa.com](https://www.wannasa.com)) وأدِر طلباتك بالمحادثة. تغطي المنصة: الورش، سكراب المعادن، قطع الغيار، تزيين السيارات، سطحات النقل، والإطارات والبطاريات.

- **للعملاء:** تصفّح الخدمات وماركات السيارات، أنشئ طلباً (خدمة + ماركة السيارة + رقم الهيكل VIN اختيارياً + ملاحظات)، قارن عروض مقدّمي الخدمة، اقبل العرض المناسب، تابع المدفوعات والاسترداد (قراءة فقط)، وتواصل مع مقدّم الخدمة أو الدعم.
- **لمقدّمي الخدمة:** اعرض الطلبات المتاحة، أرسل عرضك أو عدّله أو اسحبه، تابع طلباتك، أعلن إنجاز الطلب، واطّلع على رصيد المحفظة والأرباح (قراءة فقط).

### ما الذي لا يفعله المساعد

- **لا يدفع ولا يسترد ولا يسحب أموالاً.** المدفوعات والمحفظة للقراءة فقط. قبول العرض لا يعني الدفع؛ أكمل الدفع من تطبيق WANNA أو من الموقع.
- **لا يعدّل ولا يلغي طلباً عليه دفعة** (مدفوع أو قيد الدفع): تُرفض العملية بالرمز `ORDER_HAS_PAYMENT`، ويتم الإلغاء أو طلب الاسترداد من التطبيق.
- **لا يطلب منك بيانات بطاقة أو حساب بنكي أو كلمة مرور أو رمز تحقق.** لا تكتبها في المحادثة أبداً.
- **يطلب تأكيدك قبل أي تعديل** (إنشاء طلب، قبول عرض، إرسال عرض، إرسال رسالة…).
- لا يرى إلا بيانات حسابك أنت، وضمن الصلاحيات التي وافقت عليها.

### التثبيت في Claude Code

1. أضف المتجر:

   ```text
   /plugin marketplace add waffrah/wanna-claude-plugin
   ```

2. ثبّت الإضافة:

   ```text
   /plugin install wanna@wanna
   ```

3. اكتب `/mcp` واختر الخادم `wanna` ثم **Authenticate**.
4. يفتح المتصفح صفحة الموافقة على wannasa.com. سجّل الدخول، راجع الصلاحيات، ثم اضغط **موافقة**.
5. ارجع إلى Claude Code واكتب مثلاً: «اعرض طلباتي» أو «ما الطلبات المتاحة لي اليوم؟».

من سطر الأوامر يمكن أيضاً:

```bash
claude plugin marketplace add waffrah/wanna-claude-plugin
```

```bash
claude plugin install wanna@wanna
```

### الإضافة في claude.ai أو تطبيق Claude (سطح المكتب والجوال)

1. افتح **Settings ← Connectors ← Add custom connector**.
2. الاسم: `WANNA`، والرابط:

   ```text
   https://api-prod.wannasa.com/mcp
   ```

3. اضغط **Connect**، ثم سجّل الدخول ووافق على الصلاحيات في صفحة wannasa.com.
4. فعّل الموصّل في المحادثة من قائمة الأدوات.

> لا تحتاج إلى أي مفتاح API أو Client ID؛ التسجيل يتم تلقائياً (OAuth 2.1 مع PKCE).

### الصلاحيات

تختار الصلاحيات في صفحة الموافقة. الصلاحية غير الممنوحة تجعل الأدوات المرتبطة بها غير متاحة.

| الصلاحية | ما تسمح به |
|---|---|
| `account:read` (إلزامية) | قراءة ملفك الشخصي، الخدمات، ماركات السيارات، الإشعارات |
| `account:write` | تعديل الاسم والبريد والنبذة واللغة، وتعليم الإشعارات كمقروءة |
| `orders:read` | قراءة الطلبات والعروض وملفات مقدّمي الخدمة وتقييماتهم |
| `orders:write` | للعميل: إنشاء/تعديل/إلغاء الطلب، قبول/رفض العروض، تأكيد الإنجاز، التقييم. لمقدّم الخدمة: إرسال/تعديل/سحب العروض، إنجاز/إلغاء الطلب، وإخفاء طلب من القائمة المتاحة |
| `payments:read` | قراءة المدفوعات والاسترداد، أو المحفظة والأرباح — **قراءة فقط** |
| `chat:read` | قراءة المحادثات وتذاكر الدعم |
| `chat:write` | إرسال رسائل نصية وفتح تذاكر دعم |

مدة رمز الوصول ساعة واحدة، ويتجدّد تلقائياً حتى 60 يوماً من آخر استخدام.

### إلغاء الربط

من الموقع: **الإعدادات ← التطبيقات المتصلة** ([wannasa.com/ar/dashboard/settings/connected-apps](https://www.wannasa.com/ar/dashboard/settings/connected-apps)) ثم **إلغاء الوصول**. يتوقف Claude عن الوصول فوراً. تغيير كلمة المرور أو حذف الحساب يلغي كل الروابط تلقائياً.

في Claude Code يمكن أيضاً حذف الرموز المحلية من `/mcp` باختيار الخادم `wanna` ومسح المصادقة، وإزالة الإضافة بـ `/plugin uninstall wanna@wanna`.

### الخصوصية والدعم

- سياسة الخصوصية: [wannasa.com/ar/privacy-policy](https://www.wannasa.com/ar/privacy-policy)
- الشروط والأحكام: [wannasa.com/ar/terms](https://www.wannasa.com/ar/terms)
- الدعم: من التطبيق أو الموقع، أو اطلب من Claude فتح تذكرة دعم.

</div>

---

## English

Connect Claude to your **WANNA** car-services account ([wannasa.com](https://www.wannasa.com)) and manage your work by chatting. WANNA covers Workshops, Scrap Metal, Spare Parts, Car Decorations, Flatbed Trucks, and Tires & Batteries.

- **Clients:** browse services and car makes, create an order (service + car make + optional VIN + notes), compare provider offers, accept the one you want, follow payments and refunds (read-only), and chat with your provider or support.
- **Providers:** see open orders, send, update or withdraw offers, track your jobs, mark an order done, and check wallet balance and earnings (read-only).

### What the assistant will not do

- **No paying, refunds or withdrawals.** Payments and wallet are read-only. Accepting an offer does not pay it; finish payment in the WANNA app or on the website.
- **It does not change or cancel an order that has a payment** (paid or in progress): the action is refused with `ORDER_HAS_PAYMENT`, and cancelling or asking for a refund is done in the app.
- **It never asks for card, bank, password or one-time-code data.** Never type them into the chat.
- **It asks you to confirm before every change** (creating an order, accepting an offer, sending an offer, sending a message…).
- It only sees your own account, within the permissions you approved.

### Install in Claude Code

1. Add the marketplace:

   ```text
   /plugin marketplace add waffrah/wanna-claude-plugin
   ```

2. Install the plugin:

   ```text
   /plugin install wanna@wanna
   ```

3. Run `/mcp`, select the `wanna` server, then **Authenticate**.
4. Your browser opens the consent page on wannasa.com. Sign in, review the permissions, and click **Approve**.
5. Back in Claude Code, try "list my orders" or "what orders are available to me today?".

From the shell:

```bash
claude plugin marketplace add waffrah/wanna-claude-plugin
```

```bash
claude plugin install wanna@wanna
```

### Add to claude.ai or the Claude app (Desktop and mobile)

1. Open **Settings → Connectors → Add custom connector**.
2. Name: `WANNA`. URL:

   ```text
   https://api-prod.wannasa.com/mcp
   ```

3. Click **Connect**, then sign in and approve the permissions on the wannasa.com page.
4. Enable the connector in a chat from the tools menu.

> No API key or client ID is needed; registration is automatic (OAuth 2.1 with PKCE).

### Permissions (scopes)

You choose them on the consent page. Tools that need a scope you did not grant are unavailable.

| Scope | Allows |
|---|---|
| `account:read` (required) | Read your profile, services, car makes, notifications |
| `account:write` | Edit name, email, bio and language; mark notifications read |
| `orders:read` | Read orders, offers, provider profiles and reviews |
| `orders:write` | Client: create/update/cancel orders, accept/reject offers, confirm completion, review. Provider: send/update/withdraw offers, complete/cancel orders, dismiss an open order from the available feed |
| `payments:read` | Read payments and refunds, or wallet and earnings — **read-only** |
| `chat:read` | Read chats and support tickets |
| `chat:write` | Send text messages and open support tickets |

Access tokens last 1 hour and refresh automatically for up to 60 days after last use.

### Revoke access

On the website: **Settings → Connected apps** ([wannasa.com/en/dashboard/settings/connected-apps](https://www.wannasa.com/en/dashboard/settings/connected-apps)) → **Revoke**. Claude loses access immediately. Changing your password or deleting your account revokes every connection.

In Claude Code you can also drop the local tokens from `/mcp` by selecting the `wanna` server and clearing its authentication, and remove the plugin with `/plugin uninstall wanna@wanna`.

### Privacy and support

- Privacy policy: [wannasa.com/en/privacy-policy](https://www.wannasa.com/en/privacy-policy)
- Terms: [wannasa.com/en/terms](https://www.wannasa.com/en/terms)
- Support: in the app or website, or ask Claude to open a support ticket.

### Repository layout

```text
.claude-plugin/marketplace.json            marketplace "wanna"
plugins/wanna/
  .claude-plugin/plugin.json               plugin manifest
  .mcp.json                                remote MCP server (HTTP + OAuth)
  skills/wanna-client/SKILL.md             client workflow
  skills/wanna-provider/SKILL.md           provider workflow
```

Validate before publishing:

```bash
claude plugin validate . && claude plugin validate plugins/wanna --strict
```

## What this plugin runs, sends and fetches / ماذا تشغّل الإضافة وماذا ترسل

- **Runs:** nothing locally. No scripts, hooks or binaries. It contains only skills (Markdown) and one remote MCP server entry.
- **Connects to:** `https://api-prod.wannasa.com/mcp` only (operated by WANNA). Sign-in uses OAuth 2.1 on wannasa.com; the plugin never sees your password.
- **Sends:** the tool arguments Claude chooses (for example an order id, a service and car make for a new order, an offer id, a chat message you asked it to send).
- **Receives:** your own account data returned by those tools (profile, orders, offers, payment records read-only, chats, tickets).
- **Stores:** nothing in the plugin. Claude Code keeps the OAuth token in your system credential store. The server keeps a hashed token and an activity log (180 days). Revoke anytime: wannasa.com → Settings → Connected apps.

- **التشغيل:** لا شيء على جهازك. لا سكربتات ولا hooks ولا ملفات تنفيذية؛ الإضافة تحتوي على مهارات (Markdown) وخادم MCP بعيد واحد فقط.
- **الاتصال:** فقط بـ `https://api-prod.wannasa.com/mcp` التابع لـ WANNA. تسجيل الدخول عبر OAuth 2.1 على wannasa.com، ولا ترى الإضافة كلمة مرورك أبدًا.
- **ما يُرسَل:** مدخلات الأدوات التي يختارها Claude (مثل رقم الطلب، الخدمة وماركة السيارة لطلب جديد، رقم العرض، رسالة طلبت إرسالها).
- **ما يُستقبَل:** بيانات حسابك فقط التي تعيدها الأدوات (الملف الشخصي، الطلبات، العروض، سجلات المدفوعات للقراءة فقط، المحادثات، التذاكر).
- **ما يُحفَظ:** لا شيء داخل الإضافة. يحفظ Claude Code رمز الدخول في مخزن بيانات الاعتماد في نظامك، ويحفظ الخادم رمزًا مُجزّأً وسجل نشاط لمدة 180 يومًا. يمكنك إلغاء الوصول في أي وقت: wannasa.com ← الإعدادات ← التطبيقات المتصلة.

## License

MIT — see [LICENSE](LICENSE).
