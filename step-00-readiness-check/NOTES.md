# Step 00: Notes

## The seven checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. The two AI apps | Yes | I used Claude, attached copperleaf/customers.csv and asked "How many customers have a credit limit above 10,000? List them with their limits", then checked that the result was right. |
| 2. Files, folders and zip files | Yes | I did the practical: converted multiple folders and files into a zip file and extracted it. |
| 3. Keeping your work with GitHub Desktop | Yes | |
| 4. Reading Markdown | Yes | I understand reading Markdown. I read copperleaf/policies/credit-and-collections-policy.md. |
| 5. Spreadsheets | Yes | I already know how to work with spreadsheets. |
| 6. Keeping data safe | Yes | I understand how to keep data safe. |
| 7. Working in a Claude project | Yes | On the free route I used the project feature: I created a project and gave it access to my folder using the Filesystem connector built by Anthropic. |
| Route I chose (free or professional) | Free route | |

## What Claude can do in my project

| What Claude might do | Can it? | Limited by a setting I configured, or only by the instruction? |
| --- | --- | --- |
| Read and write files in my folder | Yes. Claude has read files and written NOTES.md here through the Filesystem connector. | The connector's allowed-folder list is a setting I can see: it allows only my learn-ai-at-work folder. Inside that folder nothing technical stops Claude from changing README.md, AGENTS.md or copperleaf, so that protection is only the instruction and my review in GitHub Desktop. |
| Run terminal commands, including git | Not in my folder. The Filesystem connector has only file tools, no way to run commands. Claude also has a command tool, but it runs on Anthropic's own machine and can't see my folder. | The limit comes from what the connector offers, which is a visible fact. "Never commit or push" is a separate instruction. Whether the command tool could reach GitHub is an assumption: Claude has no credentials for my fork, so I assume a push would fail. |
| Read or write my GitHub fork | No write. No read unless I give Claude a link to a public page. | Claude sees no GitHub connector in this chat, which is a visible fact. I have not yet checked GitHub Settings → Applications myself, so that part is still an assumption. |

## Reflection

- What I learned:
- What was hard, and how I got past it:
- What I will learn next on my own:
