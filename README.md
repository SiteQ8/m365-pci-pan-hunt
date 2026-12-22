<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="about/logo-dark.svg">
    <img src="about/logo.svg" height="84" alt="m365-pci-pan-hunt">
  </picture>
</p>
<!-- /logo -->

# m365-pci-pan-hunt

A card number travels further than the card system. Someone puts it in a subject line, names a file after it or passes it to a script, and from there it lands in a log that nobody counted as card data. These queries in KQL look for it in the logs of Microsoft Defender XDR.

## Where a number can be seen

| Place | Table and column | Filled by |
|---|---|---|
| The subject of a message | `EmailEvents`, `Subject` | Defender for Office 365 |
| The name of an attachment | `EmailAttachmentInfo`, `FileName` | Defender for Office 365 |
| A link in a message | `EmailUrlInfo`, `Url` | Defender for Office 365 |
| The name of a file in SharePoint, OneDrive or Teams | `CloudAppEvents`, `ObjectName` | Defender for Cloud Apps |
| A command line | `DeviceProcessEvents`, `ProcessCommandLine` | Defender for Endpoint |
| The name or folder of a file on a machine | `DeviceFileEvents`, `FileName` and `FolderPath` | Defender for Endpoint |
| An address that a program opened | `DeviceNetworkEvents`, `RemoteUrl` | Defender for Endpoint |

The text of a message, a chat or a document is in none of them. For that use a DLP policy in Microsoft Purview, or [M365-PCI-Kuwait-Scanner](https://github.com/SiteQ8/M365-PCI-Kuwait-Scanner) for files.

## The files

**These are drafts.** None of the five files runs as it is written, because they name tables and columns that Defender does not have, or use KQL in a way it does not accept. What to write instead is at the top of each file, and in short here:

| File | Meant to find | Write instead |
|---|---|---|
| [pci-pan-hunt-pack.kql](pci-pan-hunt-pack.kql) | A valid card number in any of the seven places above | The tables are right. Seven points in the query need a change, listed at its top |
| [pan_hunting_example.kql](pan_hunting_example.kql) | A long number in a subject line or a chat, and shared files named after card data | `Subject`, `SenderFromAddress` and `RecipientEmailAddress` for mail, `CloudAppEvents` for files. Chats are not in any table |
| [visa_card_pattern.kql](visa_card_pattern.kql) | A Visa number in the audit records | `CloudAppEvents`, with the whole record in `RawEventData` |
| [file_download_events.kql](file_download_events.kql) | Downloads of files named after card data | `CloudAppEvents`, with `ActionType` equal to `FileDownloaded` |
| [dlp_alerts.kql](dlp_alerts.kql) | Alerts of a DLP policy about card numbers | `AlertInfo` and `AlertEvidence` |

## How a number is recognised

The pack is written to accept these and then to check the last digit:

| Brand | Begins with | Digits |
|---|---|---|
| Visa | 4 | 13 or 16 |
| Mastercard | 51 to 55, 22 to 27 | 16 |
| American Express | 34, 37 | 15 |
| Discover | 6011, 65 | 16 |
| Diners | 300 to 305, 36, 38 | 14 |
| JCB | 35 | 16 |
| JCB, older cards | 2131, 1800 | 15 |

It wants the digits in one run. A number in groups, such as 4242 4242 4242 4242, is matched only by the first query of `pan_hunting_example.kql`, which does not check the last digit.

## Run one

Open Hunting, then Advanced hunting, in the [Defender portal](https://security.microsoft.com) and paste a file. Security Reader is enough. Begin with one day: the pack reads seven tables, and thirty days of them take a while. The queries read and change nothing.

## When you find one

1. Leave `maskOutput` as it is. A result with the full number is one more copy of it.
2. Find what wrote it there, a form, a script or a habit, and stop that first.
3. Remove the number from its source. A log cannot be edited, so note until when it is kept and who can read it.
4. Write it down. PCI DSS 4.0.1 asks for a procedure for this moment in requirement 12.10.7, and the place you found it belongs in your next scope review, requirement 12.5.2.

A search with no result covers only these places and these days.

<!-- about -->
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

m365-pci-pan-hunt is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). Every new place where a card number turns up is added to the query first, and then to what the book says about the scope of PCI DSS and what falls outside it. It adds:

- Seven places where a card number shows up outside the card system, each with the table that reveals it (chapter 10, Data Protection and Privacy Engineering)
- What a team does when it finds a card number where it does not belong, as PCI DSS asks in requirement 12.10.7 (chapter 17, Financial Services Security)

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

استعلامات بلغة KQL تبحث عن أرقام البطاقات في سجلات Microsoft Defender، في عنوان رسالة أو اسم ملف أو رابط أو سطر أوامر، وهي مواضع يمر بها الرقم ولا يعدها أحد من بيانات البطاقات.

أعدها [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

كل موضع جديد يظهر فيه رقم بطاقة يضاف إلى الاستعلام أولا، ثم إلى ما كتب في الكتاب عن نطاق معيار PCI DSS وما يقع خارجه.

- ما يفعله الفريق حين يعثر على رقم بطاقة في غير موضعه، كما يطلب معيار PCI DSS في البند 12.10.7 (الفصل 4، الحوكمة والسياسات والأطر والامتثال)
- سبعة مواضع يظهر فيها رقم البطاقة خارج نظام البطاقات، ومع كل موضع الجدول الذي يكشفه (الفصل 11، أمن البيانات والخصوصية)

<br clear="both">

</div>
<!-- /about -->

## License

MIT, see [LICENSE](LICENSE).
