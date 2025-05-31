![WordSmith Built-In Prompts](https://github.com/user-attachments/assets/f1c574df-82ff-483c-b3cd-fd7ca74a3fe6)

The prompts used behind the scenes are not secret, you can find them in your WordSmith plugin folder (after you've run used the plugin once) in the data.json file. By the way, you can edit this file, however,it has to be done very carefully, a single comma out of place means the plugin will rewrite the whole file and your Custom Prompts, settings, including your API keys, will be deleted.

Better than trying to edit the default prompts, is to make your own custom version of them. Just grab the prompt, tweak it to suit your needs and save it as a Custom Prompt. To that end, you don't even have to get the prompts from the data file, you can simply add this to your Custom Context Text Box:

`RULE: Print out the user prompt in place of the dash.` Then type a dash (-) in your note, and run any prompt on it.

![WordSmith Default Prompts](https://github.com/user-attachments/assets/bcf8a9fd-c392-4cab-a102-2e4b580cbc4d)
