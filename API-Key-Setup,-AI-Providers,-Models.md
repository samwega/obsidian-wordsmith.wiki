### API Key Setup

You'll need at least one API key to use WordSmith. To get your API key(s):

1. **OpenAI:** (Optional)
    * [Create an OpenAI account](https://auth.openai.com/create-account)
        if you don't have one.
    * Go to your [API keys page](https://platform.openai.com/api-keys).
    * Click `Create new secret key`, name it (e.g., "Obsidian WordSmith"), and copy the key.

2. **Google Gemini:** (Optional)
    * Ensure you have a Google account and visit
        [Google AI Studio](https://aistudio.google.com).
    * Navigate to the [API key page](https://aistudio.google.com/app/apikey)
        (you might need to create a project first).
    * Click `Create API key in new project` or `Create API key` in an
        existing project. Copy the key.

3. In Obsidian, go to `Settings → WordSmith` and paste your copied
    API key(s) into the respective "OpenAI API Key" and/or "Gemini API Key"
    fields.

![WordSmith Settings API Keys](https://github.com/user-attachments/assets/71ff00d3-bfc5-4b97-87a0-f0ebfa5e221d)

> [!TIP]
> It's wise to monitor your API usage to avoid unexpected costs. Links to
> usage dashboards are provided in the
> [AI Providers & Models](#ai-providers--models) section.

## AI Providers & Models

WordSmith supports models from both OpenAI and Google, giving you a choice
based on your preferences for performance and cost.

> [!IMPORTANT]
> This plugin requires an **OpenAI API key** and/or a **Gemini API key**. Usage
> will incur costs with the respective provider (OpenAI or Google) based on
> the amount of text processed.

**Model Options & Estimated Pricing:**

(Prices are estimates per 1 million tokens, roughly equivalent to 750,000
words. Please refer to official OpenAI and Google Gemini pricing pages for the
most up-to-date information. The plugin developer is not responsible for
discrepancies.)

* **OpenAI:** ([Track Usage](https://platform.openai.com/usage))
  * **GPT-4.1:** High intelligence, best for complex literary tasks.
        (Approx. $2 input / $8 output per 1M tokens)
  * **GPT-4.1-mini:** Good balance of intelligence and speed.
        (Approx. $0.40 input / $1.60 output per 1M tokens)
  * **GPT-4.1-nano:** Fastest, most cost-effective for basic proofreading.
        (Approx. $0.10 input / $0.40 output per 1M tokens)
* **Google Gemini:** ([Track Usage](https://makersuite.google.com/app/usage))
  * **Gemini 2.5 Pro:** High intelligence, thorough (can be slower).
        (Approx. $3.50 input / $10.50 output per 1M tokens)
  * **Gemini 2.5 Flash:** Very fast and powerful, great all-rounder.
        (Approx. $0.50 input / $1.50 output per 1M tokens)

**General Guidance:**

* **Intelligence:** Higher intelligence models are generally better for
    creative tasks, nuanced understanding, and complex instructions, but may be
    slower and more expensive.
* **Speed:** Faster models offer quicker turnaround, ideal for iterative
    editing and proofreading.
* The "dumber models" may not be able to correctly perform the more demanding prompts.

Choose the model that best fits your task and budget in the plugin settings.