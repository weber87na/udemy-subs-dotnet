# Udemy 繁中字幕：.NET／C#／ASP.NET

本repo保存課程的繁中／英文固定雙語字幕資料，外掛：[udemy-translater2](https://github.com/weber87na/udemy-translater2)。

在外掛「字幕管理」加入 `weber87na/udemy-subs-dotnet`，選課下載；或下載下列單門課字幕包ZIP後匯入。VTT另在對應Release提供，不需要下載整個repo。

| 課程 | 影片 | 字幕句組 | 安裝 |
|---|---:|---:|---|
| [ASP.NET CORE: BACKGROUND PROCESSING WITH HANGFIRE](courses/2873706/) | 7 | 281 | [字幕包](https://github.com/weber87na/udemy-subs-dotnet/releases/download/course-2873706-v1.0.0/course-2873706-zh-Hant-v1.0.0.zip) |
| [C# Refactoring \| Powerful code optimization](courses/2141590/) | 14 | 683 | [字幕包](https://github.com/weber87na/udemy-subs-dotnet/releases/download/course-2141590-v1.0.0/course-2141590-zh-Hant-v1.0.0.zip) |
| [Beginners Guide to Unit Testing with NUnit and C#](courses/1608768/) | 30 | 985 | [字幕包](https://github.com/weber87na/udemy-subs-dotnet/releases/download/course-1608768-v1.0.0/course-1608768-zh-Hant-v1.0.0.zip) |
| [API and Database Testing with Specflow and C#](courses/800382/) | 10 | 1192 | [字幕包](https://github.com/weber87na/udemy-subs-dotnet/releases/download/course-800382-v1.0.0/course-800382-zh-Hant-v1.0.0.zip) |
| [Async API with Asp.Net Core & EF Core (step by step project)](courses/2389098/) | 46 | 2241 | [字幕包](https://github.com/weber87na/udemy-subs-dotnet/releases/download/course-2389098-v1.0.0/course-2389098-zh-Hant-v1.0.0.zip) |
| [Build an app with ASPNET Core and Angular from scratch](courses/1455016/) | 254 | 23632 | [字幕包](https://github.com/weber87na/udemy-subs-dotnet/releases/download/course-1455016-v1.0.0/course-1455016-zh-Hant-v1.0.0.zip) |
| [.NET Core Microservices - The Complete Guide [2026]](courses/4062064/) | 379 | 16665 | [字幕包](https://github.com/weber87na/udemy-subs-dotnet/releases/download/course-4062064-v1.0.0/course-4062064-zh-Hant-v1.0.0.zip) |
| [Design Patterns in C# and .NET](courses/1148688/) | 174 | 14776 | [字幕包](https://github.com/weber87na/udemy-subs-dotnet/releases/download/course-1148688-v1.0.0/course-1148688-zh-Hant-v1.0.0.zip) |
| [Master ASP.NET Core 3.1 Razor Pages](courses/2158174/) | 151 | 5895 | [字幕包](https://github.com/weber87na/udemy-subs-dotnet/releases/download/course-2158174-v1.0.0/course-2158174-zh-Hant-v1.0.0.zip) |
| [Master ASP.NET Core Identity in .NET10: Auth & Authorization](courses/3998348/) | 51 | 5370 | [字幕包](https://github.com/weber87na/udemy-subs-dotnet/releases/download/course-3998348-v1.0.0/course-3998348-zh-Hant-v1.0.0.zip) |
| [AI Code Review & Legacy Modernization with GitHub Copilot](courses/7213755/) | 63 | 2201 | [字幕包](https://github.com/weber87na/udemy-subs-dotnet/releases/download/course-7213755-v1.0.0/course-7213755-zh-Hant-v1.0.0.zip) |
| [GenAI for .NET: Build LLM Apps with OpenAI and Ollama](courses/6553491/) | 70 | 4181 | [字幕包](https://github.com/weber87na/udemy-subs-dotnet/releases/download/course-6553491-v1.0.0/course-6553491-zh-Hant-v1.0.0.zip) |

來源JSON位於courses/<courseId>/lectures，course.json記錄各檔SHA256與全課完整性。ZIP是Releases資產，不納入Git。

## 驗證與更新

需要Node.js 18以上，沒有額外相依套件。驗證：`node tools/verify.mjs`。翻譯保留原課程敘述與版本；若有校譯註記，位於該課review檔。

1. 修改對應courses/<courseId>/lectures中的JSON，保留課程與講座ID、sourceHash與時間軸；目錄變動時同步調整course.json的lectures。
2. 提升courses/<courseId>/course.json的version（例如1.0.0改為1.0.1）。已發佈版本不可替換內容。
3. 執行 `node tools/package-course.mjs --course <courseId> --out artifacts`。工具會重算各檔hash與全課數量、更新course.json、catalog.json與本目錄，並產生單課runtime/VTT兩個ZIP及release JSON。
4. 再執行 `node tools/verify.mjs`，提交來源JSON與更新後的目錄。將artifacts中的兩個ZIP附加到release JSON指定tag的GitHub Release；ZIP不要提交Git。
