# مكتبة freeplay للغة APL

مكتبة freeplay للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `freeplay`.

## التثبيت

```
عمار مكتبة تحميل freeplay
```

أو من داخل مشروعك:

```apl
استورد freeplay
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `freeplay`، فلازم تكون متسطبة:

```
pip install freeplay
```

## الكلمات اللي بتضيفها

**217 عنصراً عربياً** (الدوال: 213، الثوابت: 4).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فريبلي_ابي_سوبورت_احذف_راو` | `freeplay.api_support.delete_raw` | دالة |
| `فريبلي_ابي_سوبورت_باتش_راو` | `freeplay.api_support.patch_raw` | دالة |
| `فريبلي_ابي_سوبورت_بوت_راو` | `freeplay.api_support.put_raw` | دالة |
| `فريبلي_ابي_سوبورت_بوست` | `freeplay.api_support.post` | دالة |
| `فريبلي_ابي_سوبورت_بوست_راو` | `freeplay.api_support.post_raw` | دالة |
| `فريبلي_ابي_سوبورت_تري_ديكود` | `freeplay.api_support.try_decode` | دالة |
| `فريبلي_ابي_سوبورت_جلب` | `freeplay.api_support.get` | دالة |
| `فريبلي_ابي_سوبورت_جلب_راو` | `freeplay.api_support.get_raw` | دالة |
| `فريبلي_ابي_سوبورت_فورك_ديكود` | `freeplay.api_support.force_decode` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_LLM_ادابتير` | `freeplay.resources.adapters.LLMAdapter` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_LLM_ادابتير_إلى_لم_سينتاكس` | `freeplay.resources.adapters.LLMAdapter.to_llm_syntax` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_ادابتور_فور_فلافور` | `freeplay.resources.adapters.adaptor_for_flavor` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_افتح_AI_ادابتير` | `freeplay.resources.adapters.OpenAIAdapter` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_افتح_AI_ادابتير_إلى_لم_سينتاكس` | `freeplay.resources.adapters.OpenAIAdapter.to_llm_syntax` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_افتح_AI_ريسبونسيس_ادابتير` | `freeplay.resources.adapters.OpenAIResponsesAdapter` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_افتح_AI_ريسبونسيس_ادابتير_إلى_لم_سينتاكس` | `freeplay.resources.adapters.OpenAIResponsesAdapter.to_llm_syntax` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_انثروبيك_ادابتير` | `freeplay.resources.adapters.AnthropicAdapter` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_انثروبيك_ادابتير_إلى_لم_سينتاكس` | `freeplay.resources.adapters.AnthropicAdapter.to_llm_syntax` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_باسثراوغ_ادابتير` | `freeplay.resources.adapters.PassthroughAdapter` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_باسثراوغ_ادابتير_إلى_لم_سينتاكس` | `freeplay.resources.adapters.PassthroughAdapter.to_llm_syntax` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_بريبار_ميساجيس` | `freeplay.resources.adapters.prepare_messages` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_بيدروك_كونفيرس_ادابتير` | `freeplay.resources.adapters.BedrockConverseAdapter` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_بيدروك_كونفيرس_ادابتير_إلى_لم_سينتاكس` | `freeplay.resources.adapters.BedrockConverseAdapter.to_llm_syntax` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_جيميني_ادابتير` | `freeplay.resources.adapters.GeminiAdapter` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_جيميني_ادابتير_إلى_لم_سينتاكس` | `freeplay.resources.adapters.GeminiAdapter.to_llm_syntax` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_رول_سوبورت` | `freeplay.resources.adapters.RoleSupport` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_لاما_3_ادابتير` | `freeplay.resources.adapters.Llama3Adapter` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_لاما_3_ادابتير_إلى_لم_سينتاكس` | `freeplay.resources.adapters.Llama3Adapter.to_llm_syntax` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_ميديا_كونتينت_أساس_64` | `freeplay.resources.adapters.MediaContentBase64` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_ميديا_كونتينت_ورل` | `freeplay.resources.adapters.MediaContentUrl` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_ميسينج_فلافور_خطأ` | `freeplay.resources.adapters.MissingFlavorError` | دالة |
| `فريبلي_ريساورسيس_ادابتيرس_نص_كونتينت` | `freeplay.resources.adapters.TextContent` | دالة |
| `فريبلي_ريساورسيس_برومبتس_API_تيمبلات_ريسولفير` | `freeplay.resources.prompts.APITemplateResolver` | دالة |
| `فريبلي_ريساورسيس_برومبتس_API_تيمبلات_ريسولفير_جلب_برومبت` | `freeplay.resources.prompts.APITemplateResolver.get_prompt` | دالة |
| `فريبلي_ريساورسيس_برومبتس_API_تيمبلات_ريسولفير_جلب_برومبت_فيرسيون_يد` | `freeplay.resources.prompts.APITemplateResolver.get_prompt_version_id` | دالة |
| `فريبلي_ريساورسيس_برومبتس_API_تيمبلات_ريسولفير_جلب_برومبتس` | `freeplay.resources.prompts.APITemplateResolver.get_prompts` | دالة |
| `فريبلي_ريساورسيس_برومبتس_باوند_برومبت` | `freeplay.resources.prompts.BoundPrompt` | دالة |
| `فريبلي_ريساورسيس_برومبتس_باوند_برومبت_فورمات` | `freeplay.resources.prompts.BoundPrompt.format` | دالة |
| `فريبلي_ريساورسيس_برومبتس_بروفيدير_ميساج_بروتوكول` | `freeplay.resources.prompts.ProviderMessageProtocol` | دالة |
| `فريبلي_ريساورسيس_برومبتس_بروفيدير_ميساج_بروتوكول_موديل_فرّغ` | `freeplay.resources.prompts.ProviderMessageProtocol.model_dump` | دالة |
| `فريبلي_ريساورسيس_برومبتس_برومبت_فيرسيون_معلومات` | `freeplay.resources.prompts.PromptVersionInfo` | دالة |
| `فريبلي_ريساورسيس_برومبتس_برومبت_معلومات` | `freeplay.resources.prompts.PromptInfo` | دالة |
| `فريبلي_ريساورسيس_برومبتس_برومبتس` | `freeplay.resources.prompts.Prompts` | دالة |
| `فريبلي_ريساورسيس_برومبتس_برومبتس_إنشاء_فيرسيون` | `freeplay.resources.prompts.Prompts.create_version` | دالة |
| `فريبلي_ريساورسيس_برومبتس_برومبتس_جلب` | `freeplay.resources.prompts.Prompts.get` | دالة |
| `فريبلي_ريساورسيس_برومبتس_برومبتس_جلب_حسب_فيرسيون_يد` | `freeplay.resources.prompts.Prompts.get_by_version_id` | دالة |
| `فريبلي_ريساورسيس_برومبتس_برومبتس_جلب_فورماتيد` | `freeplay.resources.prompts.Prompts.get_formatted` | دالة |
| `فريبلي_ريساورسيس_برومبتس_برومبتس_جلب_فورماتيد_حسب_فيرسيون_يد` | `freeplay.resources.prompts.Prompts.get_formatted_by_version_id` | دالة |
| `فريبلي_ريساورسيس_برومبتس_برومبتس_جلب_كل` | `freeplay.resources.prompts.Prompts.get_all` | دالة |
| `فريبلي_ريساورسيس_برومبتس_برومبتس_جلب_كل_فور_ينفيرونمينت` | `freeplay.resources.prompts.Prompts.get_all_for_environment` | دالة |
| `فريبلي_ريساورسيس_برومبتس_برومبتس_حدّث_فيرسيون_ينفيرونمينتس` | `freeplay.resources.prompts.Prompts.update_version_environments` | دالة |
| `فريبلي_ريساورسيس_برومبتس_تيمبلات_برومبت` | `freeplay.resources.prompts.TemplatePrompt` | دالة |
| `فريبلي_ريساورسيس_برومبتس_تيمبلات_برومبت_بيند` | `freeplay.resources.prompts.TemplatePrompt.bind` | دالة |
| `فريبلي_ريساورسيس_برومبتس_تيمبلات_ريسولفير` | `freeplay.resources.prompts.TemplateResolver` | دالة |
| `فريبلي_ريساورسيس_برومبتس_تيمبلات_ريسولفير_جلب_برومبت` | `freeplay.resources.prompts.TemplateResolver.get_prompt` | دالة |
| `فريبلي_ريساورسيس_برومبتس_تيمبلات_ريسولفير_جلب_برومبت_فيرسيون_يد` | `freeplay.resources.prompts.TemplateResolver.get_prompt_version_id` | دالة |
| `فريبلي_ريساورسيس_برومبتس_تيمبلات_ريسولفير_جلب_برومبتس` | `freeplay.resources.prompts.TemplateResolver.get_prompts` | دالة |
| `فريبلي_ريساورسيس_برومبتس_فورماتيد_برومبت` | `freeplay.resources.prompts.FormattedPrompt` | دالة |
| `فريبلي_ريساورسيس_برومبتس_فورماتيد_برومبت_كل_ميساجيس` | `freeplay.resources.prompts.FormattedPrompt.all_messages` | دالة |
| `فريبلي_ريساورسيس_برومبتس_فيرتيكس_AI_تول_ستشيما_خطأ` | `freeplay.resources.prompts.VertexAIToolSchemaError` | دالة |
| `فريبلي_ريساورسيس_برومبتس_فيليسيستيم_تيمبلات_ريسولفير` | `freeplay.resources.prompts.FilesystemTemplateResolver` | دالة |
| `فريبلي_ريساورسيس_برومبتس_فيليسيستيم_تيمبلات_ريسولفير_جلب_برومبت` | `freeplay.resources.prompts.FilesystemTemplateResolver.get_prompt` | دالة |
| `فريبلي_ريساورسيس_برومبتس_فيليسيستيم_تيمبلات_ريسولفير_جلب_برومبت_فيرسيون_يد` | `freeplay.resources.prompts.FilesystemTemplateResolver.get_prompt_version_id` | دالة |
| `فريبلي_ريساورسيس_برومبتس_فيليسيستيم_تيمبلات_ريسولفير_جلب_برومبتس` | `freeplay.resources.prompts.FilesystemTemplateResolver.get_prompts` | دالة |
| `فريبلي_ريساورسيس_برومبتس_ميساج_قاموس` | `freeplay.resources.prompts.MessageDict` | دالة |
| `فريبلي_ريساورسيس_برومبتس_ونسوبورتيد_اوتبوت_ستشيما` | `freeplay.resources.prompts.UnsupportedOutputSchema` | دالة |
| `فريبلي_ريساورسيس_برومبتس_ونسوبورتيد_تول_ستشيما_خطأ` | `freeplay.resources.prompts.UnsupportedToolSchemaError` | دالة |
| `فريبلي_ريساورسيس_برومبتس_يكستراكت_ميديا_كونتينت` | `freeplay.resources.prompts.extract_media_content` | دالة |
| `فريبلي_ريساورسيس_تراسيس_تراسيس` | `freeplay.resources.traces.Traces` | دالة |
| `فريبلي_ريساورسيس_تراسيس_تراسيس_حدّث` | `freeplay.resources.traces.Traces.update` | دالة |
| `فريبلي_ريساورسيس_تراسيس_تراك_حدّث_بيلود` | `freeplay.resources.traces.TraceUpdatePayload` | دالة |
| `فريبلي_ريساورسيس_تيست_رونس_تراك_تيست_كاس` | `freeplay.resources.test_runs.TraceTestCase` | دالة |
| `فريبلي_ريساورسيس_تيست_رونس_تيست_رونس` | `freeplay.resources.test_runs.TestRuns` | دالة |
| `فريبلي_ريساورسيس_تيست_رونس_تيست_رونس_إنشاء` | `freeplay.resources.test_runs.TestRuns.create` | دالة |
| `فريبلي_ريساورسيس_تيست_رونس_تيست_رونس_جلب` | `freeplay.resources.test_runs.TestRuns.get` | دالة |
| `فريبلي_ريساورسيس_تيست_رونس_تيست_شغّل` | `freeplay.resources.test_runs.TestRun` | دالة |
| `فريبلي_ريساورسيس_تيست_رونس_تيست_شغّل_جلب_تراك_تيست_كاسيس` | `freeplay.resources.test_runs.TestRun.get_trace_test_cases` | دالة |
| `فريبلي_ريساورسيس_تيست_رونس_تيست_شغّل_جلب_تيست_شغّل_معلومات` | `freeplay.resources.test_runs.TestRun.get_test_run_info` | دالة |
| `فريبلي_ريساورسيس_تيست_رونس_تيست_شغّل_جلب_تيست_كاسيس` | `freeplay.resources.test_runs.TestRun.get_test_cases` | دالة |
| `فريبلي_ريساورسيس_تيست_رونس_تيست_شغّل_ريسولتس` | `freeplay.resources.test_runs.TestRunResults` | دالة |
| `فريبلي_ريساورسيس_تيست_رونس_تيست_كاس` | `freeplay.resources.test_runs.TestCase` | دالة |
| `فريبلي_ريساورسيس_تيست_رونس_كومبليتيون_تيست_كاس` | `freeplay.resources.test_runs.CompletionTestCase` | دالة |
| `فريبلي_ريساورسيس_تيست_سويتيس_تيست_سويت_شغّل` | `freeplay.resources.test_suites.TestSuiteRun` | دالة |
| `فريبلي_ريساورسيس_تيست_سويتيس_تيست_سويت_شغّل_جلب_تيست_شغّل_معلومات` | `freeplay.resources.test_suites.TestSuiteRun.get_test_run_info` | دالة |
| `فريبلي_ريساورسيس_تيست_سويتيس_تيست_سويت_شغّل_جلب_ريسولتس` | `freeplay.resources.test_suites.TestSuiteRun.get_results` | دالة |
| `فريبلي_ريساورسيس_تيست_سويتيس_تيست_سويت_شغّل_ريسولتس` | `freeplay.resources.test_suites.TestSuiteRunResults` | دالة |
| `فريبلي_ريساورسيس_تيست_سويتيس_تيست_سويت_شغّل_ريسولتس_سوماري` | `freeplay.resources.test_suites.TestSuiteRunResultsSummary` | دالة |
| `فريبلي_ريساورسيس_تيست_سويتيس_تيست_سويت_شغّل_ريكورد` | `freeplay.resources.test_suites.TestSuiteRun.record` | دالة |
| `فريبلي_ريساورسيس_تيست_سويتيس_تيست_سويت_شغّل_ريكورد_تراك` | `freeplay.resources.test_suites.TestSuiteRun.record_trace` | دالة |
| `فريبلي_ريساورسيس_تيست_سويتيس_تيست_سويت_شغّل_فورمات_برومبت` | `freeplay.resources.test_suites.TestSuiteRun.format_prompt` | دالة |
| `فريبلي_ريساورسيس_تيست_سويتيس_تيست_سويتيس` | `freeplay.resources.test_suites.TestSuites` | دالة |
| `فريبلي_ريساورسيس_تيست_سويتيس_تيست_سويتيس_شغّل` | `freeplay.resources.test_suites.TestSuites.run` | دالة |
| `فريبلي_ريساورسيس_تيست_سويتيس_تيست_سويتيس_يكسيكوت` | `freeplay.resources.test_suites.TestSuites.execute` | دالة |
| `فريبلي_ريساورسيس_تيست_كاسيس_تيست_كاسيس` | `freeplay.resources.test_cases.TestCases` | دالة |
| `فريبلي_ريساورسيس_تيست_كاسيس_تيست_كاسيس_إنشاء` | `freeplay.resources.test_cases.TestCases.create` | دالة |
| `فريبلي_ريساورسيس_تيست_كاسيس_تيست_كاسيس_إنشاء_كثير` | `freeplay.resources.test_cases.TestCases.create_many` | دالة |
| `فريبلي_ريساورسيس_تيست_كاسيس_تيست_كاسيس_جلب` | `freeplay.resources.test_cases.TestCases.get` | دالة |
| `فريبلي_ريساورسيس_تيست_كاسيس_داتاسيت` | `freeplay.resources.test_cases.Dataset` | دالة |
| `فريبلي_ريساورسيس_تيست_كاسيس_داتاسيت_تيست_كاس` | `freeplay.resources.test_cases.DatasetTestCase` | دالة |
| `فريبلي_ريساورسيس_تيست_كاسيس_داتاسيت_ريسولتس` | `freeplay.resources.test_cases.DatasetResults` | دالة |
| `فريبلي_ريساورسيس_ريكوردينجس_استدعاء_معلومات` | `freeplay.resources.recordings.CallInfo` | دالة |
| `فريبلي_ريساورسيس_ريكوردينجس_استدعاء_معلومات_فروم_برومبت_معلومات` | `freeplay.resources.recordings.CallInfo.from_prompt_info` | دالة |
| `فريبلي_ريساورسيس_ريكوردينجس_ريسبونس_معلومات` | `freeplay.resources.recordings.ResponseInfo` | دالة |
| `فريبلي_ريساورسيس_ريكوردينجس_ريكورد_بيلود` | `freeplay.resources.recordings.RecordPayload` | دالة |
| `فريبلي_ريساورسيس_ريكوردينجس_ريكورد_حدّث_بيلود` | `freeplay.resources.recordings.RecordUpdatePayload` | دالة |
| `فريبلي_ريساورسيس_ريكوردينجس_ريكورد_ريسبونس` | `freeplay.resources.recordings.RecordResponse` | دالة |
| `فريبلي_ريساورسيس_ريكوردينجس_ريكوردينجس` | `freeplay.resources.recordings.Recordings` | دالة |
| `فريبلي_ريساورسيس_ريكوردينجس_ريكوردينجس_إنشاء` | `freeplay.resources.recordings.Recordings.create` | دالة |
| `فريبلي_ريساورسيس_ريكوردينجس_ريكوردينجس_حدّث` | `freeplay.resources.recordings.Recordings.update` | دالة |
| `فريبلي_ريساورسيس_ريكوردينجس_وساج_توكينس` | `freeplay.resources.recordings.UsageTokens` | دالة |
| `فريبلي_ريساورسيس_سيسيونس_تراك_معلومات` | `freeplay.resources.sessions.TraceInfo` | دالة |
| `فريبلي_ريساورسيس_سيسيونس_تراك_معلومات_ريكورد_اوتبوت` | `freeplay.resources.sessions.TraceInfo.record_output` | دالة |
| `فريبلي_ريساورسيس_سيسيونس_سيسيون` | `freeplay.resources.sessions.Session` | دالة |
| `فريبلي_ريساورسيس_سيسيونس_سيسيون_إنشاء_تراك` | `freeplay.resources.sessions.Session.create_trace` | دالة |
| `فريبلي_ريساورسيس_سيسيونس_سيسيون_ريستور_تراك` | `freeplay.resources.sessions.Session.restore_trace` | دالة |
| `فريبلي_ريساورسيس_سيسيونس_سيسيون_معلومات` | `freeplay.resources.sessions.SessionInfo` | دالة |
| `فريبلي_ريساورسيس_سيسيونس_سيسيونس` | `freeplay.resources.sessions.Sessions` | دالة |
| `فريبلي_ريساورسيس_سيسيونس_سيسيونس_إنشاء` | `freeplay.resources.sessions.Sessions.create` | دالة |
| `فريبلي_ريساورسيس_سيسيونس_سيسيونس_احذف` | `freeplay.resources.sessions.Sessions.delete` | دالة |
| `فريبلي_ريساورسيس_سيسيونس_سيسيونس_ريستور_سيسيون` | `freeplay.resources.sessions.Sessions.restore_session` | دالة |
| `فريبلي_ريساورسيس_كوستومير_فيدباك_تراك_فيدباك_ريسبونس` | `freeplay.resources.customer_feedback.TraceFeedbackResponse` | دالة |
| `فريبلي_ريساورسيس_كوستومير_فيدباك_كوستومير_فيدباك` | `freeplay.resources.customer_feedback.CustomerFeedback` | دالة |
| `فريبلي_ريساورسيس_كوستومير_فيدباك_كوستومير_فيدباك_حدّث` | `freeplay.resources.customer_feedback.CustomerFeedback.update` | دالة |
| `فريبلي_ريساورسيس_كوستومير_فيدباك_كوستومير_فيدباك_حدّث_تراك` | `freeplay.resources.customer_feedback.CustomerFeedback.update_trace` | دالة |
| `فريبلي_ريساورسيس_كوستومير_فيدباك_كوستومير_فيدباك_ريسبونس` | `freeplay.resources.customer_feedback.CustomerFeedbackResponse` | دالة |
| `فريبلي_ريساورسيس_ميتاداتا_ميتاداتا` | `freeplay.resources.metadata.Metadata` | دالة |
| `فريبلي_ريساورسيس_ميتاداتا_ميتاداتا_حدّث_تراك` | `freeplay.resources.metadata.Metadata.update_trace` | دالة |
| `فريبلي_ريساورسيس_ميتاداتا_ميتاداتا_حدّث_ريسبونس` | `freeplay.resources.metadata.MetadataUpdateResponse` | دالة |
| `فريبلي_ريساورسيس_ميتاداتا_ميتاداتا_حدّث_سيسيون` | `freeplay.resources.metadata.Metadata.update_session` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت` | `freeplay.support.CallSupport` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_إنشاء_تيست_سويت_شغّل` | `freeplay.support.CallSupport.create_test_suite_run` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_إنشاء_تيست_شغّل` | `freeplay.support.CallSupport.create_test_run` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_إنشاء_تيست_كاسيس` | `freeplay.support.CallSupport.create_test_cases` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_إنشاء_فيرسيون` | `freeplay.support.CallSupport.create_version` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_احذف_سيسيون` | `freeplay.support.CallSupport.delete_session` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_جلب_برومبت` | `freeplay.support.CallSupport.get_prompt` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_جلب_برومبت_فيرسيون_يد` | `freeplay.support.CallSupport.get_prompt_version_id` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_جلب_برومبتس` | `freeplay.support.CallSupport.get_prompts` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_جلب_برومبتس_فور_ينفيرونمينت` | `freeplay.support.CallSupport.get_prompts_for_environment` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_جلب_تيست_سويت_شغّل_تيست_كاسيس` | `freeplay.support.CallSupport.get_test_suite_run_test_cases` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_جلب_تيست_سويت_شغّل_ريسولتس` | `freeplay.support.CallSupport.get_test_suite_run_results` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_جلب_تيست_شغّل_ريسولتس` | `freeplay.support.CallSupport.get_test_run_results` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_جلب_تيست_كاسيس` | `freeplay.support.CallSupport.get_test_cases` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_حدّث_تراك` | `freeplay.support.CallSupport.update_trace` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_حدّث_تراك_فيدباك` | `freeplay.support.CallSupport.update_trace_feedback` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_حدّث_تراك_ميتاداتا` | `freeplay.support.CallSupport.update_trace_metadata` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_حدّث_سيسيون_ميتاداتا` | `freeplay.support.CallSupport.update_session_metadata` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_حدّث_فيرسيون_ينفيرونمينتس` | `freeplay.support.CallSupport.update_version_environments` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_حدّث_كوستومير_فيدباك` | `freeplay.support.CallSupport.update_customer_feedback` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_ريكورد_تراك` | `freeplay.support.CallSupport.record_trace` | دالة |
| `فريبلي_سوبورت_استدعاء_سوبورت_يكسيكوت_تيست_سويت_شغّل` | `freeplay.support.CallSupport.execute_test_suite_run` | دالة |
| `فريبلي_سوبورت_بروجيكت_معلومات` | `freeplay.support.ProjectInfo` | دالة |
| `فريبلي_سوبورت_بروجيكت_ينفوس` | `freeplay.support.ProjectInfos` | دالة |
| `فريبلي_سوبورت_برومبت_تيمبلات` | `freeplay.support.PromptTemplate` | دالة |
| `فريبلي_سوبورت_برومبت_تيمبلات_ميتاداتا` | `freeplay.support.PromptTemplateMetadata` | دالة |
| `فريبلي_سوبورت_برومبت_تيمبلات_ينكودير` | `freeplay.support.PromptTemplateEncoder` | دالة |
| `فريبلي_سوبورت_برومبت_تيمبلات_ينكودير_افتراضي` | `freeplay.support.PromptTemplateEncoder.default` | دالة |
| `فريبلي_سوبورت_برومبت_تيمبلاتيس` | `freeplay.support.PromptTemplates` | دالة |
| `فريبلي_سوبورت_تراك_تيست_كاس_تيست_شغّل_ريسبونس` | `freeplay.support.TraceTestCaseTestRunResponse` | دالة |
| `فريبلي_سوبورت_تول_ستشيما` | `freeplay.support.ToolSchema` | دالة |
| `فريبلي_سوبورت_تيست_شغّل_ريتريفال_ريسبونس` | `freeplay.support.TestRunRetrievalResponse` | دالة |
| `فريبلي_سوبورت_تيست_شغّل_ريسبونس` | `freeplay.support.TestRunResponse` | دالة |
| `فريبلي_سوبورت_تيست_كاس_تيست_شغّل_ريسبونس` | `freeplay.support.TestCaseTestRunResponse` | دالة |
| `فريبلي_سوبورت_تيمبلات_تشات_ميساج` | `freeplay.support.TemplateChatMessage` | دالة |
| `فريبلي_سوبورت_تيمبلات_فيرسيون_ريسبونس` | `freeplay.support.TemplateVersionResponse` | دالة |
| `فريبلي_سوبورت_داتاسيت_تيست_كاس_ريسبونس` | `freeplay.support.DatasetTestCaseResponse` | دالة |
| `فريبلي_سوبورت_داتاسيت_تيست_كاس_ريكويست` | `freeplay.support.DatasetTestCaseRequest` | دالة |
| `فريبلي_سوبورت_داتاسيت_تيست_كاسيس_ريتريفال_ريسبونس` | `freeplay.support.DatasetTestCasesRetrievalResponse` | دالة |
| `فريبلي_سوبورت_سوماري_إحصاءات` | `freeplay.support.SummaryStatistics` | دالة |
| `فريبلي_سوبورت_ميديا_سلوت` | `freeplay.support.MediaSlot` | دالة |
| `فريبلي_سوبورت_ميديا_ينبوتس_إلى_جسون` | `freeplay.support.media_inputs_to_json` | دالة |
| `فريبلي_سوبورت_هيستوري_تيمبلات_ميساج` | `freeplay.support.HistoryTemplateMessage` | دالة |
| `فريبلي_فريبلي_فريبلي` | `freeplay.freeplay.Freeplay` | دالة |
| `فريبلي_لم_باراميتيرس_LLM_باراميتيرس` | `freeplay.llm_parameters.LLMParameters` | دالة |
| `فريبلي_لم_باراميتيرس_LLM_باراميتيرس_اسحب` | `freeplay.llm_parameters.LLMParameters.pop` | دالة |
| `فريبلي_لم_باراميتيرس_LLM_باراميتيرس_ميرج_اند_وفيريد` | `freeplay.llm_parameters.LLMParameters.merge_and_override` | دالة |
| `فريبلي_لم_باراميتيرس_LLM_باراميتيرس_يمبتي` | `freeplay.llm_parameters.LLMParameters.empty` | دالة |
| `فريبلي_موديل_اسيستانت_ميساج` | `freeplay.model.AssistantMessage` | دالة |
| `فريبلي_موديل_افتح_AI_فونكتيون_استدعاء` | `freeplay.model.OpenAIFunctionCall` | دالة |
| `فريبلي_موديل_بارس_ميديا_فاريابليس` | `freeplay.model.parse_media_variables` | دالة |
| `فريبلي_موديل_تول_استدعاء_بلوك` | `freeplay.model.ToolCallBlock` | دالة |
| `فريبلي_موديل_تول_نتيجة_بلوك` | `freeplay.model.ToolResultBlock` | دالة |
| `فريبلي_موديل_تيست_شغّل` | `freeplay.model.TestRun` | دالة |
| `فريبلي_موديل_تيست_شغّل_معلومات` | `freeplay.model.TestRunInfo` | دالة |
| `فريبلي_موديل_سيستيم_ميساج` | `freeplay.model.SystemMessage` | دالة |
| `فريبلي_موديل_ميديا_ريفيرينك` | `freeplay.model.MediaReference` | دالة |
| `فريبلي_موديل_ميديا_ريفيرينك_بلوك` | `freeplay.model.MediaReferenceBlock` | دالة |
| `فريبلي_موديل_ميديا_ينبوت_أساس_64` | `freeplay.model.MediaInputBase64` | دالة |
| `فريبلي_موديل_ميديا_ينبوت_ورل` | `freeplay.model.MediaInputUrl` | دالة |
| `فريبلي_موديل_نص_بلوك` | `freeplay.model.TextBlock` | دالة |
| `فريبلي_موديل_وسير_ميساج` | `freeplay.model.UserMessage` | دالة |
| `فريبلي_وتيلس_بايتات_اس_نص_فاكتوري` | `freeplay.utils.bytes_as_str_factory` | دالة |
| `فريبلي_وتيلس_بويلد_ريكويست_هيدير` | `freeplay.utils.build_request_header` | دالة |
| `فريبلي_وتيلس_بيند_تيمبلات_فاريابليس` | `freeplay.utils.bind_template_variables` | دالة |
| `فريبلي_وتيلس_تشيك_كل_قيم_نص_ور_رقم` | `freeplay.utils.check_all_values_string_or_number` | دالة |
| `فريبلي_وتيلس_جلب_وسير_اجينت` | `freeplay.utils.get_user_agent` | دالة |
| `فريبلي_وتيلس_ستاندارد_بيستاتش` | `freeplay.utils.StandardPystache` | دالة |
| `فريبلي_وتيلس_ستاندارد_بيستاتش_نص_كويرك` | `freeplay.utils.StandardPystache.str_coerce` | دالة |
| `فريبلي_وتيلس_كل_فاليد` | `freeplay.utils.all_valid` | دالة |
| `فريبلي_وتيلس_كونفيرت_ابي_ميساج_إلى_سدك_ميساج` | `freeplay.utils.convert_api_message_to_sdk_message` | دالة |
| `فريبلي_وتيلس_كونفيرت_ابي_ميساج_كونتينت_إلى_سدك_ميساج_كونتينت` | `freeplay.utils.convert_api_message_content_to_sdk_message_content` | دالة |
| `فريبلي_وتيلس_كونفيرت_بروفيدير_ميساج_إلى_قاموس` | `freeplay.utils.convert_provider_message_to_dict` | دالة |
| `فريبلي_وتيلس_كونفيرت_سدك_ميساجيس_إلى_ابي_ميساجيس` | `freeplay.utils.convert_sdk_messages_to_api_messages` | دالة |
| `فريبلي_يرورس_LLM_سيرفير_خطأ` | `freeplay.errors.LLMServerError` | دالة |
| `فريبلي_يرورس_LLM_كلينت_خطأ` | `freeplay.errors.LLMClientError` | دالة |
| `فريبلي_يرورس_سجل_فريبلي_كلينت_وارنينج` | `freeplay.errors.log_freeplay_client_warning` | دالة |
| `فريبلي_يرورس_فريبلي_خطأ` | `freeplay.errors.FreeplayError` | دالة |
| `فريبلي_يرورس_فريبلي_ريسبونس_خطأ` | `freeplay.errors.freeplay_response_error` | دالة |
| `فريبلي_يرورس_فريبلي_ريسبونس_خطأ_فروم_ميساج` | `freeplay.errors.freeplay_response_error_from_message` | دالة |
| `فريبلي_يرورس_فريبلي_سيرفير_خطأ` | `freeplay.errors.FreeplayServerError` | دالة |
| `فريبلي_يرورس_فريبلي_كلينت_خطأ` | `freeplay.errors.FreeplayClientError` | دالة |
| `فريبلي_يرورس_فريبلي_كلينت_وارنينج` | `freeplay.errors.FreeplayClientWarning` | دالة |
| `فريبلي_يرورس_فريبلي_كونفيجوراتيون_خطأ` | `freeplay.errors.FreeplayConfigurationError` | دالة |
| `فريبلي_فريبلي_كلي_S_IREAD` | `freeplay.freeplay_cli.S_IREAD` | ثابت |
| `فريبلي_فريبلي_كلي_S_IRGRP` | `freeplay.freeplay_cli.S_IRGRP` | ثابت |
| `فريبلي_فريبلي_كلي_S_IROTH` | `freeplay.freeplay_cli.S_IROTH` | ثابت |
| `فريبلي_فريبلي_كلي_S_IWUSR` | `freeplay.freeplay_cli.S_IWUSR` | ثابت |
