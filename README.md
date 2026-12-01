# Google Veo 3 API: Which Route Still Works for Veo 3.1?

![Conceptual illustration of Veo API routes](cover.png)


You find a Veo 3 code sample, choose a model name, and reach for an API key. Before wiring it into an app, check **which service receives the request**. A Google video model can appear in Google's own API documentation and in another company's hosted API, but those routes do not share model IDs, keys, access rules or bills.

That distinction matters now. [Google AI Studio's video documentation](https://aistudio.google.com/docs/video) says the Veo 3.1 Preview models in the Gemini API were shut down on **October 22, 2026**. Separately, Google Cloud lists Veo 3.1 models through its [Gemini Enterprise Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate). Third-party services also advertise Veo routes under their own APIs. Ask which provider receives the request and which exact model version it offers before adopting an endpoint from a tutorial.

## The old Gemini preview and the current Google route

The retired Gemini API preview IDs are `veo-3.1-generate-preview`, `veo-3.1-fast-generate-preview` and `veo-3.1-lite-generate-preview`. Google's [current video guide](https://aistudio.google.com/docs/video) directs Gemini API video-generation users toward `gemini-omni-1.2-flash`, or toward the generally available Veo models on Gemini Enterprise Agent Platform. Those are different choices, not a promise that changing one model string will make an old Veo request work.

On the Google Cloud route, the [Veo 3.1 model page](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate) lists `veo-3.1-generate-001` and `veo-3.1-fast-generate-001` as generally available (GA) versions. It lists text-to-video and image-to-video support, 4-, 6- and 8-second outputs, and audio generation for those versions. The same page lists **Provisioned Throughput and fixed quota as supported**, while Batch, Pay-as-you-go and Deferred are marked unsupported for these models. Confirm the applicable project, region, quota and access terms before treating a model page as an available production endpoint for your account. The public documentation is not a test of your permissions.

## Three kinds of Veo API route

The model's origin and the API's operator answer different questions. The operator supplies the endpoint, credential, request format, job-status method and invoice. A page can correctly mention Google's Veo model while asking for a non-Google API key.

| Route | What the public page establishes | Key and billing owner | What to check next |
|---|---|---|---|
| [Google AI Studio](https://aistudio.google.com/docs/video) Gemini API Veo 3.1 Preview | Its three preview IDs were shut down on October 22, 2026 | Google, for the former Gemini API route | Do not build a new Veo integration on those IDs; review the replacement guidance. |
| [Google Cloud](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/veo/3-1-generate) Gemini Enterprise Agent Platform | GA IDs `veo-3.1-generate-001` and `veo-3.1-fast-generate-001` are listed | Google Cloud project and its applicable terms | Project access, supported consumption option, region, quota and current model documentation. |
| [Kie.ai](https://kie.ai/features/v3-api) | A Kie-hosted Veo generation service with its own options | Kie.ai account and key | Exact Veo variant, duration, resolution, credits and its status/output API. |
| [Replicate](https://replicate.com/google/veo-3.1) | A hosted `google/veo-3.1` model page and API | Replicate account and pricing | Version, audio setting, output seconds and provider terms. |
| [fal](https://fal.ai/models/fal-ai/veo3) | A hosted `fal-ai/veo3` route | fal account and pricing | Exact model/variant and current price panel; the page's price displays did not agree when checked. |
| [Pollo](https://docs.pollo.ai/m/google/veo3) | A Pollo API path for Veo 3 generation | Pollo key and pricing | Its request schema, task ID, status retrieval and output conditions. |

An [n8n workflow titled “Google Veo3 API”](https://n8n.io/workflows/6047-ai-video-generator-with-google-veo3-api-veo-3-fast/) makes the ownership issue concrete. Its Overview says it uses the Kie.ai Veo3 service, and its Prerequisites ask for a **Kie.ai account and API key**. The title describes the model family and task; it does not turn the workflow into a Google-hosted endpoint. Read the credential step and request URL before copying any template, or you may configure a Google key for a job sent to Kie.ai.

The table records what each public page establishes as of **December 1, 2026**. It is not a feature or price ranking. Even where providers expose the same model family, duration, audio, resolution, processing mode, moderation and invoicing can differ. In particular, a hosted service's per-second price belongs to that service and its selected configuration, not automatically to Google Cloud. We left dollar amounts out of this route guide because they need a separately matched provider, version and setting; fal's page showed conflicting figures between its live panel and lower README.

## What to verify before integration

Start with the **exact route and model ID**. A Gemini preview ID, a Google Cloud GA ID and a hosted alias such as Replicate's `google/veo-3.1` are not interchangeable strings. Open the current documentation for the provider that will receive the request, then confirm the model is enabled for your project or account. A public model page alone cannot answer that last question; verify access in the provider’s current project or account documentation.

Next, pair the **endpoint with its key**. The n8n example needs a Kie.ai key because it sends the job to Kie.ai. A Google Cloud project would follow Google's own access and authentication instructions. Store the credential outside client code and avoid sending a key to a host other than the one you intend to use. This is a route check, not a claim that any particular account has been provisioned.

Then match the **output you actually need**. Google's GA page lists 4-, 6- and 8-second video options for Generate and Fast, with resolution limits that differ between Generate and Fast, plus audio support; hosted pages expose their own controls. If your app requires a specific duration, aspect ratio, image input, reference frame or audio setting, check that combination on the selected route before comparing quotes. A “Veo 3” label by itself is too broad for a cost or capability comparison.

Finally, design for a **generation job rather than an instant text answer**. The [n8n template](https://n8n.io/workflows/6047-ai-video-generator-with-google-veo3-api-veo-3-fast/) submits a request and checks status before returning a file URL; [Pollo's documentation](https://docs.pollo.ai/m/google/veo3) likewise describes a task ID and later status retrieval. Those are provider-specific examples, not a universal polling interval or response schema. Confirm submission, status, failure handling, output retention and the chargeable unit in the route you actually choose. No request or invoice was executed for this article.

## Where Moduck fits

Moduck's product facts describe a platform for discovering and accessing AI models through a unified API experience. That can be useful when you are comparing possible routes, but the current facts used here do **not** confirm a live Veo 3.1 model on Moduck, its exact variant, price or account access. Without a confirmed Veo-specific listing and route terms, Moduck cannot be treated as an equivalent Google Cloud Veo endpoint in this comparison.

If you are evaluating a unified API platform, [Read the documentation](https://docs.moduck.ai/) and verify the currently listed model, provider, options and terms before requesting a key. That step fits a reader who is still choosing a route; it is not a promise that a Veo generation request will succeed.

## Choose the route before the request

The shortest reliable path is to identify **who operates the API**, confirm an **active model ID** on that route, and read that provider's credential, job and billing documentation. For Google's own Veo 3.1 path, start with the GA Google Cloud listing rather than a retired Gemini API preview example. For a hosted path, treat the host as the API provider even when the underlying video model is Google's.
