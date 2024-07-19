# Prepare to use GPT
## 1. Acquire an account
https://platform.openai.com
- Go to OPENAI's API homepage, then Sign up.
- You may need to go through the verification process for your accounts. Please do it.
- You may need some basic information like a name or organization. I think assigning a dedicated organization for this project would be a good idea. (You can change it later.)

## 2. Manage an Organization & Project
### Settings: Organization / General
https://platform.openai.com/settings/organization/general
- Remember **Organization ID**. I think it will be needed later.
- **Features and capabilities**
  - **Threads**: `Visible to organization owners`
  - **Usage dashboard visibility**: `Visible to organization owners`
- Then `Save`

### Settings: Organization / Billing
You may need the `paid-plan` for advanced features like `GPT-4o`.

Anyway, I think paying only 10 or 20 USD/EUR per month would be enough for a typical daily usage. You can limit your usage to your budget or schedule.

See the [Usage tiers & rate limits](https://platform.openai.com/docs/guides/rate-limits)

### Settings: Project / General
If you haven't created a new dedicated project, you can do so by clicking the `+Create Project` button.
- Remember `Project ID`. I think it will be needed later.

## 3. Create TWO Assistants for the module.
https://platform.openai.com/assistants
> Dashboard > Assistants

You need two assistant instances. One is the primary assistant instance, which will help you with prior knowledge about MagicMirror and you. The other, the sub-assistant, will be used for temporal knowledge or features to avoid the principal assistant's corruption and save the usage fee.


### Create Main Assistant
- Click `+Create` to create a new assistant
- Name it. (Or it will have a default `asst_blahblah...` something as a name.)
- **Instruction**: (Put the below sentences.)
  ```txt
  You have a tool file_search to retrieve some information about the MagicMirror, the circumstances and your family or yourself. Answer the question as truthfully as possible, and if you're unsure, say, "Sorry, I don't know".
  ```
  **Instructions** are important. You can give more detailed instructions to help an assistant reply. However, careless instructions could cause unexpected behaviours or hallucinations.
  > If you have massive static pre-knowledge information, use `File search Tools`.

- **Model**: `gpt-4o-mini` is recommended for the principal assistant. It is the most efficient, recent and powerful enough AI model of what OpenAI has. `gpt-3.5-turbo` or others might be acceptable, but the answer quality is not so good and heavy hallucinations might happen.
- **TOOLS** :
  - **File search**: On. Then create your `knowledge.txt`, then upload the file as a `Vector Store` (See [[File search]] Section)
  - **Code interpreter**: Off.
- Other options: Leave them as they are.

### Create Sub Assistant
- Click `+Create` to create another new assistant again.
- Name it.
- Use Model `GPT-4o-mini`.
- Other options: Leave them as they are.
- **TOOLS/File search**: You can import your preserved knowledge data as a file. But generally, there is no need for you.
> To prevent misbehaviours or corruption, it would be better to keep it as pure as possible.

## * Tools/File search (`knowledge.txt`)
Unlike `ChatGPT,` your newborn AI assistant is not as smart as you expect. It doesn't know where you live or who you are, what it can do, or what time it is.

You have to give basic information to teach the AI model.
The file uploaded for the `File search` in the Vector store is an extended instruction for AI. You can describe many things here. For example;
- About you. : Your name, birthday, job, address, language, country, interests, ...
- About your relations. : Members of your family, friends, mates, ...
- About MagicMirror. : Location, Timezone, preferred language, environments,  ... (Available features would be provided by `function_calls`. It will be explained later.)
- About Manner and Tone. The style of the conversation, characteristics, ...
- And any knowledge. : You can also put the recipes for Grandma or the timetable for the children's school.

> `File search` should be used for the long-term fixed, static information only. If you need real-time or dynamic data, use `function_calls`. 

Remember, if you haven't told the knowledge, AI cannot do anything. 
```txt
How many days leave for brother Loui's birthday?
```
AI should know 1) What date today is and 2) When is Loui's birthday to answer this question.