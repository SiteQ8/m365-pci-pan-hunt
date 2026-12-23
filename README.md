# <img src="about/mark.svg" width="36" height="36" alt="" align="center"> m365-pci-pan-hunt

<!-- film -->
![Ten seconds of a query that reads ten lines from seven logs: they line up at the card number, and its middle is hidden in all of them](about/flow.gif)

Did a card number pass through a subject line or a file name? Queries that catch it.

**[How it works](https://github.3li.info/m365-pci-pan-hunt/)** | [بالعربية](#بالعربية)
<!-- /film -->

A card number travels further than the card system. Someone puts it in a subject line, names a file after it or passes it to a script, and from there it lands in a log that nobody counted as card data. These queries in KQL look for it in the logs of Microsoft Defender XDR.

## Where a number can be seen

| Place | Table and column | Filled by |
|---|---|---|
| The subject of a message | `EmailEvents`, `Subject` | Defender for Office 365 Plan 2 |
| The name of an attachment | `EmailAttachmentInfo`, `FileName` | Defender for Office 365 Plan 2 |
| A link in a message | `EmailUrlInfo`, `Url` | Defender for Office 365 Plan 2 |
| The name of a file in SharePoint, OneDrive or Teams | `CloudAppEvents`, `RawEventData` | Defender for Cloud Apps, with Microsoft 365 connected |
| A command line | `DeviceProcessEvents`, `ProcessCommandLine` | Defender for Endpoint Plan 2 |
| The name or folder of a file on a machine | `DeviceFileEvents`, `FileName` and `FolderPath` | Defender for Endpoint Plan 2 |
| An address that a program opened | `DeviceNetworkEvents`, `RemoteUrl` | Defender for Endpoint Plan 2 |

The text of a message or a document is in none of them. Of a Teams message there is a snippet, in `MessageContents`, for an account that also has the Preview role, and the third query of `pan_hunting_example.kql` reads it. For the text itself use a DLP policy in Microsoft Purview, or [M365-PCI-Kuwait-Scanner](https://github.com/SiteQ8/M365-PCI-Kuwait-Scanner) for files.

## The files

| File | What it finds | Reads |
|---|---|---|
| [pci-pan-hunt-pack.kql](pci-pan-hunt-pack.kql) | A card number with the right check digit in any of the seven places above, with its middle hidden | all seven tables |
| [pan_hunting_example.kql](pan_hunting_example.kql) | A long number in a subject line or in the snippet of a Teams message, and shared files named after card data | `EmailEvents`, `CloudAppEvents`, `MessageContents` |
| [visa_card_pattern.kql](visa_card_pattern.kql) | A Visa number with the right check digit anywhere in the audit records, with its middle hidden | `CloudAppEvents` |
| [file_download_events.kql](file_download_events.kql) | Downloads of files named after card data | `CloudAppEvents` |
| [dlp_alerts.kql](dlp_alerts.kql) | Matches of a DLP policy about card numbers, kept as an alert or as a behaviour | `AlertInfo`, `AlertEvidence`, `BehaviorInfo`, `BehaviorEntities` |

Every column was compared with Microsoft's documentation in December 2026, and every query was read with Microsoft's KQL parser. They were not run on a live tenant.

## How a number is recognised

The pack accepts these and then checks the last digit:

| Brand | Begins with | Digits |
|---|---|---|
| Visa | 4 | 13 or 16 |
| Mastercard | 51 to 55, 2221 to 2720 | 16 |
| American Express | 34, 37 | 15 |
| Discover | 6011, 644 to 649, 65 | 16 |
| Diners | 300 to 305, 36, 38 | 14 |
| JCB | 3528 to 3589 | 16 |
| JCB, older cards | 2131, 1800 | 15 |

It wants the digits in one run. A number in groups, such as 4242 4242 4242 4242, is matched only by the first and the third query of `pan_hunting_example.kql`, which do not check the last digit. One random number in ten passes the check, so look at what stands beside it.

## Run one

Open Hunting, then Advanced hunting, in the [Defender portal](https://security.microsoft.com) and paste a file. Security Reader is enough for all but the Teams query, which also needs the Preview role. The pack reads one day. Raise `lookback` when you want more: it reads seven tables, and thirty days of them take a while. If you do not have one of the products, take its tables out, because a table that is missing stops the query. The queries read and change nothing.

## When you find one

1. Leave `maskOutput` as it is. A result with the full number is one more copy of it.
2. Find what wrote it there, a form, a script or a habit, and stop that first.
3. Remove the number from its source. A log cannot be edited, so note until when it is kept and who can read it.
4. Write it down. PCI DSS 4.0.1 asks for a procedure for this moment in requirement 12.10.7, and the place you found it belongs in your next scope review, requirement 12.5.2.

A search with no result covers only these places and these days.

<!-- about -->
## In my textbook

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="280" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

The seven places where a card number shows up, each with its table, are in chapter 10 of my textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). What a team does when it finds one is in chapter 17.

m365-pci-pan-hunt is the work of [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait. [My other tools](https://github.3li.info/)

<br clear="both">

<div dir="rtl">

## بالعربية

<!-- film-ar -->
هل مر رقم بطاقة في عنوان رسالة أو اسم ملف؟ هذه الاستعلامات تكشفه.

**[شرحها](https://github.3li.info/m365-pci-pan-hunt/ar/)**
<!-- /film-ar -->

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="280" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

المواضع السبعة التي يظهر فيها رقم البطاقة، ومع كل موضع جدوله، في الفصل 11 من كتابي [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/)، وما يفعله الفريق حين يعثر على رقم في الفصل 4.

&rlm;m365-pci-pan-hunt من عمل [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات في الكويت، و[هذه بقية أدواتي](https://github.3li.info/ar/).

<br clear="both">

</div>
<!-- /about -->

## License

MIT, see [LICENSE](LICENSE).
