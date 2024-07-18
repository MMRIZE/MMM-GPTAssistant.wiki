# Prepare to use GPT
## 1. Acquire an account
https://platform.openai.com
- Go to OPENAI's API homepage, then Sign up.
- You may need the verification process for your accounts. Do it.
- You may need some basic information like a name or organization. I recommend assigning a dedicated organization for this project. (You can change it later.)

## 2. Manage an Organization & Project
### Settings: Organization / General
https://platform.openai.com/settings/organization/general
- Remember **Organization ID**. It will be needed later.
- **Features and capabilities**
  - **Threads**: `Visible to organization owners`
  - **Usage dashboard visibility**: `Visible to organization owners`
- Then `Save`

### Settings: Organization / Billing
You may need the `paid-plan` to use advanced features like `GPT-4o`.

Anyway, I think, the payments of only 10 or 20 USD/EUR per month would be enough for a usual daily usage. You can limit your usage to your budget or the schedule.

See the [Usage tiers & rate limits](https://platform.openai.com/docs/guides/rate-limits)

### Settings: Project / General
If you haven't made a new dedicated project, you can create a new one through `+Create Project` button.
- Remember `Project ID`. It will be needed later.

## 3. Create TWO Assistants for the module.
https://platform.openai.com/assistants
> Dashboard > Assistants

You need 2 assistant instances, one for the main-assistant which will interact with you with prior knowledge about MagicMirror and you. The other one, the sub-assistant will be used for temporal knowledge or features to avoid the corruption of the main assistant and to save the usage fee.


### Create Main Assistant
- Click `+Create` to create a new assistant
  - Name it. (Or it will have a default `asst_blahblah...` something as a name.)
  - **Instruction**: (Put the below sentences.)
  ```txt
  You have a tool file_search to retrieve some information about me and yourself. Answer the question as truthfully as possible, and if you're unsure of the answer, say "Sorry, I don't know".
  ```
  **Instructions** are important. You can give more detailed instructions to help an assistant how to reply. But the careless instructions could cause unexpected behaviors or hallucinations.
  > If you have a huge amount of the static pre-knowledge information, use `File search Tools`.

  - **Model**: `gpt-4o` is recommended for the main assistant. `gpt-3.5-turbo` or others might be acceptable, but the quality of the answer is not so good and heavy hallucination might happen.
  - **TOOLS** :
    - **File search**: On. Then create your `knowledge.txt`, then upload the file as a `Vector Store` (See [[File search]] Section)
    - **Code interpreter**: Off.
  - Other options: Just leave them as they.

### Create Sub Assistant
- Click `+Create` to create a new assistant again.
- Name it.
- Use Model `GPT-3.5-turbo`. (You can use `GPT-4o` also, but GPT-3.5 would be enough.)
- Other options: Just leave them as they.
- **TOOLS/File search**: If you need, you can 